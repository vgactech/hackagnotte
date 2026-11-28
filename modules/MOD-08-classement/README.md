# MOD-08 — Classement et résultats

**Priorité :** P0  
**État :** spécifié, non implémenté

## Objectif
Produire le classement communautaire complet à partir des votes valides.

## Responsabilités
- calcul de moyenne ;
- nombre de votes ;
- seuil de classement ;
- départage ;
- classement complet ;
- publication des résultats ;
- export vérifiable.

## Règles
- moyenne des notes, pas somme brute ;
- règles d'égalité publiées à l'avance ;
- proposition : additionner les parts des rangs ex æquo puis partager ;
- les projets sous le seuil sont identifiés ;
- aucun résultat définitif avant clôture et contrôles.

## Critères d'acceptation
Les calculs doivent être reproductibles, testés sur les égalités, les faibles nombres de votes, les projets disqualifiés et les classements complets.

## Dépendances
MOD-06, MOD-07 et MOD-12.
