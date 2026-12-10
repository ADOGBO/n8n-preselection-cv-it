# Barème qualitatif V6

COMPÉTENCES
Sélectionner au maximum 8 compétences réellement requises, en priorité les exigences essentielles, indépendamment du CV. Ne jamais dépasser 8 éléments dans adequation_competences. S'il n'en existe aucune, tableau vide ; ne jamais en inventer. Inclure les compétences requises absentes du CV (niveau 0), sans les omettre pour améliorer le score.
Pour chaque compétence : competence_requise, preuve_fiche (citation exacte de l'exigence), niveau_candidat, preuve (citation du CV), indicateurs_avances.
- 0 : compétence non mentionnée ou non étayée ; preuve vide.
- 1 : compétence déclarée ou apprentissage théorique, sans réalisation concrète documentée.
- 2 : au moins une réalisation concrète documentée utilisant cette compétence.
- 3 : niveau 2 et au moins deux catégories distinctes de maîtrise avancée, documentées et liées à cette compétence :
  conception_complexe : conception complexe ;
  optimisation_performance_fiabilite : optimisation des performances ou de la fiabilité ;
  deploiement_maintenance_production : déploiement et maintenance en production ;
  resolution_problemes_avances : résolution de problèmes techniques avancés ;
  responsabilite_technique_accompagnement : responsabilité technique ou accompagnement d'utilisateurs.
Au niveau 3, renseigner exactement deux indicateurs parmi ces catégories, chacun avec indicateur (identifiant ci-dessus) et preuve_cv. Aux niveaux 0 à 2, indicateurs_avances est vide. La preuve principale d'un niveau 2 ou 3 documente une réalisation concrète. Durée, nombre de projets et déclarations d'expertise ne suffisent pas seuls pour le niveau 3. En cas de doute, retenir le niveau inférieur.

EXPÉRIENCES ET PROJETS PERTINENTS
Sélectionner jusqu'à trois expériences ou projets distincts parmi les plus pertinents pour les missions, par pertinence décroissante, sans dédoubler une réalisation. Pour chacun, examiner trois dimensions :
1. Durée : duree_mois et preuve_duree (citation du CV justifiant la durée). Si indéterminable, null et preuve vide. Ne pas additionner deux fois les périodes qui se chevauchent dans l'expérience totale.
2. Actions : actions_pertinentes contient zéro, une ou deux actions distinctes réellement réalisées et liées aux missions. Pour chacune : action (description), preuve_cv (citation attestant la réalisation), preuve_fiche (citation de la mission), justification (lien concret). Ne pas confondre technologie citée, connaissance théorique ou intention avec une action. Ni doublon ni simple rapprochement de mots-clés. Retenir deux actions si deux sont documentées. JavaScript calcule la note à partir de leur nombre ; aucune note_actions ni note_technologies dans la sortie du LLM.
3. Résultats : resultats (description concise), preuve_resultats (citation du CV) et note_resultats. 0 = aucun résultat pertinent documenté (preuve vide) ; 1 = livrable concret ou résultat qualitatif documenté ; 2 = résultat quantifié, documenté et pertinent, mesurant un effet, une performance ou un apport concret. Une durée, un nombre de technologies ou de tâches ne constitue pas à lui seul un résultat. Le résultat doit appartenir à l'expérience évaluée.

QUALIFICATIONS EXIGÉES
Lister uniquement les diplômes ou certifications explicitement exigés, avec preuve_fiche exacte. Note : 0 = non documenté (preuve_cv vide) ; 1 = partiel ; 2 = équivalence explicitement admise ; 3 = satisfait. Toute note positive exige une preuve_cv exacte. Sans exigence, tableau vide.

PREUVES COMMUNES
Toute preuve non vide doit être une citation exacte et contiguë de sa source, de 20 mots maximum, sans ajout, reformulation, assemblage ni points de suspension ajoutés. Toute note positive attribuée par le LLM exige une preuve CV. Sans preuve exploitable, note 0 ou information inconnue selon le champ. Ne rien inventer. Vérifier les citations avant de répondre.
