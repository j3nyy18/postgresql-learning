Retrieve all columns from the film table.
```sql
SELECT * FROM FILM;
```

Retrieve only the title and rental_rate from the film table.
```sql
SELECT TITLE, RENTAL_RATE FROM FILM;
```

Retrieve first_name, last_name, and email from the customer table.
```sql
SELECT FIRST_NAME, LAST_NAME, EMAIL FROM CUSTOMER;
```

Display customer first_name as fname and last_name as lname.
```sql
SELECT FIRST_NAME AS FNAME, LAST_NAME AS LNAME FROM CUSTOMER;
```

Create a column called full_name by combining first_name and last_name from the customer table.
```sql
SELECT FIRST_NAME || ' ' || LAST_NAME AS FULL_NAME FROM CUSTOMER;
```

Display film title and length, but rename length as duration_minutes.
```sql
SELECT TITLE, LENGTH AS DURATION_MINUTES FROM FILM;
```

List all customers sorted by last_name in ascending order.
```sql
SELECT * FROM CUSTOMER ORDER BY LAST_NAME;
SELECT * FROM CUSTOMER ORDER BY LAST_NAME ASC;
```

List all films sorted by rental_rate in descending order.
```sql
SELECT * FROM FILM ORDER BY RENTAL_RATE DESC;
```

Sort customers by first_name ascending and last_name descending.
```sql
SELECT * FROM CUSTOMER ORDER BY FIRST_NAME ASC, LAST_NAME DESC;
```

Display film titles sorted by the length of the title (longest first).
```sql
SELECT TITLE , LENGTH(TITLE) AS TITLE_LENGTH 
FROM FILM
ORDER BY TITLE_LENGTH DESC;
```

Find all distinct film ratings.
```sql
SELECT DISTINCT RATING FROM FILM;
```

Find all distinct customer last names.
```sql
SELECT DISTINCT LAST_NAME FROM CUSTOMER;
```

Count how many distinct cities exist in the city table.
```sql
SELECT DISTINCT CITY FROM CITY;
```

Find customers whose first_name = ‘Mary’.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME = 'MARY';
```

Find films with rental_rate > 4.99.
```sql
SELECT * FROM FILM WHERE RENTAL_RATE > 4.99;
```

Find films with length <= 60 minutes.
```sql
SELECT * FROM FILM WHERE LENGTH <= 60;
```

Find customers whose active status is NOT active.
```sql
SELECT * FROM CUSTOMER WHERE ACTIVE <> 1;
```

Find customers with first_name = ‘Jamie’ AND last_name = ‘Rice’.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME = 'JAMIE' AND LAST_NAME = 'RICE';
```

Find films with rating = ‘PG’ OR rating = ‘PG-13’.
```sql
SELECT * FROM FILM WHERE RATING = 'PG' OR RATING = 'PG-13';
```

Find films that are longer than 120 minutes AND rental_rate > 2.99.
```sql
SELECT * FROM FILM WHERE LENGTH > 120 AND RENTAL_RATE > 2.99;
```

Find customers whose first_name is NOT ‘John’.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME <> 'JOHN';
```

Find films with rating ‘G’, ‘PG’, or ‘PG-13’ using IN.
```sql
SELECT * FROM FILM WHERE RATING IN ('G','PG','PG-13');
```

Find customers whose first_name is NOT IN (‘Ann’, ‘Anne’, ‘Annie’).
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME NOT IN ('ANN','ANNE','ANNIE');
```
	
Find films with rental_duration IN (3, 5, 7).
```sql
SELECT * FROM FILM WHERE RENTAL_DURATION IN (3,5,7);
```

Find customers whose first_name starts with ‘A’.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME LIKE 'A%';
```

Find customers whose last_name ends with ‘son’.
```sql
SELECT * FROM CUSTOMER WHERE LAST_NAME LIKE '%son';
```

Find customers whose first_name contains ‘nn’.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME LIKE '%nn%';
```

Find customers whose first_name matches ‘A____’ (exactly 5 letters).
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME LIKE 'A____';
```

Find customers whose first_name starts with ‘ann’, case-insensitive.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME ILIKE 'ann%';
```

Find films with rental_rate between 2.99 and 4.99.
```sql
SELECT * FROM FILM WHERE RENTAL_RATE BETWEEN 2.99 AND 4.99;
```

Find films with length between 90 and 120 minutes.
```sql
SELECT * FROM FILM WHERE LENGTH BETWEEN 90 AND 120;
```

