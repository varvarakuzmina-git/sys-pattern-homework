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
