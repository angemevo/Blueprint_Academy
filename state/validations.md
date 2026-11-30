# Questions pour Ange

Tenu par l'organisateur. Seules les questions qui reviennent à Ange y figurent (voir « Qui décide quoi » dans `.claude/equipe.md`), chacune avec options, recommandation et date. Elles sont posées à Ange dans son bureau (rapport du dimanche et rapport du matin), où il répond en commentaire.

Mise à jour : pilotage du 2026-11-30 (semaine 2026-S49). Aucune réponse d'Ange ; Q6, Q3 et Q4 reposées au 2026-12-06 (numérotées Q1 à Q3 dans le bilan : Q1 = ancienne Q3, Q2 = ancienne Q4, Q3 = ancienne Q6).

## En attente
- **Q6** : la mise en ligne (Docker de production) est bloquée : peux-tu ajouter toi-même les deux fichiers de construction ? Contexte : l'équipe n'a pas le droit d'écrire ces fichiers (ils sont protégés). Le fichier principal est prêt (brouillon #78, qui contient la marche à suivre exacte). Options : A (tu ajoutes ou tu fais ajouter les deux fichiers et le fichier d'exemple des réglages, en suivant la marche à suivre de la #78) / B (on laisse la mise en ligne de côté pour l'instant ; le MVP se termine sans). Recommandation : A, c'est la dernière pièce technique avant la fin du MVP. Pas d'application par défaut (fichiers protégés). Date de relance : 2026-12-06.
- (Q5 traitée le 2026-11-22 : option A appliquée par défaut, voir « Traité ».)
- ~~Q5~~ : passer à la phase suivante (mise en ligne avec Docker, puis documentation) ? Contexte : la phase des tests de bout en bout est terminée ; il ne reste que le contenu du parcours (qui attend ta relecture, Q3) et ces deux dernières phases. Options : A (oui, on les lance) / B (on attend d'abord ta relecture du contenu). Recommandation : A, car elles ne dépendent pas du contenu et rapprochent la fin du projet. Sans réponse le 2026-11-22, option A appliquée.
- **Q3** : relire le premier module proposé (leçons et exercices, non publiés) et le valider ? Contexte : les propositions sont dans la base de démarrage, rien n'est visible des étudiants ; les points qui touchent à Unreal sont marqués « à vérifier dans Unreal ». Options : A (tu relis et tu valides ou corriges) / B (autre ordre : on passe d'abord aux tests). Recommandation : A, car les modules suivants en dépendent. Pas d'application par défaut : le contenu ne se publie jamais sans ton accord. Date de relance : 2026-12-06.
- **Q4** : cas de test du moteur de correction des graphes (#4) : les valider ? Contexte : rédigés à partir de tes captures, tous marqués « à vérifier dans Unreal » ; seul toi peux les confirmer. Options : A (tu les vérifies dans Unreal et tu confirmes ou corriges) / B (on les garde comme provisoires). Recommandation : A. Pas d'application par défaut (vérification dans Unreal). Date de relance : 2026-12-06.

## Traité
- [x] 2026-11-22 : Q5 (phases 7 et 8) : sans réponse à l'échéance, option A appliquée par défaut. Issues #76 (Docker de production, configuration seulement) et #77 (documentation) `ready`.
- [x] 2026-11-15 : Q2 (phase 6 en parallèle) : sans réponse à l'échéance, option A appliquée par défaut. Issues #71 et #72 `ready`.
- [x] 2026-11-15 : Q1 (type I dans CLAUDE.md) : sans réponse à l'échéance, option B appliquée par défaut.
- [x] 2026-11-08 : Q3 (phase 5) : sans réponse à l'échéance, option A appliquée par défaut. Issues #66 et #67 `ready`.
- [x] 2026-11-08 : Q2 (contenu du parcours de départ) : sans réponse à l'échéance, option A appliquée par défaut (propositions, rien publié sans Ange).
- [x] 2026-11-01 : Q3bis (phase 4, admin) : sans réponse à l'échéance, option A appliquée par défaut. Issues #61 et #62 `ready`.
- [x] 2026-11-01 : ancienne Q2 (adoucir la PR #14, déjà mergée) : option A appliquée par défaut, sans objet.
- [x] 2026-10-25 : Q6 (phase 3) : Ange répond oui. Issues #31 à #34 `ready`.
- [x] 2026-10-25 : Q7 / Q4bis (formule de maîtrise) : validée par Ange. #11 `ready`.
- [x] 2026-10-23 : Q3 (cadrage du moteur de validation, #4) : Ange suit la recommandation, option A, cadrage validé. #4 reste `a-cadrer` jusqu'aux exports Unreal du samedi 24 octobre (cas de test à vérifier dans Unreal).
- [x] 2026-10-23 : Q1 (score des exercices de rappel et de transition) : Ange répond A (score partiel pour l'ordre et les paires). `ready` posé sur #3.
- [x] 2026-10-23 : Q2 (courbe de niveaux) validée par Ange ; Q5 : option A retenue (issue du type I à rédiger en `a-cadrer`) ; Q4 : principe de maîtrise donné, formule à rédiger. Voir `state/decisions.md`.
- [x] Blacklist JWT (#5) : tranchée par l'équipe le 2026-10-20 (réglage de sécurité), activée, `ready` posé. Voir `state/decisions.md`.
- [x] Création de PR en mode headless : la PR #14 a été créée, donc `gh pr create` et `git push` fonctionnent. En revanche `gh pr ready` est refusé (approbation requise) : voir le plan.
- [x] Typecheck frontend cassé : issue #15 créée, `ready`.
- [x] Épingler ruff : issue #16 créée, `ready`.
- [x] PR #12 mergée (issue #1).
- [x] Questions techniques d'avant l'autonomie : traitées ci-dessus.
