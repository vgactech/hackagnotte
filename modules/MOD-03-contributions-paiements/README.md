# MOD-03 — Contributions et paiements

**Priorité :** P0  
**État :** spécifié, non implémenté  
**Restriction :** environnement de test tant que les blocages de R002 ne sont pas levés.

## Objectif
Enregistrer les contributions et garantir une comptabilisation exacte des paiements.

## Responsabilités
- montant de contribution et devise ;
- création d'une intention de paiement ;
- parcours Mollie ;
- réception et vérification des webhooks ;
- historique des paiements ;
- remboursements et contestations ;
- rapprochement brut, frais, remboursements et net ;
- reçus et exports.

## Règles
- minimum fonctionnel demandé : 5 EUR ;
- les contributions supplémentaires ne donnent aucun poids de vote supplémentaire ;
- le statut payé vient d'une vérification serveur auprès de Mollie ;
- les webhooks répétés ne créent aucun doublon ;
- un paiement échoué n'est pas une contribution encaissée ;
- aucune clé secrète n'est accessible au navigateur ;
- les paiements réels restent désactivés avant validation juridique et contractuelle.

## Critères d'acceptation
Tester les états payé, en attente, échoué, annulé, expiré, remboursé et contesté. Vérifier les doublons, les reprises et le rapprochement. Le montant net doit être calculable et auditable.

## Dépendances
MOD-01, MOD-02 et MOD-12.
