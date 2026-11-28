# R001 — Cadrage fonctionnel et architecture produit V1

- **Projet :** HackaGnotte
- **Type :** spécification fonctionnelle initiale
- **Version :** 1.0
- **État :** spécifié, non implémenté
- **Public cible :** équipe produit, équipe de réalisation et agent Lovable

## 1. Mission

HackaGnotte permet à des participants de hackathons de constituer une cagnotte communautaire, de présenter des projets en solo ou en équipe, puis d'évaluer les projets des autres participants. Le classement issu de ces votes détermine la répartition de la cagnotte selon la règle 50 % / 30 % / 20 %.

La plateforme ne remplace ni l'organisateur du hackathon ni son jury. Elle fournit un mécanisme communautaire distinct.

## 2. Principes structurants

1. Un hackathon peut exister sur HackaGnotte sans inscription ni intégration de son organisateur officiel.
2. Un participant peut créer la page de cagnotte associée à un hackathon.
3. La plateforme doit distinguer un hackathon déclaré par un participant d'un événement officiellement vérifié.
4. Chaque personne participe avec son propre compte, même lorsqu'elle appartient à une équipe.
5. Un projet est porté soit par une personne seule, soit par une équipe.
6. Une vidéo de démonstration est obligatoire pour toute soumission recevable.
7. Le dépôt GitHub est facultatif.
8. Les votes sont réservés aux participants admissibles et portent uniquement sur les projets des autres participants.
9. Tous les projets admissibles sont votables, indépendamment de la sélection du jury.
10. Le classement du jury et le classement communautaire sont séparés dans les données, les écrans et les communications.
11. Les règles et les dates sont figées avant l'ouverture des soumissions.
12. Toute opération financière et toute modification administrative sensible doivent être traçables.

## 3. Acteurs

- **Visiteur :** consulte les pages publiques, les règles, les projets publiés et les résultats publics.
- **Participant :** possède un compte, rejoint un hackathon, effectue sa contribution selon les règles validées, peut créer ou rejoindre une équipe, soumettre un projet et voter.
- **Créateur de cagnotte :** participant qui crée la page d'un hackathon et renseigne les informations et échéances. Il ne devient pas automatiquement organisateur officiel.
- **Responsable d'équipe :** invite les membres, prépare la soumission et gère les informations de l'équipe.
- **Membre d'équipe :** confirme son appartenance, consulte la soumission et dispose individuellement de ses droits de participant.
- **Administrateur de plateforme :** modère les contenus, traite les signalements, supervise les événements et les incidents. Il ne peut pas modifier silencieusement les votes ou les écritures financières.
- **Bénéficiaire d'un prix :** personne ou équipe classée parmi les trois premières et ayant satisfait aux conditions de versement.

## 4. Parcours fonctionnel

### 4.1 Découverte et création

Un visiteur peut consulter les hackathons actifs et leurs règles. Un participant connecté peut créer une cagnotte en indiquant au minimum :

- nom de l'événement ;
- description et règlement ;
- URL officielle ou source publique, si disponible ;
- organisateur déclaré, si connu ;
- date et heure de début ;
- date et heure de fin ;
- deadline officielle des soumissions ;
- fuseau horaire ;
- date et heure de clôture des votes ;
- devise ;
- conditions de participation et de contribution ;
- statut de vérification de l'événement.

La deadline de soumission doit être compatible avec la fin officielle de l'événement. Elle ne peut pas être prolongée après publication sans une opération administrative explicite, visible et journalisée.

### 4.2 Inscription et contribution

Le modèle demandé prévoit une contribution à partir de **5 EUR**, avec possibilité de contribuer davantage.

La contribution doit être enregistrée séparément de l'inscription, du droit de vote et de la soumission afin de permettre une adaptation du modèle après validation juridique. La règle métier finale qui conditionne ou non l'accès à la participation par un paiement est un point bloquant avant les paiements réels.

Chaque contribution possède un montant, une devise, un participant, un hackathon, une référence de paiement externe, un état, des dates et un historique. Les états minimums sont : créée, en attente, payée, échouée, expirée, remboursée partiellement, remboursée, contestée/chargeback.

Un participant n'est considéré comme ayant payé qu'après vérification serveur du statut réel auprès du prestataire. Le retour navigateur ne constitue jamais une preuve de paiement.

Les contributions multiples, les remboursements, les paiements en double, les frais du prestataire et les contestations doivent être gérés explicitement. Le total affiché doit distinguer :
- montant brut encaissé ;
- frais de paiement ;
- remboursements et contestations ;
- montant net disponible ;
- montant réservé ou distribuable.

Aucun frais de plateforme ne doit être prélevé en V1 sans décision explicite et affichage préalable.

