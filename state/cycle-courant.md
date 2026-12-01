# Cycle courant

## Plan de la semaine (2026-S50, du 30 novembre au 6 décembre) : pilotage du 2026-11-30

Aucune réponse d'Ange. Quota hebdo à 8 % : pas de limite. Aucune issue `ready` : rien à planifier pour l'équipe cette semaine.

Ordre de traitement : (vide)

Bloquées, hors plan (ne pas relancer sans nouvelle consigne) :
- **#76 « Docker de production »** (PR #78 en brouillon) : Dockerfile de production et .env.example protégés ; attend Ange (Q6).
- **#4 « Moteur de validation de graphe »** (`a-cadrer`) : cas de test à vérifier dans Unreal par Ange (Q4).
- Modules suivants du parcours (pas d'issue) : attendent la validation du premier module (Q3).
Pas de type I au MVP.

Questions en attente d'Ange : Q3, Q4, Q6 (relance 2026-12-06). Si Ange répond : Q3 A -> écrire les issues des modules suivants ; Q6 A -> reprendre #76 une fois les fichiers ajoutés.

## Réapprovisionnement 2026-11-16

#71 et #72 sont livrées (PR #74 et #75) : issues refermées, `ready` retiré, lots marqués faits. Phase 6 terminée. Plan : plus rien de prêt ; Q5 (phases 7 et 8) posée à Ange, défaut option A au 2026-11-22. Rien d'autre à planifier (Q3 et Q4 attendent Ange).

## Dernière tâche traitée

- Tâche : #80 « Documentation : retouches après revue » (créneau 1, 2026-11-23).
- PR : #82 (prête, README seul, 3 lignes ajoutées / 4 retirées).
- Verdict de qa : APPROUVÉE (remarque non bloquante : une virgule manquante dans l'encadré « État »).
- Prochaine action : le portier merge #82.

## Tâche précédente (créneau 1)

- Tâche : #76 « Docker de production » (créneau 1, 2026-11-22).
- PR : #78 (BROUILLON, seul `docker-compose.prod.yml` livré).
- Verdict de qa : aucun (PR en brouillon, qa non lancé).
- Blocage : le contrôleur refuse l'écriture de `backend/Dockerfile.prod`, `frontend/Dockerfile.prod` et l'accès à `.env.example`, bien que l'issue les autorise. Restent à faire : ces 2 Dockerfile, `.env.example`, section README « Production », puis build et test de `/api/health/`. Limite connue : gunicorn ne sert pas les statiques de l'admin (whitenoise ou serveur web, issue séparée).
- Prochaine action : décision d'Ange via l'organisateur (assouplir le contrôleur pour ces fichiers, ou les créer à la main), puis reprise de #78.

## Réapprovisionnement 2026-11-01

Phase 4 terminée. Aucune issue `ready` : la phase 5 attend Ange (Q3). Rien à planifier avant sa réponse ou le 2026-11-08. (Revérifié en fin de journée du 2026-11-01 : aucune réponse d'Ange, aucune issue `ready` restante ; #61 et #62 sont faites et seront refermées par leur PR.)

## Réapprovisionnement 2026-11-04

Aucune issue `ready` possible : phase 4 finie, Q3 (phase 5) sans réponse avant le 2026-11-08, #4 attend Ange. Aucun changement au plan.

## Réapprovisionnement 2026-11-05 (second passage)

Revérifié : bureau sans message d'Ange, seules #4 (`a-cadrer`) et le bureau sont ouvertes. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-05

Toujours aucune réponse d'Ange (Q1 à Q3), aucune issue `ready` possible. Aucun changement au plan ; décisions par défaut le 2026-11-08.

## Réapprovisionnement 2026-11-06

Bureau sans message d'Ange, Q1 à Q3 sans réponse (échéance 2026-11-08, pas encore passée). Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-06 (second passage)

Même constat : seules #4 (`a-cadrer`) et le bureau sont ouvertes, échéance des questions non passée. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-07

Bureau sans message d'Ange, Q1 à Q3 sans réponse (échéance 2026-11-08, pas encore passée). Aucune issue `ready` possible ; les phases 6 à 8 ne sont pas lancées sans l'accord pour la phase suivante. Plan inchangé.

## Réapprovisionnement 2026-11-07 (second passage)

Même constat : seules #4 (`a-cadrer`) et le bureau sont ouvertes, échéance des questions (2026-11-08) non passée. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-07 (troisième passage)

Bureau sans message d'Ange, aucune PR ouverte, échéance des questions (2026-11-08) non passée. Aucune issue `ready` possible. Plan inchangé ; au prochain passage après le 2026-11-08, décisions par défaut (Q3 : phase 5 en propositions).

## Réapprovisionnement 2026-11-07 (quatrième passage)

Rien de nouveau : échéance des questions (2026-11-08) non passée, aucune issue `ready` possible. Plan inchangé.

- Issue #66 : branche feat/66-seed-structure, PR ouverte, en attente de revue.

## Dernière tâche (développeur)
- Issue #67, branche feat/67-seed-module, PR #70, état : ouverte, prête pour qa.

## Réapprovisionnement 2026-11-09

#66 et #67 sont mergées (PR #69, #70) ; lots marqués faits. Aucune issue `ready` possible : modules suivants attendent la validation du premier (Q3), phase 6 attend Q2 (défaut oui au 2026-11-15), #4 reste `a-cadrer`. Plan inchangé.

## Réapprovisionnement 2026-11-09 (second passage)

Issues #66 et #67 refermées (livrées par les PR #69 et #70, l'étiquette `ready` retirée pour que l'équipe ne les reprenne pas). Aucune nouvelle issue `ready` possible : modules suivants et phase 6 attendent Ange (Q3, Q2), #4 reste `a-cadrer`. Plan inchangé.

## Réapprovisionnement 2026-11-10

Bureau sans réponse d'Ange, aucune PR ouverte, Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 toujours `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-10 (second passage)

Même constat : aucune réponse d'Ange, aucune PR ouverte, Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-11

Aucune réponse d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-11 (second passage)

Revérifié : aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible (phase 6 non lancée sans accord). Plan inchangé.

## Réapprovisionnement 2026-11-12

Aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible (phase 6 non lancée sans accord). Plan inchangé.

## Réapprovisionnement 2026-11-12 (second passage)

Revérifié : aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-13

Aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-13 (second passage)

Revérifié : aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-14

Aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15, demain) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé ; à la prochaine passe après le 2026-11-15, Q2 passe en option A par défaut et les tests de bout en bout (phase 6) pourront être écrits.

## Réapprovisionnement 2026-11-14 (second passage)

Revérifié : aucun message d'Ange, aucune PR ouverte, seules #4 (`a-cadrer`) et le bureau sont ouvertes. Q2 (échéance 2026-11-15) et Q3 sans réponse. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-14 (troisième passage)

Aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-14 (quatrième passage)

Aucun message d'Ange, aucune PR ouverte. Q2 (échéance 2026-11-15) et Q3 sans réponse, #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Dernière tâche (développeur)

Issue #72, branche feat/72-e2e-production-maitrise, PR #75, état : ouverte, en attente de QA.

## Réapprovisionnement 2026-11-16 (second passage)

Aucun message d'Ange, aucune PR ouverte. Q5 (phases 7 et 8, défaut option A au 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible (règle « attendre validation » pour la phase suivante). Plan inchangé.

## Réapprovisionnement 2026-11-17 (second passage)

Revérifié : aucun message d'Ange, aucune PR ouverte. Q5 (échéance 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-17

Aucun message d'Ange, aucune PR ouverte. Q5 (échéance 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible (phases 7 et 8 attendent l'accord de Q5). Plan inchangé.

## Réapprovisionnement 2026-11-18

Aucun message d'Ange, aucune PR ouverte. Q5 (échéance 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible (phases 7 et 8 attendent l'accord de Q5). Plan inchangé.

