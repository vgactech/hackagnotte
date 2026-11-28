# MOD-01 — Identité et participants

**Priorité :** P0  
**État :** spécifié, non implémenté

## Objectif
Fournir un compte individuel à chaque personne qui participe à HackaGnotte.

## Responsabilités
- inscription, connexion et déconnexion ;
- vérification de l'adresse e-mail ;
- profil public minimal ;
- préférences et consentements ;
- statut du compte : actif, limité, suspendu, fermé ;
- gestion des rôles et permissions ;
- récupération de compte ;
- historique des actions sensibles.

## Règles
- chaque membre d'équipe conserve son compte individuel ;
- un compte suspendu ne peut pas voter ni soumettre ;
- les droits de participant sont propres à chaque hackathon ;
- les données personnelles non nécessaires ne sont pas publiques ;
- la vérification d'identité renforcée des bénéficiaires dépend des obligations applicables et du prestataire.

## Critères d'acceptation
- inscription et vérification fonctionnelles ;
- récupération sécurisée ;
- permissions vérifiées côté serveur ;
- profil consultable et modifiable selon les droits ;
- suspension effective sur les opérations sensibles ;
- actions importantes journalisées.

## Dépendances
Aucune dépendance fonctionnelle préalable. Socle des modules 02 à 11.
