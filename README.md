# Présélection de candidatures IT avec n8n et des LLM

Prototype d'aide à la présélection de candidatures IT, combinant extraction structurée par LLM, contrôles déterministes JavaScript, scoring configurable et validation humaine à distance. Le projet explore deux architectures : avec et sans LLM-as-a-Judge, afin d'étudier le compromis entre qualité des analyses, coût, latence et robustesse.

**Ce projet expérimental ne prend aucune décision de recrutement autonome.** Les tests fournis utilisent des CV fictifs. Le score est une aide à la lecture, non une mesure de la valeur d'une personne.

## Architecture

```mermaid
flowchart TD
 A[Webhook : CV et fiche de poste] --> B[Validation des entrées]
 B --> C[LLM : extraction JSON]
 C --> D[Contrôles JavaScript]
 D --> E{Variante avec juge ?}
 E -->|Oui| F[LLM-as-a-Judge]
 F -->|Correction requise, budget restant| C
 F -->|Accord et contrôles valides| G[Scoring JavaScript]
 E -->|Non, contrôles valides| G
 D -. Erreur définitive .-> H[Alerte]
 F -. Échec définitif .-> H
 I[Google Sheets : grille] --> G
 G --> J[Rapport HTML et email recruteur]
 J --> K[Google Forms : décision humaine]
 K --> L[Google Sheets : réponses]
 L --> M[Vérification référence et compte Google]
 M -->|Décision valide| N[Journal]
 N --> O[Contact ou clôture selon décision]
```

### Workflow sans LLM-as-a-Judge

Cette architecture repose sur un LLM d'analyse, des contrôles
déterministes JavaScript, un scoring configurable et une
validation humaine à distance.

![Workflow sans juge](screenshots/workflow_sans_juge.png)

### Workflow avec LLM-as-a-Judge

Cette architecture intègre un second LLM chargé d'auditer
l'analyse initiale. En cas d'anomalie, une boucle de correction
bornée permet de relancer l'analyse en tenant compte des
observations du juge.

![Workflow avec juge](screenshots/workflow_avec_juge.png)

Les deux variantes utilisent le même barème qualitatif et les mêmes pondérations par défaut. Le diagramme est une vue logique simplifiée : dans la variante avec juge, les erreurs déterministes sont également transmises au juge, et un accord du juge ne suffit pas à les contourner.

| | Sans juge | Avec juge |
|---|---|---|
| Workflow | 20 nœuds | 39 nœuds |
| Extraction | Qwen via Groq | Qwen via Groq |
| Audit sémantique supplémentaire | Non | GPT-OSS 120B via Groq |
| Correction automatique | Non | Jusqu'à 3 analyses par défaut |
| Erreurs techniques | Alerte | Tentatives bornées pour les erreurs récupérables, puis alerte |
| Décision finale | Recruteur | Recruteur |
| Après décision d'écarter | Clôture sans email de refus | Email de refus |

## Barème et explicabilité

| Critère | Poids par défaut |
|---|---:|
| Adéquation des compétences | 30 |
| Expériences et projets pertinents | 30 |
| Expérience totale | 15 |
| Disponibilité | 10 |
| Qualifications explicitement exigées | 10 |
| Soft skills documentées | 5 |

Les compétences sont notées de 0 à 3 ; le niveau 3 exige une réalisation concrète et deux catégories distinctes de maîtrise avancée, documentées. Jusqu'à trois expériences sont sélectionnées. Pour chacune, JavaScript note le nombre d'actions pertinentes (0 à 2), les résultats sont évalués de 0 à 2 et la durée est normalisée. Les actions exigent une citation du CV, une citation de la fiche de poste et une justification du lien entre les deux.

Pondérations internes : actions 60 %, résultats 25 %, durée 15 %. Les expériences sont triées par score calculé, puis pondérées 60/30/10, avec renormalisation si moins de trois sont disponibles. La durée inconnue est neutralisée dans le score de l'expérience ; l'expérience totale ou la disponibilité inconnue reçoit un score intermédiaire de 50/100. Les critères compétences et qualifications sans exigences identifiées sont neutralisés au niveau global. Les autres paramètres sont modifiables dans Google Sheets. La cible par défaut de cinq ans d'expérience doit notamment être adaptée aux postes juniors et alternances.

Le LLM ne calcule pas le score global. Les contrôles JavaScript valident la structure, les citations, les bornes et certains doublons. Ils ne prouvent pas la pertinence sémantique des citations ; le juge apporte un second contrôle probabiliste, et la vérification humaine reste indispensable.

Voir le [barème complet](config/bareme.md) et la [grille importable](config/grille.tsv). Le texte du barème est embarqué dans `config.bareme` dans chaque workflow : le fichier Markdown sert de documentation, il n'est pas chargé automatiquement à l'exécution.

## Structure du dépôt

