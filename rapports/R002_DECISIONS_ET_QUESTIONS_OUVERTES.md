# R002 — Décisions proposées et questions ouvertes

- **Projet :** HackaGnotte
- **Version :** 1.0
- **État :** arbitrages proposés, décisions à confirmer
- **Rattachement :** R001 — Cadrage fonctionnel V1

## 1. Décisions déjà comprises

| ID | Sujet | Règle comprise |
|---|---|---|
| D-01 | Création | Un participant peut créer une cagnotte liée à un hackathon sans inscription de l'organisateur officiel. |
| D-02 | Contribution | Montant demandé à partir de 5 EUR, montant supérieur possible. |
| D-03 | Présentation | Participation solo ou en équipe. |
| D-04 | Vidéo | Vidéo de démonstration obligatoire. |
| D-05 | GitHub | Lien GitHub facultatif. |
| D-06 | Vote | Note entière de 5 à 10 étoiles. |
| D-07 | Anti-autovote | Interdiction de voter pour son propre projet ou celui de son équipe. |
| D-08 | Périmètre du vote | Tous les projets admissibles sont votables, qu'ils soient sélectionnés par le jury ou non. |
| D-09 | Jury | Vote du jury indépendant du vote communautaire. |
| D-10 | Calendrier | Les soumissions ferment à la deadline officielle ; les votes commencent après. |
| D-11 | Classement | Affichage de tous les projets, du premier au dernier, après clôture du scrutin. |
| D-12 | Récompenses | 50 % / 30 % / 20 % pour les trois premières places. |

## 2. Auto-réponses et recommandations

### A1 — Une contribution peut-elle donner plusieurs votes sur le même projet ?
**Réponse proposée : non.** Un compte ne dispose que d'une note active par projet. Il peut voter sur plusieurs projets distincts, mais ne peut pas multiplier artificiellement son poids sur un même projet.

### A2 — Une équipe vote-t-elle comme une seule entité ?
**Réponse proposée : non.** Chaque membre admissible vote individuellement avec son compte. En revanche, aucun membre ne peut voter pour le projet de son équipe.

### A3 — Faut-il additionner les étoiles ou calculer une moyenne ?
**Réponse proposée : moyenne des notes valides.** La somme brute favoriserait les projets ayant reçu plus de votes. Le nombre de votes doit rester affiché à côté de la moyenne.

### A4 — Les scores doivent-ils être visibles pendant le scrutin ?
**Réponse proposée : non.** Masquer les scores jusqu'à la clôture limite l'effet de troupeau et les stratégies de vote. Afficher seulement la progression globale du scrutin.

### A5 — Que faire si un participant ne vote jamais ?
**Réponse proposée :** définir une heure limite ferme. Le scrutin peut se fermer plus tôt si tous les votants admissibles ont terminé. Il ne doit jamais rester ouvert indéfiniment.

### A6 — Que faire en cas d'égalité ?
**Réponse proposée :** additionner les parts des places concernées et les répartir également entre les projets ex æquo. La règle d'arrondi doit être déterministe et annoncée avant le vote.

### A7 — Que faire si une équipe change après la deadline ?
**Réponse proposée :** figer la composition à la clôture des soumissions. Toute correction exceptionnelle est auditée et ne doit pas modifier l'éligibilité au vote sans justification.

### A8 — Comment empêcher un vote sur son équipe ?
**Réponse proposée :** contrôler l'appartenance actuelle et historique au hackathon, pas seulement le nom affiché du projet. Le contrôle doit être fait côté serveur.

### A9 — Qui reçoit le prix d'une équipe ?
**Réponse proposée :** répartition égale entre les membres confirmés avant la deadline, après consentement et vérification de chaque bénéficiaire. Cette règle reste à confirmer.

### A10 — Comment présenter un hackathon non affilié ?
**Réponse proposée :** afficher « événement déclaré par un participant — non vérifié » tant qu'une preuve ou confirmation officielle n'est pas obtenue. Ne pas laisser entendre qu'un organisateur a approuvé la cagnotte.

### A11 — Comment traiter les paiements ?
**Réponse proposée :** la confirmation provient du statut vérifié auprès de Mollie, pas du navigateur. Les webhooks répétés doivent être sans effet secondaire dupliqué. Les remboursements et contestations sont suivis séparément.

### A12 — Quelle base pour la répartition ?
**Réponse proposée :** le montant net distribuable, après frais de paiement, remboursements, contestations et réserves explicitement prévues. Le brut et le net doivent rester visibles.

## 3. Questions bloquantes avant paiement réel

### Q-01 — La contribution de 5 EUR est-elle obligatoire pour voter et soumettre ?
Le modèle initial le prévoit. Cependant, la qualification juridique d'une participation payante donnant accès à un prix doit être validée avant lancement réel. Le cadre français sur les jeux d'argent et de hasard rend ce point sensible, y compris pour des mécanismes faisant intervenir le savoir-faire.

**Décision provisoire :** ne pas activer les paiements réels ni conditionner l'accès au vote ou à la soumission dans la production avant avis juridique écrit. Prévoir un mode test pour la démonstration.

