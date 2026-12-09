# Note SQL
Aller vers le [menu princupal](index.md)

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