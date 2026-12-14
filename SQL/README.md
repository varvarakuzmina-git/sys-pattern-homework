# Домашнее задание к занятию "SQL. Часть 2" - Кузьмина Варвара

## Задание 1: 

### Выполнение
Для получения информации была использована база данных `sakila`. Запрос соединяет таблицы `store`, `staff`, `address`, `city` и `customer`, группирует данные по сотруднику и городу, а затем фильтрует результат с помощью `HAVING`.

**SQL-запрос:**
SELECT 
    CONCAT(s.first_name, ' ', s.last_name) AS employee_name,
    ci.city AS store_city,
    COUNT(c.customer_id) AS customer_count
FROM store st
INNER JOIN staff s ON s.staff_id = st.manager_staff_id
INNER JOIN address a ON a.address_id = st.address_id
INNER JOIN city ci ON ci.city_id = a.city_id
LEFT JOIN customer c ON c.store_id = st.store_id
GROUP BY s.staff_id, ci.city
HAVING COUNT(c.customer_id) > 300;

**Результат:**
| employee_name | store_city | customer_count |
| :--- | :--- | :--- |
| Mike Hillyer | Lethbridge | 326 |

![Результат Задания 1](sql_task1.png)

**Вывод:**
Запрос успешно выявил магазин в городе Lethbridge, которым управляет сотрудник Mike Hillyer. За этим магазином закреплено 326 покупателей, что удовлетворяет условию задачи (>300).


## Задание 2:


### Выполнение
Для решения задачи использовался подзапрос для вычисления средней продолжительности (`AVG(length)`) и основная агрегатная функция `COUNT(*)` с условием `WHERE`.

**SQL-запрос:**
SELECT COUNT(*) AS films_above_average
FROM film
WHERE length > (SELECT AVG(length) FROM film);

**Результат:**
| films_above_average |
| :--- |
| 489 |

![Результат Задания 2](sql_task2.png)

**Вывод:**
В базе данных `sakila` насчитывается 489 фильмов, длительность которых превышает среднее значение по всем фильмам.

## Задание 3: 


### Выполнение
Для решения задачи использовался подзапрос, который сначала вычисляет сумму платежей по каждому месяцу, а затем находит максимальное значение среди них. Основной запрос группирует данные по месяцу и выводит сумму и количество аренд для найденного месяца.

**SQL-запрос:**
SELECT 
    DATE_FORMAT(p.payment_date, '%Y-%m') AS payment_month,
    SUM(p.amount) AS total_amount,
    COUNT(r.rental_id) AS rental_count
FROM payment p
LEFT JOIN rental r ON r.rental_id = p.rental_id
GROUP BY DATE_FORMAT(p.payment_date, '%Y-%m')
HAVING SUM(p.amount) = (
    SELECT MAX(monthly_sum)
    FROM (
        SELECT SUM(amount) AS monthly_sum
        FROM payment
        GROUP BY DATE_FORMAT(payment_date, '%Y-%m')
    ) AS sub
);

**Результат:**
| payment_month | total_amount | rental_count |
| :--- | :--- | :--- |
| 2005-07 | 28368.91 | 6709 |

![Результат Задания 3](sql_task3.png)

**Вывод:**
Наибольшая сумма платежей была получена в июле 2005 года (2005-07). Она составила 28368.91, а количество аренд за этот месяц — 6709.
