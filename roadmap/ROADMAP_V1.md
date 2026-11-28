# Roadmap — HackaGnotte V1

- **Version :** 1.0
- **État :** plan de réalisation
- **Référence fonctionnelle :** R001
- **Décisions et blocages :** R002

## Objectif de livraison

Livrer une expérience complète et démontrable : création d'un hackathon/cagnotte, inscription, contribution en environnement de test, équipes, soumission vidéo, fermeture automatique à la deadline, vote post-deadline, classement complet et simulation de répartition 50/30/20.

Les paiements réels et les versements réels ne font pas partie du périmètre activable tant que les conditions juridiques, contractuelles et de vérification Mollie ne sont pas satisfaites.

## Priorités

- **P0 — Bloquant :** indispensable pour démontrer le parcours et garantir les règles fondamentales.
- **P1 — Important :** nécessaire à une V1 fiable et exploitable.
- **P2 — Après V1 :** amélioration ou extension non nécessaire à la première démonstration.

## Phase 0 — Cadrage, risques et décisions (P0)

Travaux :
- valider les règles de contribution, d'éligibilité et de récompense ;
- obtenir une analyse juridique du modèle de cagnotte et de prix ;
- vérifier l'éligibilité du modèle de collecte et de distribution auprès de Mollie ;
- confirmer les règles de vote, les égalités, les équipes et les annulations ;
- fixer les dates, fuseaux horaires et états de cycle de vie ;
- confirmer les règles de confidentialité et les conditions d'utilisation.

Livrables :
- R001 et R002 à jour ;
- registre des décisions ;
- liste des blocages levés et non levés ;
- scénario de démonstration.

Critère de sortie : aucun comportement financier ambigu ne doit être présenté comme autorisé en production.

## Phase 1 — Socle produit et identité (P0)

Modules :
- identité et comptes ;
- profil participant ;
- rôles et permissions ;
- pages publiques ;
- navigation responsive ;
- journal d'audit initial.

Critères d'acceptation :
- inscription et connexion ;
- vérification du compte ;
- un profil individuel par participant ;
- accès public limité aux informations publiques ;
- actions sensibles protégées ;
- affichage mobile et desktop cohérent.

## Phase 2 — Hackathons et cagnottes (P0)

Modules :
- création et consultation de hackathon ;
- règles et calendrier ;
- statut vérifié/non vérifié ;
- page de cagnotte ;
- gestion du cycle de vie.

Critères d'acceptation :
- un participant peut créer une page ;
- toutes les dates et le fuseau horaire sont obligatoires ;
- deadline de soumission visible ;
- une deadline publiée ne peut pas être déplacée silencieusement ;
- les transitions de statut sont cohérentes ;
- les événements similaires peuvent être signalés.

## Phase 3 — Contributions et paiements de test (P0)

Modules :
- intention de contribution ;
- checkout Mollie test ;
- webhooks ;
- rapprochement ;
- états de paiement ;
- historique et reçus.

Critères d'acceptation :
- contribution minimale configurée à 5 EUR pour le scénario de test ;
- paiement en attente tant que le prestataire ne confirme pas ;
- paiement réussi uniquement après vérification serveur ;
- webhook répété sans double comptabilisation ;
- paiement échoué, expiré et annulé traités ;
- frais, brut et net séparés ;
- aucun secret côté client ;
- aucun paiement réel activé par défaut.

## Phase 4 — Équipes et soumissions (P0)

Modules :
- création d'équipe ;
- invitations et acceptations ;
- gestion des membres ;
- projet solo ou équipe ;
- vidéo obligatoire ;
- GitHub facultatif ;
- modération et verrouillage.

Critères d'acceptation :
- un participant ne rejoint qu'une équipe par hackathon ;
- une équipe ne soumet qu'un projet ;
- une personne seule ne soumet qu'un projet ;
- vidéo obligatoire et accessible ;
- GitHub facultatif ;
- roster figé à la deadline ;
- soumission impossible après la deadline ;
- refus avec motif et historique.

## Phase 5 — Vote communautaire (P0)

Modules :
- calcul d'éligibilité ;
- ouverture automatique après clôture des soumissions ;
- interface de vote ;
- notes de 5 à 10 ;
- prévention des votes personnels et d'équipe ;
- clôture du scrutin.

