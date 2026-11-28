# Catalogue des modules — HackaGnotte

Chaque module est une unité fonctionnelle autonome avec ses responsabilités, ses règles, ses tests et ses critères d'acceptation. Le catalogue ne constitue pas une preuve d'implémentation.

## Principes de modularité

- Un module possède un périmètre et des responsabilités explicites.
- Un module ne modifie pas directement les données internes d'un autre module.
- Les échanges passent par des contrats fonctionnels documentés.
- Les règles sensibles sont vérifiées côté serveur.
- Les erreurs et transitions importantes sont journalisées.
- Chaque module dispose de tests unitaires, d'intégration et de parcours.
- Les dépendances sont explicites ; aucun module ne doit être dupliqué.

## Modules

| ID | Module | Responsabilité | Priorité |
|---|---|---|---|
| MOD-01 | Identité et participants | Comptes, profils, sessions, statut participant | P0 |
| MOD-02 | Hackathons et cagnottes | Création, pages publiques, règles, calendrier | P0 |
| MOD-03 | Contributions et paiements | Contributions, Mollie, statuts, rapprochement | P0 |
| MOD-04 | Équipes | Équipes, invitations, membres, roster | P0 |
| MOD-05 | Projets et soumissions | Formulaires, vidéo obligatoire, GitHub facultatif | P0 |
| MOD-06 | Cycle de vie | Deadlines, états et transitions | P0 |
| MOD-07 | Votes | Éligibilité, notes, prévention de l'autovote | P0 |
| MOD-08 | Classement | Moyennes, seuils, égalités, affichage | P0 |
| MOD-09 | Récompenses et versements | Pool net, 50/30/20, bénéficiaires, versements | P0 |
| MOD-10 | Notifications | Rappels, événements et centre de notifications | P1 |
| MOD-11 | Administration et modération | Supervision, signalements, décisions et exports | P1 |
| MOD-12 | Sécurité, conformité et audit | Contrôles transversaux, confidentialité, traçabilité | P0 |

## Dépendances

- MOD-01 est le socle des modules participants.
- MOD-02 définit le hackathon et ses règles.
- MOD-03 dépend de MOD-01 et MOD-02.
- MOD-04 dépend de MOD-01 et MOD-02.
- MOD-05 dépend de MOD-01, MOD-02 et MOD-04.
- MOD-06 orchestre les périodes de MOD-02, MOD-05 et MOD-07.
- MOD-07 dépend de MOD-01, MOD-04, MOD-05 et MOD-06.
- MOD-08 dépend de MOD-07 et MOD-06.
- MOD-09 dépend de MOD-03, MOD-08 et des décisions de conformité.
- MOD-10 écoute les événements des modules sans en devenir propriétaire.
- MOD-11 supervise les modules via des opérations autorisées et journalisées.
- MOD-12 définit les exigences transversales applicables à tous les modules.

## Contrat commun d'un module

Chaque module doit documenter :
1. objectif ;
2. périmètre inclus et exclu ;
3. acteurs et permissions ;
4. données qu'il possède ;
5. opérations qu'il expose ;
6. règles métier ;
7. dépendances ;
8. événements émis et reçus ;
9. erreurs et cas limites ;
10. contrôles de sécurité ;
11. tests et critères d'acceptation ;
12. état réel d'avancement.

Voir les spécifications individuelles dans les sous-dossiers.