Find films with replacement_cost NOT between 10 and 20.
```sql
SELECT * FROM FILM WHERE REPLACEMENT_COST NOT BETWEEN 10 AND 20;
```

Display the first 5 customers from the customer table.
```sql
SELECT * FROM CUSTOMER LIMIT 5;
```

Display the top 10 longest films.
```sql
SELECT * FROM FILM ORDER BY LENGTH DESC LIMIT 10;
```

Skip the first 5 films and display the next 5 films.
```sql
SELECT * FROM FILM LIMIT 5 OFFSET 5;
```

Display the top 3 most expensive films by replacement cost.
```sql
SELECT * FROM FILM ORDER BY REPLACEMENT_COST DESC LIMIT 5;
```

Retrieve the first 5 films ordered by title using FETCH.
```sql
SELECT * FROM FILM ORDER BY TITLE FETCH FIRST 5 ROW ONLY;
```
Skip the first 10 customers and fetch the next 5 customers ordered by customer_id.
```sql
SELECT * FROM CUSTOMER ORDER BY CUSTOMER_ID OFFSET 10 ROWS FETCH FIRST 5 ROWS ONLY;
```

Display film title and length in hours (length / 60).
```sql

```

Display film titles and title length using LENGTH().
```sql
SELECT TITLE, LENGTH(TITLE) FROM FILM;
```

Show customer full name in uppercase.
```sql
SELECT UPPER(FIRST_NAME || ' ' || LAST_NAME) AS FULL_NAME FROM CUSTOMER;
```

Count the total number of films in the database.
```sql
SELECT COUNT(*) FROM FILM;
```

Find the top 5 longest PG-13 films.
```sql
SELECT * FROM FILM WHERE RATING = 'PG-13' ORDER BY LENGTH DESC LIMIT 5;
```

Find customers whose first name starts with ‘J’ and last name contains ‘son’.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME LIKE 'J%' AND LAST_NAME ILIKE '%SON';
```

Find the 10 cheapest films (lowest rental_rate).
```sql
SELECT * FROM FILM ORDER BY RENTAL_RATE LIMIT 10;
```

Find distinct ratings for films longer than 100 minutes.
```sql
SELECT DISTINCT RATING FROM FILM WHERE LENGTH > 100;
```

Find the first 5 customers whose email contains ‘gmail’.
```sql
SELECT * FROM CUSTOMER WHERE EMAIL ILIKE '%GMAIL%';
```

Find films with rating IN (‘PG’, ‘PG-13’), length > 100, sorted by rental_rate DESC, limit 5.
```sql
SELECT * FROM FILM WHERE RATING IN ('PG','PG-13') AND LENGTH > 100 ORDER BY RENTAL_RATE DESC LIMIT 5;
```

Find customers whose first_name starts with ‘A’, sorted by last_name, fetch 10 rows.
```sql
SELECT * FROM CUSTOMER WHERE FIRST_NAME ILIKE 'A%' ORDER BY LAST_NAME FETCH FIRST 10 ROWS ONLY;
```

Find films where title length is greater than 12 characters, sorted longest first.
```sql
SELECT TITLE, LENGTH(TITLE) FROM FILM WHERE LENGTH(TITLE)  > 12 ORDER BY LENGTH(TITLE) DESC;
```

Retrieve all customers along with the city name they live in.
```sql
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, CT.CITY FROM CUSTOMER C INNER JOIN ADDRESS A USING(ADDRESS_ID) INNER JOIN CITY CT USING (CITY_ID);
```

List each film title and its language name.
```sql
SELECT F.TITLE, L.NAME FROM FILM F INNER JOIN LANGUAGE L ON F.LANGUAGE_ID = L.LANGUAGE_ID;
```

Show all payments along with the customer’s first and last name.
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, P.AMOUNT FROM CUSTOMER C INNER JOIN PAYMENT P ON C.CUSTOMER_ID= P.CUSTOMER_ID;
```

Get all rentals with the film title that was rented.
```sql
SELECT R.RENTAL_ID, F.TITLE FROM RENTAL R INNER JOIN INVENTORY I USING (INVENTORY_ID) INNER JOIN FILM F USING (FILM_ID);
```