### Q-02 — La contribution est-elle un paiement unique ou peut-elle être répétée ?
Proposition : une contribution initiale minimale de 5 EUR, puis des contributions supplémentaires facultatives. Confirmer si les paiements multiples sont autorisés et s'ils modifient uniquement le montant de la cagnotte, jamais le poids du vote.

### Q-03 — Qui peut créer une cagnotte ?
Tout participant inscrit, ou seulement un compte vérifié ? Proposition : compte vérifié, avec limites anti-spam et signalement des événements frauduleux.

### Q-04 — Comment éviter les cagnottes dupliquées pour un même hackathon ?
Proposition : avertir lors de la création si un événement similaire existe, puis permettre une fusion administrative avec historique. Confirmer si une seule cagnotte officielle est permise par événement.

### Q-05 — Les frais Mollie sont-ils déduits de la cagnotte ?
Proposition : oui, calcul sur le net réellement disponible et affichage transparent des frais. Confirmer si la plateforme prélèvera un frais supplémentaire ; valeur par défaut recommandée pour V1 : 0 %.

### Q-06 — Chaque participant doit-il noter tous les autres projets ?
Proposition : autoriser le vote projet par projet, sans imposer une note à chaque projet. Confirmer si le vote est facultatif ou si un bulletin complet est obligatoire.

### Q-07 — Quel minimum de votes faut-il pour qu'un projet soit classé ?
Proposition : définir un seuil avant l'ouverture du vote. Un projet sous le seuil est affiché « nombre de votes insuffisant » et ne peut pas gagner automatiquement. Valeur initiale à confirmer : 3 ou 5 votes valides.

### Q-08 — Quelle est la durée du vote ?
Proposition : une date et heure de clôture obligatoires, configurées avant l'événement. Possibilité de clôture anticipée si tous les votes attendus sont reçus.

### Q-09 — Que se passe-t-il si moins de trois projets sont admissibles ?
Options : répartition entre les projets existants, remboursement des contributions, ou annulation de la cagnotte. Aucune option ne doit être choisie sans validation juridique et affichage préalable.

### Q-10 — Que se passe-t-il si un projet est disqualifié après le vote ?
Définir un processus de contestation, le remplacement éventuel du rang, le recalcul du classement et l'impact sur les versements.

### Q-11 — Comment répartir le prix d'une équipe ?
Confirmer la répartition égale proposée ou désigner un bénéficiaire unique. Définir les conséquences si un membre refuse le versement, n'est pas vérifié ou conteste la répartition.

### Q-12 — Qui supporte les chargebacks après distribution ?
Définir une réserve, un délai de contestation et la responsabilité financière. Ne pas distribuer automatiquement l'intégralité des fonds dès l'annonce du classement.

### Q-13 — Quels pays et quelles devises sont acceptés ?
Proposition V1 : EUR uniquement et zones géographiques explicitement validées par Mollie et par l'analyse juridique. Confirmer les pays de résidence acceptés pour participants et bénéficiaires.

### Q-14 — Quel âge minimum ?
À confirmer selon le modèle juridique, les conditions Mollie et les règles de l'événement. Prévoir un contrôle adapté avant toute opération financière.

### Q-15 — Quelle vérification d'identité pour les gagnants ?
Confirmer les contrôles requis par Mollie et la réglementation applicable. Un gagnant non vérifié ne doit pas être payé par un contournement manuel.

### Q-16 — Comment prouver qu'un événement est officiel ?
Proposition : URL officielle, validation de l'organisateur ou preuve publique. Le statut « non vérifié » reste disponible pour ne pas empêcher une cagnotte communautaire, mais l'absence d'affiliation doit être visible.

### Q-17 — Peut-on modifier une soumission après la deadline ?
Proposition : non, sauf correction technique mineure validée et journalisée, sans changement du fond du projet ou de la vidéo.

### Q-18 — Les participants peuvent-ils changer leur vote ?
Proposition : autoriser la modification jusqu'à la clôture, conserver une trace de la dernière valeur et empêcher toute modification après clôture.

### Q-19 — Les résultats du jury doivent-ils apparaître dans HackaGnotte ?
Proposition : uniquement comme information externe facultative, sans influence sur le calcul communautaire.

### Q-20 — Comment traiter les taxes et obligations déclaratives des récompenses ?
Avis spécialisé requis avant versements réels. Définir les documents, justificatifs et responsabilités de la plateforme et des bénéficiaires.

## 4. Conditions de levée des blocages

| Blocage | Condition de levée |
|---|---|
| Modèle payant et prix | Avis juridique documenté |
| Collecte réelle | Compte Mollie approuvé et modèle autorisé |
| Distribution à plusieurs gagnants | Fonctionnalité Mollie activée et bénéficiaires admissibles |
| Équipes et prix | Règle de répartition acceptée par tous les membres |
| Annulation / moins de 3 projets | Politique de remboursement publiée |
| Chargebacks | Politique de réserve et de responsabilité définie |
| Données personnelles | Politique de confidentialité et durée de conservation validées |

## 5. Règle de mise à jour

Toute décision nouvelle doit :
1. recevoir un identifiant ;
2. préciser si elle est confirmée, proposée ou ouverte ;
3. indiquer les modules affectés ;
4. mettre à jour le cadrage et la roadmap ;
5. conserver l'historique des décisions remplacées.

---
**Fin du rapport R002.**
