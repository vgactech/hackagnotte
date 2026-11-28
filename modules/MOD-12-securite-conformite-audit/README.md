# MOD-12 — Sécurité, conformité et audit

**Priorité :** P0 transversal  
**État :** spécifié, non implémenté

## Objectif
Définir les contrôles communs de sécurité, confidentialité, conformité et traçabilité.

## Responsabilités
- contrôle d'accès ;
- protection des données personnelles ;
- gestion des secrets ;
- prévention du spam et des comptes multiples ;
- journalisation ;
- intégrité des votes et opérations financières ;
- sauvegarde et reprise ;
- suivi des incidents ;
- règles de conservation et suppression.

## Règles
- aucune confiance dans les données sensibles envoyées par le navigateur ;
- contrôle serveur de l'éligibilité, des votes, des montants et des transitions ;
- droits limités au besoin opérationnel ;
- secrets non versionnés ;
- accès aux données personnelles selon le rôle ;
- audit des actions critiques ;
- respect des obligations applicables en matière de données personnelles, paiements et récompenses ;
- paiements réels bloqués tant que les validations requises ne sont pas acquises.

## Critères d'acceptation
Tester accès non autorisé, falsification d'état, répétition de requête, fuite de données, webhook frauduleux, tentative d'autovote, export non autorisé, journal d'audit et restauration.

## Dépendances
Tous les modules.
