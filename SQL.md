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

### Pivot
Pivoter selon la table **occupation** et trier les **noms** par **ordre alphabétique**
```sql
WITH job AS (
    SELECT 
        name,
        occupation,
        ROW_NUMBER() OVER (PARTITION BY occupation ORDER BY name) AS rn
    FROM occupations
)
SELECT 
    MAX(CASE WHEN occupation = 'Doctor' THEN name END) AS 'Doctor',
    MAX(CASE WHEN occupation = 'Professor' THEN name END) AS 'Professor',
    MAX(CASE WHEN occupation = 'Singer' THEN name END) AS 'Singer',
    MAX(CASE WHEN occupation = 'Actor' THEN name END) AS 'Actor'
FROM job
GROUP BY rn
ORDER BY rn
```
##### __explications__: 
- _PARTITION BY profession_ recommence la numérotation à 1 pour chaque profession.
- _ORDER BY nom_ attribue les numéros par ordre alphabétique.
- _GROUP BY rn_ met sur la même ligne tous les noms de même rang.
- _CASE_ place chaque nom dans sa colonne.
- _MAX_ ignore les NULL pour ne garder que ce nom.\
**NB**: Sans le rn, MAX(CASE ...) ne renverrait qu'une seule ligne, avec le dernier nom alphabétique de chaque profession.

#### Equivantent de DESCRIBE:
```sql
-- Équivalent à DESCRIBE mais en SELECT
SELECT COLUMN_NAME, COLUMN_TYPE, IS_NULLABLE, COLUMN_KEY, EXTRA
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() -- ta base actuelle
  AND TABLE_NAME = 'utilisateurs';
```