Find all customers who made a payment greater than 5.99. Display customer name and amount.
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, P.AMOUNT FROM CUSTOMER C INNER JOIN PAYMENT P USING(CUSTOMER_ID) WHERE P.AMOUNT > 5.99;
```

List films that belong to the “Comedy” category.
```sql
SELECT F.TITLE FROM FILM F INNER JOIN FILM_CATEGORY FC USING(FILM_ID) INNER JOIN CATEGORY C USING(CATEGORY_ID) WHERE C.NAME = 'COMEDY';
```

Show all rentals made by customers from the city ‘London’.
```sql
SELECT R.RENTAL_ID, R.RENTAL_DATE FROM RENTAL R INNER JOIN CUSTOMER C USING(CUSTOMER_ID) INNER JOIN ADDRESS A USING(ADDRESS_ID) INNER JOIN CITY CI USING(CITY_ID) WHERE CI.CITY = 'LONDON';
```

Display payment_id, amount, and staff name for payments processed by staff members with staff_id = 1.
```sql
SELECT P.PAYMENT_ID, P.AMOUNT, S.FIRST_NAME, S.LAST_NAME FROM PAYMENT P INNER JOIN STAFF S USING(STAFF_ID) WHERE S.STAFF_ID = 1;
```

Retrieve film titles rented in the year 2006.
```sql
SELECT DISTINCT F.TITLE FROM RENTAL R INNER JOIN INVENTORY I USING(INVENTORY_ID) INNER JOIN FILM F USING(FILM_ID) WHERE EXTRACT(YEAR FROM R.RENTAL_DATE) = 2006;
```

Show customer name, film title, and rental date.
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, F.TITLE, R.RENTAL_DATE FROM RENTAL R INNER JOIN CUSTOMER C USING(CUSTOMER_ID) INNER JOIN INVENTORY I USING(INVENTORY_ID) INNER JOIN FILM F USING(FILM_ID);
```

Display film title, category name, and language name.
```sql
SELECT F.TITLE, C.NAME AS CATEGORY, L.NAME AS LANGUAGE FROM FILM F INNER JOIN FILM_CATEGORY FC USING(FILM_ID) INNER JOIN CATEGORY C USING(CATEGORY_ID) INNER JOIN LANGUAGE L USING(LANGUAGE_ID);
```

List customer name, store_id, and total payment amount
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, C.STORE_ID, P.AMOUNT FROM CUSTOMER C INNER JOIN PAYMENT P USING(CUSTOMER_ID);
```

Retrieve staff name, customer name, and payment amount.
```sql
SELECT S.FIRST_NAME AS STAFF_FN, S.LAST_NAME AS STAFF_LN, C.FIRST_NAME AS CUST_FN, C.LAST_NAME AS CUST_LN, P.AMOUNT FROM PAYMENT P INNER JOIN STAFF S USING(STAFF_ID) INNER JOIN CUSTOMER C USING(CUSTOMER_ID);
```

Show actor first name, last name, and the films they acted in.
```sql
SELECT A.FIRST_NAME, A.LAST_NAME, F.TITLE FROM ACTOR A INNER JOIN FILM_ACTOR FA USING(ACTOR_ID) INNER JOIN FILM F USING(FILM_ID);
```

Show customer first name, last name, and country name.
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, COU.COUNTRY FROM CUSTOMER C INNER JOIN ADDRESS A USING (ADDRESS_ID) INNER JOIN CITY CIT USING (CITY_ID) INNER JOIN COUNTRY COU USING (COUNTRY_ID);
```

