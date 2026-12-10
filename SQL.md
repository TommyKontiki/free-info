# Note SQL
Aller vers le [menu principal](index.md)

## Document
### Condition
Retourner une chaine de caractères selon des conditions sur les valeurs des colonnes.
```sql
SELECT 
    CASE
        WHEN A = 0 OR B = 0 AND A = 0
            THEN 'Not A Triangle'
        WHEN A = B AND B = C
            THEN 'Equilateral'
        WHEN A = B OR B = C OR A = C
            THEN 'Isosceles'
        WHEN A != B AND B != C AND A != C
            THEN 'Scalene'
        ELSE 'Not A Triangle'
    END
FROM triangles
```

### Fonction à connaitre
+ **CONCAT()** : concatenate 2 chaines (Prend 2 chaines en paramètres).
+ **LOWER()** : met une chaine en miniscule.
+ **SUBSTR()** : retourne une portion de chaine.  
  Paramètres:  
  1. chaine(Nom de la colonne)
  2. Position de début(Première élément: 1)
  3. Nombre de caractères à prendre(à partir de la position de début)