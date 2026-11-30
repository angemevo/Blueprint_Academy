# Journal des décisions

Format : `AAAA-MM-JJ — décision — raison — qui (Ange / agent)`

Les décisions d'architecture et de produit verrouillées sont dans `CLAUDE.md` ; ce journal ne trace que les décisions prises pendant le travail de l'équipe d'agents.

- 2026-10-15 — Blueprint Academy sert de projet pilote pour l'équipe d'agents — projet existant, cadré, sans validation de marché préalable — Ange
- 2026-10-15 — Phase 1 de l'équipe : pôle Tech seul ; Ange merge toutes les PR — prouver la fiabilité avant d'automatiser — Ange
- 2026-10-15 — 2 issues par semaine au maximum au départ — deux bases de code, quota Claude Pro partagé — Ange
- 2026-10-20 — Blacklist JWT activée (`token_blacklist`, `BLACKLIST_AFTER_ROTATION = True`) pour #5 — réglage de sécurité dans la stack verrouillée, réversible ; un refresh volé ou déconnecté n'est plus réutilisable — agent (orchestrateur)
- 2026-10-20 — Typecheck frontend cassé : issue #15 `ready` (retirer `.next/dev/types` de l'analyse) — la PR #13 ne corrige pas le problème (elle ne touche que le lockfile) — agent
- 2026-10-20 — Épingler ruff sur une version mineure : issue #16 `ready` — lint reproductible pour le portier — agent
- 2026-10-20 — Règle de score de #3, courbe de niveaux de #10, cadrage de #4 : renvoyés à Ange (Q1 à Q3), choix pédagogiques ou à vérifier dans Unreal — agent
- 2026-10-15 — Le moteur de validation de graphe et la formule de maîtrise sont cadrés par Ange avant délégation — cœur pédagogique, risque n° 1 du projet — Ange
- 2026-10-22 — Étiquette ready posée sur #6, #7, #8 (dépendances mergées ou traitées plus tôt la même nuit) — agent (chef d'équipe)
- 2026-10-23 — Q2 : principe de la courbe de niveaux par liste de seuils validé ; valeurs de départ proposées avant #9 — Ange
- 2026-10-23 — Q4 : principe de maîtrise : réussir sans erreur, en moins de temps que la moyenne, avec peu de tentatives ; formule chiffrée à rédiger par l'équipe puis à valider par Ange — Ange
- 2026-10-23 — Q5 : option A (issue du type I en `a-cadrer`, à créer au prochain pilotage) ; Ange fournit des exports Unreal le samedi 24 octobre — Ange
- 2026-10-23 — Q1 (« A et B », contradictoire) et Q3 (cadrage non validé explicitement) : reposées à Ange — agent

- 2026-10-23 — Q1 : option A, score partiel pour les exercices C et D (ordre et paires) ; #3 `ready` (#2 mergée via la PR #14) — Ange
- 2026-10-23 — Q3 : cadrage du moteur de validation de graphe (#4) validé tel que proposé (option A) ; cas de test encore « à vérifier dans Unreal », #4 reste `a-cadrer` jusqu'aux exports du 24 octobre — Ange

## 2026-10-23 - Validateurs A/B/C/D (#3)
- Barème appliqué comme proposé dans l'issue : A et B tout-ou-rien ; C = part des éléments bien placés ; D = part des paires correctes (plafonné à 99 s'il y a des paires en trop). Format de soumission choisi : A `{"answer"}`, B `{"selected_option_ids"}`, C `{"order"}`, D `{"pairs":[{left_id,right_id}]}`. Chargement des validateurs dans `ExercisesConfig.ready()`.

- 2026-10-23 (#10) : courbe XP_LEVEL_THRESHOLDS = 0,100,250,450,700,1000,1350,1750,2200,2700 (niveaux 1-10), réglage env modifiable ; principe validé par Ange (Q2).

- 2026-10-25 — Q6 : passage à la phase 3 (écrans du site) accepté ; issues #31 à #34 créées `ready` — Ange
- 2026-10-25 — Q7 : formule de maîtrise proposée en commentaire de #11 validée ; #11 `ready` — Ange

- 2026-10-25 — Ange : l'import/export vers Unreal (exercice type I, lecture d'un export, « coller un export ») ne fait PAS partie du MVP ; prévu en V3 voire V4. Objectif n°1 du MVP : une plateforme d'apprentissage du Blueprint avec une interface similaire à Unreal. → lots retirés de l'estimation du MVP ; plus aucune issue type I avant V3 ; exports Unreal en texte plus nécessaires pour le MVP. Note : CLAUDE.md (protégé) cite encore le type I dans le MVP, à aligner par Ange.
- 2026-10-25 — Ange : 38 captures d'éditeur et de graphes fournies (dossier « Capture UE », branche des livrables). Décision : elles servent à cadrer #4 et l'aspect du canvas ; cas de test rédigés à partir d'elles, tous marqués « à vérifier dans Unreal ». #4 reste `a-cadrer` jusqu'à la validation de ces cas par Ange.