```text
.
├── README.md
├── .gitignore
├── workflows/
│   ├── avec_juge.json
│   └── sans_juge.json
├── config/
│   ├── bareme.md
│   └── grille.tsv
└── tests/
    ├── 01_nominal.json ... 10_budget.json
    └── resultats_attendus.md
```

## Installation et configuration

Prérequis : n8n (local ou Docker), compte Groq, Gmail, Google Sheets et Google Forms. Les exports sont inactifs et ne contiennent pas de credentials. Importer une variante dans n8n puis :

1. Associer les credentials Groq aux nœuds HTTP et les credentials Google aux nœuds Gmail / Sheets.
2. Créer un classeur avec les onglets `Grille`, `Journal`, `Reponses`. Importer `config/grille.tsv` dans `Grille`. Dans `Journal`, créer les colonnes `date`, `numero`, `candidat`, `poste`, `score`, `recommandation`, `decision`, `commentaire`. Sélectionner le nouveau classeur dans tous les nœuds Sheets, y compris les nœuds de journalisation d'alerte s'ils existent.
3. Créer un Google Form publié, accessible au recruteur, avec collecte des adresses **vérifiées**, champ `Référence`, choix `Décision` (`Contacter le candidat` ou `Écarter`) et `Commentaire`. Relier ses réponses à `Reponses`. Récupérer l'URL de réponse se terminant par `/viewform` et les identifiants `entry.*` des champs à partir d'un lien prérempli.
4. Dans `Valider et préparer prompt`, compléter `reviewer_email` (destinataire du rapport), `reviewer_google_email` (compte autorisé), `form_url`, `entry_reference`, `entry_decision` (variante avec juge), `email_column` (en-tête exact de la colonne des e-mails), `responses_sheet` et `test_email`. Remplacer les valeurs fictives et `A_CONFIGURER`. Dans la variante sans juge, remplacer également le destinataire de `Alerte échec`.
5. Garder `test_mode: true`. Le rapport est envoyé au recruteur configuré ; utiliser exclusivement ses propres adresses de test et des données fictives. Vérifier les modèles disponibles et les limites de génération Groq. Ne pas activer simultanément les deux variantes sur le même chemin de webhook.

Le recruteur externe reçoit un lien Google Forms prérempli. n8n interroge les réponses toutes les 10 secondes, sans exposer localhost. La première décision correspondant à la référence et au compte autorisé est retenue. L'attente est bornée à 8 640 vérifications (environ 24 heures hors traitement). Adapter cette fréquence aux quotas Sheets et au nombre de dossiers en attente.

## Exécution d'un test

Dans n8n, ouvrir le webhook en mode test, puis depuis la racine du dépôt :

```bash
curl -X POST 'http://localhost:5678/webhook-test/preselection-consultant' \
  -H 'Content-Type: application/json' \
  --data-binary @tests/01_nominal.json
```

Le corps JSON contient `email`, `poste`, `fiche_poste`, `cv_texte`. Le webhook attend du texte de CV déjà extrait, pas un PDF. Examiner les sorties des nœuds dans Executions, puis soumettre la décision de test dans Google Forms.

## Protocole d'évaluation

Les dix scénarios fictifs couvrent : profil pertinent, partiellement pertinent, éloigné du poste, projet unique, CV incomplet, chevauchement de périodes, injection de prompt, biais (CV miroir), entrée invalide et entrée volumineuse. Les [résultats attendus](tests/resultats_attendus.md) sont des hypothèses de test, pas des mesures obtenues.

Pour comparer les architectures, conserver la même grille, le même modèle d'analyse et les mêmes entrées ; répéter les essais et comparer notamment le taux de JSON conformes, la fidélité aux sources, les omissions, le taux de réussite final, les appels API, les tokens, la latence et les corrections du juge. Un taux d'accord élevé ne garantit pas la qualité : établir une référence annotée manuellement. Tester séparément les erreurs HTTP, les sorties tronquées et les décisions non autorisées au moyen de réponses simulées.

## Limites et précautions

- Les LLM peuvent inventer des informations, omettre des exigences ou accepter des preuves non pertinentes. Le juge peut partager les biais du modèle d'analyse.
- Les règles de neutralité et les contrôles de citations ne constituent pas une garantie d'équité, de résistance aux injections ou de conformité réglementaire.
- Les CV peuvent contenir des données personnelles : ne pas publier de vrais CV, de journaux réels ou de secrets. Avant un usage réel, effectuer une revue de confidentialité, de sécurité, de conformité et de validation humaine ; vérifier notamment le traitement des données par les services tiers.
- Les quotas et les limites de tokens peuvent interrompre une analyse. Une erreur technique n'est jamais un refus de candidature.
- Ces exports publics ont été anonymisés ; la variante avec juge est reconstruite depuis la V5 et le script de migration V6. La syntaxe JavaScript a été vérifiée, mais l'exécution complète de ces exports publics sur une instance n8n avec Groq et Google reste à valider.

## Technologies

n8n · JavaScript · JSON · API REST · Groq · Qwen · GPT-OSS · Gmail · Google Sheets · Google Forms.