### 4.3 Équipes

Un participant peut :
- créer une équipe ;
- définir son nom et sa présentation ;
- inviter des membres ;
- accepter ou refuser une invitation ;
- quitter une équipe avant la clôture des soumissions ;
- désigner un responsable.

Règles proposées :
- une personne ne peut appartenir qu'à une seule équipe par hackathon ;
- une équipe ne peut présenter qu'un seul projet par hackathon ;
- un participant solo ne peut pas soumettre un second projet dans le même hackathon ;
- tous les membres sont des comptes individuels ;
- la liste des membres est figée à la deadline des soumissions ;
- les changements de composition après cette deadline sont interdits, sauf correction administrative exceptionnelle et auditée.

L'appartenance à une équipe entraîne l'interdiction de voter pour le projet de cette équipe, même si le participant n'a pas rédigé la soumission.

### 4.4 Soumission d'un projet

Champs minimums :
- titre ;
- slogan ou résumé court ;
- description détaillée ;
- nom du projet ;
- équipe ou participant porteur ;
- vidéo de démonstration obligatoire ;
- URL de la vidéo ;
- lien GitHub facultatif ;
- visuel facultatif ;
- date de soumission ;
- état de modération.

La vidéo doit être accessible aux votants pendant toute la période de vote. Une vidéo privée, supprimée ou inaccessible rend la soumission incomplète jusqu'à correction avant la deadline. La plateforme doit afficher clairement les formats et plateformes vidéo acceptés.

États d'une soumission : brouillon, soumise, à vérifier, publiée, refusée, retirée avant deadline, verrouillée après deadline.

Un projet refusé doit avoir un motif visible pour son auteur et une possibilité de correction avant la deadline, si le temps le permet.

### 4.5 Cycle de vie du hackathon

États minimums :
- brouillon ;
- publié ;
- inscriptions/contributions ouvertes ;
- soumissions ouvertes ;
- soumissions clôturées ;
- vote ouvert ;
- vote clôturé ;
- résultats publiés ;
- versements en préparation ;
- versements terminés ;
- annulé.

Transitions :
1. Les soumissions ne sont possibles que pendant la fenêtre autorisée.
2. À la deadline officielle, les soumissions sont automatiquement verrouillées.
3. Le vote ne peut commencer qu'après cette clôture.
4. Le vote s'arrête à la première des deux conditions : tous les votants admissibles ont terminé, ou l'heure limite du vote est atteinte. Une heure limite est obligatoire pour éviter un scrutin qui ne se termine jamais.
5. Le classement n'est final qu'après clôture du vote et contrôles antifraude.
6. Les versements ne commencent qu'après validation du résultat, des bénéficiaires et des conditions réglementaires.

Chaque événement utilise son fuseau horaire. Les échéances sont conservées sans ambiguïté et affichées dans le fuseau local de l'événement.

### 4.6 Vote communautaire

Règles demandées :
- le vote s'ouvre après la deadline de soumission ;
- seuls les participants admissibles votent ;
- chaque participant vote avec son propre compte ;
- un participant ne peut pas voter pour son propre projet ;
- un membre d'équipe ne peut pas voter pour le projet de son équipe ;
- les projets non sélectionnés par le jury restent votables ;
- le jury officiel n'intervient pas dans le calcul communautaire ;
- chaque projet peut recevoir une note entière de 5 à 10 étoiles ;
- un votant ne peut enregistrer qu'une note par projet ;
- les doublons sont empêchés côté serveur.

Règle de calcul recommandée : utiliser la **moyenne des notes valides**, et non la somme brute, pour éviter de favoriser un projet simplement parce qu'il a reçu davantage de votes. Afficher aussi le nombre de votes reçus. La formule et les règles de départage doivent être publiques avant l'ouverture du scrutin.

Les résultats intermédiaires détaillés restent masqués pendant le vote afin de limiter les effets d'entraînement et les manipulations. Une barre de progression peut indiquer le nombre de votes enregistrés sans dévoiler les scores.

La plateforme doit prévoir les votes incomplets, les abstentions, les projets ayant trop peu de votes, les comptes suspendus et les contestations. Le seuil minimal de votes valides par projet reste à décider.

### 4.7 Classement

Après clôture, afficher tous les projets admissibles dans un tableau classé du premier au dernier, avec :
- rang ;
- titre du projet ;
- équipe ou auteur ;
- moyenne des étoiles ;
- nombre de votes valides ;
- lien vers la vidéo ;
- lien GitHub s'il existe ;
- statut de validation du résultat.

Le classement communautaire doit être visuellement distinct de tout résultat du jury.