List customer email along with their postal code.
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, C.EMAIL, A.POSTAL_CODE FROM CUSTOMER C INNER JOIN ADDRESS A USING (ADDRESS_ID);
```

Display customer name and the city ID they belong to.
```sql
SELECT C.FIRST_NAME, C.LAST_NAME , A.CITY_ID FROM CUSTOMER C INNER JOIN ADDRESS A ON C.ADDRESS_ID=A.ADDRESS_ID;
```

Show film title and its category name.
```sql
SELECT F.TITLE , C.NAME AS CATEGORY_NAME FROM FILM F INNER JOIN FILM_CATEGORY FC USING (FILM_ID) INNER JOIN CATEGORY  C USING (CATEGORY_ID);
```

Display film title, rating, and category name.
```sql
SELECT F.TITLE , F.RATING ,  C.NAME AS CATEGORY_NAME FROM FILM F INNER JOIN FILM_CATEGORY FC USING (FILM_ID) INNER JOIN CATEGORY  C USING (CATEGORY_ID);
```

List film title and rental duration along with language name.
```sql
SELECT F.TITLE , F.RENTAL_DURATION , L.NAME FROM FILM F INNER JOIN LANGUAGE L USING (LANGUAGE_ID);
```

Show rental date and the film title.
```sql
SELECT F.TITLE, R.RENTAL_DATE FROM FILM F INNER JOIN INVENTORY USING (FILM_ID) INNER JOIN RENTAL R USING(INVENTORY_ID);
```

Display rental ID and the store ID from which the film was rented.
```sql
SELECT R.RENTAL_ID, I.STORE_ID FROM RENTAL R INNER JOIN INVENTORY I USING (INVENTORY_ID);
```

Count the number of films for each rental duration.
```sql
SELECT COUNT(*) , RENTAL_DURATION FROM FILM GROUP BY RENTAL_DURATION;
```

Show total number of customers per store.
```sql
SELECT STORE_ID, COUNT(*) FROM CUSTOMER GROUP BY STORE_ID;
```

Find the maximum replacement cost per rating.
```sql
SELECT RATING, MAX(REPLACEMENT_COST) FROM FILM GROUP BY RATING;
```

Display average rental rate for each film rating.
```sql
SELECT RATING, AVG(RENTAL_RATE) FROM FILM GROUP BY RATING;
```

Count how many payments were made for each payment amount.
```sql
SELECT AMOUNT, COUNT(*) FROM PAYMENT GROUP BY AMOUNT ORDER BY AMOUNT;
```

For each customer, display:
	•	total payments
	•	number of payments
	•	maximum payment made
```sql
SELECT CUSTOMER_ID, SUM(AMOUNT) AS TOTAL_PAYMENT, COUNT(*) AS NUMBER_OF_PAYMENTS, MAX(AMOUNT) AS MAXIMUM_PAYMENT FROM PAYMENT GROUP BY CUSTOMER_ID;
```

For each film rating, show:
	•	number of films
	•	average film length
	•	minimum rental rate
```sql
SELECT RATING, COUNT(*) AS NUMBER_OF_FILMS, AVG(LENGTH) AS AVERAGE_FILM_LENGTH, MIN(RENTAL_RATE) AS MINIMUM_RENTAL_RATE FROM FILM GROUP BY RATING;
```

For each staff member, calculate:
	•	total revenue collected
	•	number of payments processed
```sql
SELECT STAFF_ID, SUM(AMOUNT) AS TOTAL_REVENUE_COLLECTED, COUNT(*) AS NUMBER_OF_PAYMENTS FROM PAYMENT GROUP BY STAFF_ID;
```

Show category name and total number of films in each category.
```sql
SELECT C.NAME AS CATEGORY, COUNT(FC.FILM_ID) AS FILM_COUNT FROM CATEGORY C JOIN FILM_CATEGORY FC ON C.CATEGORY_ID = FC.CATEGORY_ID GROUP BY C.NAME;
```

Display language name with total films available.
```sql
SELECT L.NAME AS LANGUAGE, COUNT(F.FILM_ID) AS FILM_COUNT FROM LANGUAGE L JOIN FILM F ON L.LANGUAGE_ID = F.LANGUAGE_ID GROUP BY L.NAME;
```

Show store ID and total number of rentals.	
```sql
SELECT I.STORE_ID, COUNT(R.RENTAL_ID) AS RENTAL_COUNT FROM INVENTORY I JOIN RENTAL R ON I.INVENTORY_ID = R.INVENTORY_ID GROUP BY I.STORE_ID;
```

List customer full name and total amount paid.
```sql
SELECT C.FIRST_NAME || ' ' || C.LAST_NAME AS FULL_NAME, SUM(P.AMOUNT) AS TOTAL_PAID FROM CUSTOMER C JOIN PAYMENT P ON C.CUSTOMER_ID = CUSTOMER_ID GROUP BY FULL_NAME ORDER BY TOTAL_PAID DESC;
```

Display film title and total number of times it was rented.
```sql
SELECT F.TITLE, COUNT(R.RENTAL_ID) AS RENTAL_COUNT FROM FILM F JOIN INVENTORY I ON F.FILM_ID = I.FILM_ID JOIN RENTAL R ON I.INVENTORY_ID = R.INVENTORY_ID GROUP BY F.TITLE ORDER BY RENTAL_COUNT DESC;
```

Show customer_id and store_id with total amount paid.
```sql
SELECT C.CUSTOMER_ID, C.STORE_ID , SUM(P.AMOUNT) AS TOTAL_AMOUNT FROM CUSTOMER C JOIN PAYMENT P ON C.CUSTOMER_ID = P.CUSTOMER_ID GROUP BY C.CUSTOMER_ID, C.STORE_ID;
```

Count rentals per customer per month.
```sql
SELECT CUSTOMER_ID, DATE_TRUNC('MONTH', RENTAL_DATE) AS RENTAL_MONTH, COUNT(*) AS RENTAL_COUNT FROM RENTAL GROUP BY CUSTOMER_ID, RENTAL_MONTH ORDER BY CUSTOMER_ID, RENTAL_MONTH;
```

Display number of films per rating per language.
```sql
SELECT RATING, LANGUAGE_ID, COUNT(*) AS FILM_COUNT FROM FILM GROUP BY RATING, LANGUAGE_ID;
```

Show staff_id and store_id with total revenue collected.
```sql
SELECT STAFF_ID, STORE_ID, SUM(AMOUNT) AS TOTAL_REVENUE FROM PAYMENT GROUP BY STAFF_ID, STORE_ID;
```

Find film ratings that have more than 50 films.
```sql
SELECT RATING, COUNT(*) AS FILM_COUNT FROM FILM GROUP BY RATING HAVING COUNT(*) > 50;
```

Find customers who have made more than 15 payments.
```sql
SELECT CUSTOMER_ID, COUNT(*) AS PAYMENT_COUNT FROM PAYMENT GROUP BY CUSTOMER_ID HAVING COUNT(*) > 15;
```

Find categories with average film length greater than 110 minutes.
```sql
SELECT C.NAME, AVG(F.LENGTH) AS AVG_LENGTH FROM CATEGORY C JOIN FILM_CATEGORY FC ON C.CATEGORY_ID = FC.CATEGORY_ID JOIN FILM F ON FC.FILM_ID = F.FILM_ID GROUP BY C.NAME HAVING AVG(F.LENGTH) > 110;
```

Find staff members who collected more than $5,000 in total payments.
```sql
SELECT STAFF_ID, SUM(AMOUNT) AS TOTAL_REVENUE FROM PAYMENT GROUP BY STAFF_ID HAVING SUM(AMOUNT) > 5000;
```

Show customers who rented more than 20 films.
```sql
SELECT CUSTOMER_ID, COUNT(*) AS RENTAL_COUNT FROM RENTAL GROUP BY CUSTOMER_ID HAVING COUNT(*) > 20;
```

Show customers whose payments above $3.00 sum to more than $100.
```sql
SELECT CUSTOMER_ID, SUM(AMOUNT) AS TOTAL_PAID FROM PAYMENT WHERE AMOUNT > 3 GROUP BY CUSTOMER_ID HAVING SUM(AMOUNT) > 100;
```

Find films rented only after 2006-01-01 with total rentals greater than 30.
```sql
SELECT F.TITLE, COUNT(R.RENTAL_ID) AS RENTAL_COUNT FROM FILM F JOIN INVENTORY I ON F.FILM_ID = I.FILM_ID JOIN RENTAL R ON I.INVENTORY_ID = R.INVENTORY_ID WHERE R.RENTAL_DATE > '2006-01-01' GROUP BY F.TITLE HAVING COUNT(R.RENTAL_ID) > 30;
```

Show staff members who processed more than 100 payments in 2007.
```sql
SELECT STAFF_ID, COUNT(*) AS PAYMENT_COUNT FROM PAYMENT WHERE PAYMENT_DATE >= '2007-01-01' GROUP BY STAFF_ID HAVING COUNT(*) > 100;
```

Find customers who rented PG-13 rated films more than 10 times.
```sql
SELECT R.CUSTOMER_ID, COUNT(*) AS RENTAL_COUNT FROM RENTAL R JOIN INVENTORY I ON R.INVENTORY_ID = I.INVENTORY_ID JOIN FILM F ON I.FILM_ID = F.FILM_ID WHERE F.RATING = 'PG-13' GROUP BY R.CUSTOMER_ID HAVING COUNT(*) > 10;
```

Find top 5 customers by total payment amount.
```sql
SELECT CUSTOMER_ID, SUM(AMOUNT) AS TOTAL_PAID FROM PAYMENT GROUP BY CUSTOMER_ID ORDER BY TOTAL_PAID DESC LIMIT 5;
```

Show monthly total revenue (group by year & month).
```sql
SELECT DATE_TRUNC('MONTH', PAYMENT_DATE) AS MONTH, SUM(AMOUNT) AS TOTAL_REVENUE FROM PAYMENT GROUP BY MONTH ORDER BY MONTH;
```

Find categories whose total rentals exceed the average rentals per category.
```sql