## Réapprovisionnement 2026-11-18 (second passage)

Revérifié : aucune réponse d'Ange, aucune PR ouverte. Q5 (échéance 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-19

Aucun message d'Ange, aucune PR ouverte. Q5 (phases 7 et 8, échéance 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-19 (second passage)

Revérifié : aucune réponse d'Ange, aucune PR ouverte, seules #4 (`a-cadrer`) et le bureau sont ouvertes. Q5 (échéance 2026-11-22), Q3 et Q4 sans réponse. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-20

Aucune réponse d'Ange, aucune PR ouverte, seules #4 (`a-cadrer`) et le bureau sont ouvertes. Q5 (phases 7 et 8, défaut option A au 2026-11-22), Q3 et Q4 sans réponse. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-20 (second passage)

Revérifié : aucun message d'Ange, aucune PR ouverte. Q5 (défaut option A au 2026-11-22), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible. Plan inchangé.

## Réapprovisionnement 2026-11-21

Aucun message d'Ange, aucune PR ouverte, seules #4 (`a-cadrer`) et le bureau sont ouvertes. Q5 (phases 7 et 8, défaut option A demain 2026-11-22), Q3 et Q4 sans réponse. Aucune issue `ready` possible. Plan inchangé ; après le 2026-11-22, Q5 passe en option A et les issues Docker et documentation pourront être écrites.