En cas d'égalité, règle recommandée : les pourcentages des rangs concernés sont additionnés puis répartis équitablement entre les projets ex æquo. Exemple : deux projets ex æquo en première position se partagent les 80 % des deux premières places. Les règles d'arrondi au centime doivent être déterministes et documentées.

### 4.8 Cagnotte et répartition

Répartition cible du montant net distribuable :
- première place : 50 % ;
- deuxième place : 30 % ;
- troisième place : 20 %.

Le montant brut collecté ne doit pas être confondu avec le montant net distribuable. Les frais du prestataire, remboursements, contestations, réserves et frais éventuels doivent être visibles et traités selon les conditions annoncées.

Les calculs sont réalisés en centimes d'euro. Le système doit conserver le détail de chaque opération et produire un relevé final réconciliable.

Pour les équipes, la règle de répartition interne du prix doit être connue avant le vote. Proposition V1 : répartition égale entre les membres figés de l'équipe, avec consentement de chaque membre et vérification des bénéficiaires avant tout versement. Cette règle doit être confirmée.

### 4.9 Versements

Le versement est un processus distinct du calcul du classement. Il nécessite :
- résultat final publié ;
- bénéficiaires identifiés ;
- informations de paiement et vérifications requises par le prestataire ;
- absence de blocage ou contestation en cours ;
- montant final réconcilié ;
- validation des conditions réglementaires.

Un versement peut être en attente, prêt, initié, en traitement, payé, échoué, bloqué ou retourné. Les erreurs ne doivent jamais déclencher un second paiement automatique sans contrôle de l'opération précédente.

### 4.10 Notifications

Notifications prévues :
- inscription confirmée ;
- contribution confirmée ou échouée ;
- invitation et réponse d'équipe ;
- rappel avant deadline ;
- soumission reçue ou à corriger ;
- ouverture du vote ;
- rappel de vote ;
- clôture du vote ;
- résultats publiés ;
- vérification de bénéficiaire nécessaire ;
- versement initié, confirmé ou bloqué ;
- signalement ou décision de modération.

Les notifications doivent être idempotentes, horodatées et consultables dans un centre de notifications.

### 4.11 Administration et modération

L'administration doit permettre :
- recherche et consultation des hackathons ;
- vérification ou signalement d'un événement ;
- modération des vidéos, projets et équipes ;
- suspension d'un compte en cas d'abus ;
- consultation des paiements et rapprochements ;
- gestion des remboursements selon les droits autorisés ;
- ouverture d'une enquête antifraude ;
- clôture exceptionnelle d'un scrutin avec motif ;
- publication ou suspension des résultats ;
- suivi des versements ;
- export d'un rapport de clôture.

Aucun administrateur ne doit pouvoir changer une note ou un classement sans trace, motif, auteur, date et historique avant/après. Les actions financières sensibles doivent avoir une confirmation explicite et un journal d'audit.

## 5. Architecture fonctionnelle modulaire

La V1 est organisée en modules indépendants, chacun avec responsabilités, données, règles, tests et critères d'acceptation propres.

1. Identité et comptes participants.
2. Hackathons et cagnottes.
3. Contributions et paiements.
4. Équipes et invitations.
5. Projets et soumissions.
6. Cycle de vie et échéances.
7. Votes.
8. Classement et résultats.
9. Récompenses et versements.
10. Notifications.
11. Administration et modération.
12. Sécurité, conformité et audit.

Les modules ne doivent pas contourner les règles métier d'un autre module. Les transitions critiques sont contrôlées côté serveur. Les opérations financières et les résultats de vote sont conservés dans un historique vérifiable.

## 6. Modèle de données conceptuel

Entités minimales :
- User
- ParticipantProfile
- Hackathon
- HackathonRules
- Contribution
- Payment
- Team
- TeamMembership
- TeamInvitation
- Project
- Submission
- Vote
- VoteEligibility
- Ranking
- PrizePool
- PrizeAllocation
- PayoutRecipient
- Payout
- Notification
- ModerationCase
- AuditEvent

Relations essentielles :
- un Hackathon possède une cagnotte, des participants, des équipes, des projets, des votes et un classement ;
- une Contribution appartient à un participant et à un hackathon ;
- une Team possède des membres et au plus une soumission ;
- une Submission appartient à un porteur solo ou à une équipe ;
- un Vote relie un votant admissible à un projet distinct de son propre projet ;
- un Ranking est calculé à partir des votes valides clôturés ;
- un PrizeAllocation relie un rang, un montant et un ou plusieurs bénéficiaires ;
- chaque action critique génère un AuditEvent.

## 7. Intégration Mollie — exigences fonctionnelles