- 2026-10-25 — Réapprovisionnement : issues #41 à #44 créées `ready` (phase 3 acceptée par Ange) ; lot « glisser-déposer » scindé en deux (ordre, association) ; mélange de la colonne droite du type D ajouté à #43 (réserve de qa sur #8) — agent (organisateur)

- 2026-10-25 — Réapprovisionnement : canvas découpé en #49 (pins du catalogue), #50 (lecture seule, ajout de @xyflow/react autorisé), #51 (édition) ; pins non confirmés marqués « à vérifier dans Unreal » — agent (organisateur)

## 2026-10-25 #51 compilation locale
Pins obligatoires absents du catalogue : avertissement sur entrée exec non reliée, `required` optionnel prévu. Libellés à vérifier dans Unreal.

- 2026-10-29 — Réapprovisionnement : #4 découpée en #55 (E/G) et #56 (F/H) `ready`, car le cadrage a été validé par Ange le 2026-10-23 et les cas de test n'exigent plus d'export Unreal (décision du 2026-10-25) ; fixtures synthétiques marquées « à vérifier dans Unreal », aucune valeur Unreal présentée comme juste — agent (organisateur)

- 2026-11-01 — Phase 4 (admin) : sans réponse d'Ange à l'échéance du 2026-11-01, recommandation appliquée par défaut ; issues #61 (admin de contenu) et #62 (publication avec contrôle d'intégrité) créées `ready`. Ancienne Q2 (PR #14) : A par défaut, sans objet. Q1 (CLAUDE.md, type I) : B par défaut, reposée avec échéance 2026-11-08 — agent (organisateur)

- 2026-11-01 — Réapprovisionnement : phase 4 terminée (#61, #62 mergées via #64, #65). Aucune issue nouvelle : la phase 5 attend l'accord d'Ange (Q3, défaut A au 2026-11-08), règle « attendre validation ». Lots #61 et #62 marqués faits — agent (organisateur)

- 2026-11-08 — Phase 5 (parcours de départ) : sans réponse d'Ange à l'échéance, option A appliquée par défaut pour Q3 (passage) et Q2 (l'équipe rédige des propositions, Ange valide, rien publié sans lui, « à vérifier dans Unreal » pour tout ce qui touche à Unreal). Issues #66 (commande seed_blueprint, structure non publiée) et #67 (premier module en propositions) `ready`. Q1 (CLAUDE.md, type I) reposée au 2026-11-15, défaut B. Nouvelle Q2 : phase 6 en parallèle ? (défaut A au 2026-11-15) — agent (organisateur)

- 2026-11-09 — Réapprovisionnement : #66 et #67 mergées, aucune nouvelle issue (modules suivants et phase 6 attendent Ange) ; question Q3 posée pour valider le premier module — agent (organisateur)

- 2026-11-15 — Q2 : sans réponse d'Ange à l'échéance, option A appliquée par défaut : phase 6 (tests de bout en bout) lancée en parallèle de la phase 5. Lot scindé en deux, issues #71 (parcours de rappel) et #72 (production, maîtrise, verrouillage) `ready` — agent (organisateur)
- 2026-11-15 — Q1 (CLAUDE.md, type I) : sans réponse, option B par défaut (document inchangé, l'équipe suit la consigne du 2026-10-25). Reste à Ange de modifier le document s'il le souhaite — agent (organisateur)

- 2026-11-22 — Q5 : sans réponse d'Ange à l'échéance, option A appliquée par défaut : phases 7 (Docker) et 8 (documentation) lancées. Issues #76 (configuration Docker de production, sans aucune mise en ligne : cela reste à Ange) et #77 (documentation) `ready`. #76 touche des fichiers protégés (compose, Dockerfile, requirements) : sa PR sera relue par Ange avant livraison — agent (organisateur)

- 2026-11-22 — Pilotage S47 : aucune réponse d'Ange dans le bureau. #76 (Docker de production) bloquée par la protection des Dockerfile et de .env.example : `ready` retiré, question Q6 posée à Ange (pas de défaut). #77 refermée (PR #79). Issue #80 créée `ready` (deux retouches du README signalées par qa). Q3 et Q4 reposées (relance 2026-11-29, aucun défaut possible) — agent (organisateur)

- 2026-11-30 — Pilotage S49 : aucune réponse d'Ange. Q3, Q4 et Q6 touchent au contenu, à Unreal ou à des fichiers protégés : pas d'application par défaut, reposées au 2026-12-06. Aucune issue nouvelle : tout le reste du MVP est livré ou attend Ange (95 %, fin estimée semaine du 14 décembre) — agent (organisateur)