## Réapprovisionnement 2026-11-21

Aucun message d'Ange, aucune PR ouverte. Q5 (échéance 2026-11-22, demain), Q3 et Q4 sans réponse ; #4 `a-cadrer`. Aucune issue `ready` possible (phases 7 et 8 attendent Q5). Plan inchangé ; au prochain passage après le 2026-11-22, Q5 passe en option A et les issues Docker et documentation pourront être écrites.

## Réapprovisionnement 2026-11-22

Q5 passée en option A par défaut. Plan : 1. #76 « Docker de production : configuration reproductible » (touche des fichiers protégés : PR relue par Ange) ; 2. #77 « Documentation : README à jour, architecture et guide du contenu » (indépendante). Q3 et Q4 attendent toujours Ange ; #4 reste `a-cadrer`.

## Réapprovisionnement 2026-11-22 (second passage)

#77 livrée (PR #79) : `ready` retiré, lot fait. Reste #76 (`ready`) : PR #78 en brouillon, bloquée par le contrôleur sur les Dockerfile de production et `.env.example` ; rien d'autre à écrire (Q3 et Q4 attendent Ange, #4 `a-cadrer`, phases suivantes non existantes au MVP).

## Tâche #77 (documentation)

- Branche feat/77-documentation, PR #79 (non brouillon), vérifications passées, en attente de qa.

## Réapprovisionnement 2026-11-23

#80 livrée (PR #82) : issue refermée, `ready` retiré, lot fait. Plus rien de prêt. Reste #76 (bloquée, Q6), Q3 et Q4 attendent Ange, #4 `a-cadrer`. Plan : aucune issue à jouer avant la réponse d'Ange.

## Réapprovisionnement 2026-11-23 (second passage)

Revérifié : aucune réponse d'Ange. Seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes. Q3, Q4, Q6 sans réponse (relance 2026-11-29), aucune échéance passée. Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-24

Aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sans réponse (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-24 (second passage)

Revérifié : aucun message d'Ange. Seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-25

Aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-25 (second passage)

Revérifié : aucun message d'Ange. Seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-26

Aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-26 (second passage)

Revérifié : aucun message d'Ange dans le bureau, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-27

Aucun message d'Ange, seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-27 (second passage)

Revérifié : aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-28

Aucun message d'Ange. Seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes ; PR #78 en brouillon. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-28 (second passage)

Revérifié : aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sans échéance passée (relance 2026-11-29). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-29

Aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 sont à relancer ce jour et ne s'appliquent jamais par défaut. Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-30

Aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 attendent Ange (relance 2026-12-06). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-29 (second passage)

Revérifié : aucun message d'Ange, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 à relancer ce jour, jamais appliquées par défaut. Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-11-30 (second passage)

Revérifié : aucun message d'Ange, aucune issue `ready`. Seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes. Q3, Q4, Q6 attendent Ange (relance 2026-12-06). Plan inchangé.

## Réapprovisionnement 2026-12-01

Aucun message d'Ange. Seules #76 (bloquée, Q6), #4 (`a-cadrer`) et le bureau sont ouvertes. Q3, Q4, Q6 attendent Ange (relance 2026-12-06). Aucune issue `ready` possible ; plan inchangé.

## Réapprovisionnement 2026-12-01 (second passage)

Revérifié : aucun message d'Ange dans le bureau, seule la PR #78 (brouillon, bloquée) est ouverte. Q3, Q4, Q6 attendent Ange (relance 2026-12-06). Aucune issue `ready` possible ; plan inchangé.
