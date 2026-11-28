# MOD-10 — Notifications

**Priorité :** P1  
**État :** spécifié, non implémenté

## Objectif
Informer les participants des événements importants sans devenir propriétaire des règles métier.

## Responsabilités
- centre de notifications ;
- e-mails transactionnels ;
- invitations d'équipe ;
- rappels de deadline ;
- ouverture et fermeture du vote ;
- résultats ;
- suivi des paiements et versements ;
- préférences de notification.

## Règles
- chaque notification est liée à un événement identifiable ;
- pas de doublon lors de la répétition d'un événement ;
- ne jamais envoyer de secret ou de donnée financière sensible ;
- les messages indiquent clairement les échéances et fuseaux horaires.

## Critères d'acceptation
Tester délivrance, échec, répétition, préférences et liens vers l'action attendue.

## Dépendances
MOD-01 et événements émis par MOD-02 à MOD-09.