Critères d'acceptation :
- aucun vote avant la deadline ;
- aucun vote sur son propre projet ou celui de son équipe ;
- tous les projets admissibles restent votables, sans filtre lié au jury ;
- une note active par votant et projet ;
- modification permise uniquement avant clôture si cette règle est retenue ;
- résultats cachés pendant le scrutin ;
- heure limite obligatoire ;
- historique des opérations de vote.

## Phase 6 — Classement et récompenses simulées (P0)

Modules :
- calcul de moyenne ;
- seuil minimal de votes ;
- départage ;
- classement complet ;
- calcul des parts 50/30/20 ;
- ventilation des prix d'équipe ;
- relevé financier.

Critères d'acceptation :
- classement reproductible ;
- affichage du premier au dernier ;
- nombre de votes visible ;
- projets sous le seuil clairement signalés ;
- égalités traitées selon la règle publiée ;
- calcul en centimes ;
- somme des allocations égale au montant distribuable ;
- simulation sans transfert réel.

## Phase 7 — Administration, modération et notifications (P1)

Modules :
- console d'administration ;
- signalements ;
- suspension ;
- gestion des incidents ;
- notifications ;
- export des résultats et rapports.

Critères d'acceptation :
- actions sensibles journalisées ;
- aucun changement silencieux d'un vote ou d'un montant ;
- motifs de modération consultables ;
- rappels de deadlines ;
- notifications de clôture et de résultat ;
- exports cohérents avec les données affichées.

## Phase 8 — Qualité, sécurité et répétition live (P0)

Scénarios à exécuter :
1. participant solo, paiement de test réussi, soumission et vote ;
2. équipe de plusieurs membres, soumission commune et interdiction d'autovote ;
3. paiement échoué puis nouvelle tentative ;
4. webhook reçu plusieurs fois ;
5. participant qui ne vote pas ;
6. fermeture automatique à la deadline ;
7. vote ouvert seulement après fermeture ;
8. projet non retenu par le jury mais classé par la communauté ;
9. égalité entre deux projets ;
10. moins de trois projets admissibles ;
11. projet vidéo inaccessible ;
12. bénéficiaire de prix non vérifié ;
13. remboursement ou chargeback ;
14. annulation du hackathon ;
15. tentative de vote multiple ou de vote sur son équipe.

Critères de sortie :
- aucun défaut bloquant ouvert ;
- parcours complet exécuté sur mobile et desktop ;
- calculs vérifiés par des tests indépendants ;
- démonstration reproductible ;
- mode test explicitement signalé ;
- aucun versement réel possible sans levée des blocages.

## Phase 9 — Activation réelle (conditionnelle, P0 de conformité)

Cette phase n'est ouverte qu'après :
- avis juridique favorable ;
- validation du modèle par Mollie ;
- compte et profil de paiement approuvés ;
- processus de bénéficiaires et vérifications finalisés ;
- politique de remboursement et chargeback publiée ;
- conditions, confidentialité et obligations fiscales examinées ;
- tests de bout en bout avec montants et bénéficiaires contrôlés.

L'activation réelle est une décision explicite et distincte de la mise en ligne de la démonstration.

## Backlog P2

- application mobile native ;
- multilingue étendu ;
- multi-devises ;
- sponsors ;
- dons récurrents ;
- intégration officielle aux systèmes des organisateurs ;
- badges et récompenses non financières ;
- analytics avancées ;
- arbitrage et appels sophistiqués ;
- automatisation avancée des contrôles antifraude.

## Règles de conduite pour l'agent Lovable

1. Lire R001, R002 et cette roadmap avant de commencer.
2. Implémenter un module à la fois et respecter ses frontières.
3. Ne pas inventer une règle ouverte : la signaler et demander un arbitrage.
4. Ne jamais marquer une fonctionnalité comme terminée sans test correspondant.
5. Ne pas faire confiance au navigateur pour les paiements, l'éligibilité ou le calcul des votes.
6. Ne pas activer les paiements réels ni les versements en l'absence de validation.
7. Mettre à jour la documentation et les critères d'acceptation avec chaque changement.
8. Conserver un backlog des anomalies et des décisions non résolues.
9. Ne pas supprimer une fonctionnalité déjà validée sans décision documentée.
10. Présenter un état vérifiable : spécifié, en cours, implémenté, testé, validé en environnement de test, autorisé en production.

---
**Fin de la roadmap V1.**