```

Show films that have been rented more times than the average film rental count.
```sql

```

Write a query that fails because of incorrect GROUP BY usage, then fix it.
```sql

```

Identify whether each condition belongs in WHERE or HAVING:
	•	payment amount > 4
	•	total payment > 200
	•	rental count > 15
	•	rental_date >= ‘2007-01-01’
```sql

```


Rewrite a GROUP BY query using table aliases for readability.
```sql

```

Retrieve all unique email domains from customer and staff tables using set operations.
```sql
SELECT SPLIT_PART(EMAIL, '@', 2) FROM CUSTOMER UNION SELECT SPLIT_PART(EMAIL, '@', 2) FROM STAFF;
```

List all customer first names twice if they also exist in actor, otherwise once.
```sql
SELECT FIRST_NAME FROM CUSTOMER UNION ALL SELECT FIRST_NAME FROM CUSTOMER INTERSECT SELECT FIRST_NAME FROM ACTOR;
```

Find first names that appear in staff OR actor but NOT in customer.
```sql
(SELECT FIRST_NAME FROM STAFF UNION SELECT FIRST_NAME FROM ACTOR)
EXCEPT
SELECT FIRST_NAME FROM CUSTOMER;
```

Get all distinct last names that appear in exactly one of the following tables:
	•	customer
	•	staff
```sql
(SELECT LAST_NAME FROM CUSTOMER
 EXCEPT
 SELECT LAST_NAME FROM STAFF)
