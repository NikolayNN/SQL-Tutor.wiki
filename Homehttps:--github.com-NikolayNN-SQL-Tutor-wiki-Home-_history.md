# SQL BASIC

## BETWEEN
* this query the same
```
SELECT * FROM user
WHERE age <= 70 AND age >= 13;
```
AND
```
SELECT * FROM user
WHERE age BETWEEN 13 AND 70;
```

***

* NOT BETWEEN

```
SELECT * FROM user
WHERE age NOT BETWEEN 20 AND 30;
```

***

## LIKE 
* if we don't know precisely what letters we're looking for? With text values, you can always use the **LIKE** operator instead of the equality sign.

```
SELECT * FROM user
 WHERE name LIKE 'A%';
```
**LIKE** allows for the use of the percentage sign **(%)**. The percentage sign applied in the example matches any number (zero or more) of unknown characters.

```
SELECT * FROM user
WHERE name LIKE '%A%';
```
the example above will select any user whose name contains at least one 'A'.

```
SELECT *
FROM user
WHERE name LIKE '_atherine';
```
The underscore sign (_) matches exactly one character. Whether it's Catherine or Katherine – the expression will return a row.

***
## IS NOT NULL
```
select * from car where price IS not null 
```
***
## IS NULL
```
SELECT id FROM user WHERE middle_name IS NULL;
```
***

## AS
rename result column
```
SELECT
  person.id AS person_id,
  car.id AS car_id
FROM person
JOIN car
  ON person.id = car.owner_id;

```

***
