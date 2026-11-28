# MOD-06 — Cycle de vie et deadlines

**Priorité :** P0  
**État :** spécifié, non implémenté

## Objectif
Orchestrer les états du hackathon et garantir le respect du calendrier.

## Responsabilités
- fuseau horaire ;
- dates de début et fin ;
- deadline des soumissions ;
- ouverture et fermeture du vote ;
- transitions automatiques ;
- notifications de transition ;
- fermeture exceptionnelle auditée.

## Règles
- deadline officielle obligatoire ;
- les soumissions ferment automatiquement à l'heure définie ;
- le vote commence seulement après cette fermeture ;
- le vote possède une heure limite ;
- le scrutin peut fermer plus tôt si tous les votes admissibles sont terminés ;
- aucun changement silencieux de date.

## Critères d'acceptation
Tester les transitions, les changements d'heure, les fuseaux, les retards, les tentatives de soumission après deadline et les fermetures répétées.

## Dépendances
MOD-02, MOD-05, MOD-07 et MOD-12.