UNION
(SELECT LAST_NAME FROM STAFF
 EXCEPT
 SELECT LAST_NAME FROM CUSTOMER);
```

Combine customer and staff first names but exclude duplicates manually (hint: avoid UNION).
```sql

```

Find actor first names that appear in customer, but whose last names do NOT appear in customer.
```sql

```

Retrieve full names that appear in customer and actor, but not in staff, using only set operations.
```sql

```

Show all first names from customer, staff, and actor, but remove names that appear in all three tables.
```sql

```

Find customer first names that appear multiple times across customer + actor.
```sql

```

Get unique first names from customer and actor where:
	•	customer names come first
	•	actor names come second
```sql

```

Find customers whose full name matches an actor, but does not match any staff member.
```sql

```

Create a combined audit list of people from customer and staff, excluding any person whose email exists in both tables.
```sql

```

Find all unique last names from customer and actor, excluding last names that appear more than once across both tables.
```sql

```

Identify first names that appear in:
	•	customer OR actor
	•	but NOT staff
	•	and appear at least twice overall
```sql

```

Insert a new category named “Biography” into the category table.
```sql

```

Insert two new categories in a single query.
```sql

```

Update the language_id of a specific film using its film_id.
```sql

```

Delete a category whose name is “Temporary”.
```sql

```

Increase the rental_rate of one specific film by 1.00.
```sql

```

Update all films with rating = 'R' to have rental_duration = 6.
```sql

```

Delete all customers who are inactive.
```sql

```

Update last_update to the current timestamp for all films with length > 180.
```sql

```

Delete all films with a replacement_cost greater than 30.
```sql

```

Insert a new customer with mandatory fields only (minimal valid insert).
```sql

```

Insert all distinct customer IDs from rental into a new table called active_customers.
```sql

```

Create a backup table of PG-13 films, then insert those films into it.
```sql

```

Insert into a log table the film_id and current timestamp for all films updated today.
```sql

```

Insert all customers from store 1 into a new table called store1_customers.
```sql

```

Update all payments to add a 10% surcharge for customers who live in a specific city.
```sql

```

Set active = false for customers who have never rented a film.
```sql

```

Update inventory records to mark items as unavailable if they are currently rented.
```sql

```

Update film rental rates based on their category name.
```sql

```

Update staff email addresses by appending @company.com if missing.
```sql

```

Delete all payments made by customers who are inactive.
```sql

```

Delete rental records older than 5 years.
```sql

```

Delete films that have never appeared in inventory.
```sql

```

Delete customers who have no payments and no rentals.
```sql

```

Delete categories that are not associated with any film.
```sql

```

Create a product_inventory table with a unique product_code, then:
	•	Insert a product if it doesn’t exist
	•	Update price and quantity if it already exists
```sql

```

Insert staff data, but skip insert if staff ID already exists.
```sql

```

UPSERT customer email details using customer ID as conflict target.
```sql

```

Use UPSERT to maintain a daily film_stats table (film_id, rental_count).
```sql

```

Insert category data but update last_update if the category already exists.
```sql

```
