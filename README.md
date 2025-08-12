# Домашнее задание к занятию «SQL. Часть 2» Павлов Дмитрий  

## Задание 1  
Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:  
-фамилия и имя сотрудника из этого магазина;  
-город нахождения магазина;  
-количество пользователей, закреплённых в этом магазине.  
## Решение  
```
SELECT
	CONCAT(s.first_name, '', s.last_name) AS staff_name, c.city AS store_city,
	COUNT(cust.customer_id) AS customer_count
FROM store str
INNER JOIN staff s ON str.manager_staff_id = s.staff_id 
INNER JOIN address a ON str.address_id = a.address_id
INNER JOIN city c ON a.city_id = c.city_id
INNER JOIN customer cust ON str.store_id = cust.store_id 
GROUP BY str.store_id
HAVING customer_count > 300;
```
![скриншот к заданию 1](/pic/pic01.png)
## Задание 2  
Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.  
## Решение  
```
SELECT COUNT(*) AS films_count
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```
![скриншот к заданию 2](/pic/pic02.png)
## Задание 3  
Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.  
## Решение  
```
SELECT 
	SUM(p.amount) AS 'total_payment',
	COUNT(rental_id) AS 'rental_count',
	DATE_FORMAT(p.payment_date, '%Y %M' ) AS 'payment_month'
FROM payment p
GROUP BY DATE_FORMAT(p.payment_date, '%Y %M')
ORDER BY SUM(p.amount) DESC LIMIT 1;
```
![скриншот к заданию 3](/pic/pic03.png)
