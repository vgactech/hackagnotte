# MOD-09 — Récompenses et versements

**Priorité :** P0  
**État :** spécifié, non implémenté  
**Restriction :** simulation uniquement jusqu'à validation des conditions réelles.

## Objectif
Calculer les récompenses et organiser leur versement aux bénéficiaires admissibles.

## Responsabilités
- montant net distribuable ;
- allocations 50/30/20 ;
- gestion des égalités ;
- bénéficiaires solo ou équipe ;
- consentement et vérification ;
- états de versement ;
- rapprochement et relevé final.

## Règles
- calcul en centimes ;
- somme des allocations égale au montant distribuable ;
- frais, remboursements, chargebacks et réserves séparés ;
- aucune distribution fondée sur le classement du jury ;
- aucun versement réel sans bénéficiaire vérifié et autorisation requise ;
- aucune relance de paiement sans vérifier l'état de la précédente.

## Critères d'acceptation
Tester 1, 2, 3 et plusieurs projets ; égalités ; répartition d'équipe ; bénéficiaire non vérifié ; paiement échoué ; remboursement et contestation. La simulation ne doit jamais déclencher un transfert réel.

## Dépendances
MOD-03, MOD-08 et MOD-12.