- Distinguer strictement environnement de test et environnement réel.
- Ne jamais exposer une clé secrète dans le navigateur ou dans le dépôt.
- Créer une référence interne unique pour chaque intention de paiement.
- Vérifier le statut réel du paiement auprès de Mollie lors du webhook.
- Tolérer les webhooks répétés et les événements reçus dans le désordre.
- Réconcilier paiements, remboursements, contestations et soldes.
- Ne jamais déclarer une contribution payée uniquement après la redirection de checkout.
- Étudier le modèle Mollie Connect adapté à la collecte et à la distribution à plusieurs bénéficiaires.
- Confirmer l'éligibilité des bénéficiaires, les exigences d'onboarding, les frais, les délais, les limites et l'autorisation de distribution avant de promettre un paiement réel.

Les mécanismes Mollie disponibles et leur activation dépendent du modèle de compte et de l'approbation du prestataire. La documentation technique ne vaut pas autorisation contractuelle.

## 8. Sécurité, équité et confidentialité

- Vérification d'adresse e-mail avant les actions sensibles.
- Un compte individuel par participant et par personne selon les règles d'identité adoptées.
- Contrôles de fréquence et de création de comptes.
- Éligibilité de vote calculée côté serveur.
- Interdiction serveur du vote pour soi-même et son équipe.
- Un seul vote actif par votant et projet.
- Journal des modifications de soumission, des votes et des actions administratives.
- Détection des comportements anormaux et procédure de contestation.
- Accès minimal aux données personnelles.
- Séparation des informations publiques, privées et financières.
- Protection des secrets et des données de paiement.
- Sauvegarde, reprise après incident et surveillance.
- Procédure d'annulation et de remboursement documentée.
- Aucun versement réel en mode test.

## 9. Écrans minimums de la V1

1. Accueil et liste des hackathons.
2. Détail public d'un hackathon et de sa cagnotte.
3. Inscription, connexion et profil.
4. Contribution et confirmation de paiement.
5. Tableau de bord participant.
6. Création et gestion d'équipe.
7. Création et édition de projet.
8. Liste des projets et page de présentation vidéo.
9. Interface de vote.
10. Classement final communautaire.
11. Détail de la cagnotte et répartition.
12. Espace de suivi des récompenses.
13. Centre de notifications.
14. Console d'administration et de modération.
15. Pages de règlement, confidentialité, conditions et aide.

## 10. Démonstration hackathon

La documentation de l'événement fournie indique, pour le Launch Day du 28 novembre à Paris, une clôture des soumissions à 17 h 45, l'annonce des finalistes du jury à 18 h 45 et l'annonce des gagnants du jury à 19 h 45.

Pour une démonstration sur ce calendrier :
- 17 h 45 : verrouillage des soumissions ;
- après 17 h 45 : ouverture des votes communautaires ;
- avant 19 h 30 : clôture recommandée du vote communautaire ;
- vers 19 h 35 : publication du classement communautaire si les contrôles sont terminés ;
- 19 h 45 : annonce officielle du jury, affichée séparément.

Ce calendrier est un scénario de démonstration, pas une règle universelle. Si tous les votes ne sont pas terminés, l'heure de clôture publiée s'applique et les résultats restent indiqués comme provisoires jusqu'aux contrôles nécessaires.

## 11. Hors périmètre de la V1

- Application mobile native.
- Gestion complète des événements par les organisateurs officiels.
- Votes du jury dans HackaGnotte.
- Arbitrage automatique des litiges complexes.
- Récompenses en cryptoactifs.
- Paiements multidevises.
- Système de sponsors et de dons récurrents.
- Répartition personnalisée complexe des prix d'équipe.
- Classements publics en temps réel pendant le vote.

Ces sujets pourront être étudiés après stabilisation de la V1.

## 12. Définition de « prêt pour le live »

La V1 n'est prête que si :
- tous les parcours principaux fonctionnent sur mobile et ordinateur ;
- le cycle de vie respecte les deadlines ;
- une vidéo est obligatoire et vérifiée ;
- les votes personnels et d'équipe sont bloqués ;
- les votes commencent uniquement après la clôture des soumissions ;
- les projets non retenus par le jury restent votables ;
- le classement est reproductible à partir des votes valides ;
- la règle 50/30/20 est testée, y compris les égalités ;
- les paiements de test sont réconciliés ;
- les webhooks répétés ne créent pas de doublons ;
- les paiements réels et versements sont désactivés tant que les validations requises ne sont pas acquises ;
- les règles, frais, délais et bénéficiaires sont clairement affichés ;
- les scénarios d'échec, d'annulation et de fraude sont testés ;
- les résultats et opérations peuvent être audités.

---
**Fin du rapport R001.**
