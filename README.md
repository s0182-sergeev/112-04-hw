# Домашнее задание к занятию "SQL. Часть 2" - Сергеев Александр


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

Одним запросом получил информацию о магазине, в котором обслуживается более 300 покупателей, и вывел в результат
следующую информацию:
- фамилия и имя сотрудника из этого магазина; 
- город нахождения магазина; 
- количество пользователей, закреплённых в этом магазине.

```
SELECT
	CONCAT(t.first_name, ' ', t.last_name) as 'Фамилия и имя сотрудника магазина',
	i.city as 'Город нахождения магазина',
	s1.coun as 'Количество пользователей, закреплённых за магазином'
FROM sakila.store s
	LEFT JOIN sakila.staff t on s.manager_staff_id = t.staff_id
	LEFT JOIN sakila.address a on s.address_id = a.address_id
	LEFT JOIN sakila.city i on a.city_id = i.city_id
	LEFT JOIN (
		SELECT s.store_id as store_id, COUNT(*) as coun
		FROM sakila.store s
			INNER JOIN sakila.customer c on s.store_id = c.store_id
		GROUP BY s.store_id
			) s1 on s.store_id = s1.store_id
WHERE s1.coun > 300
```

![Cкриншот 1](screenshot/screen1.png)

---

### Задание 2

Получил количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

```
SELECT COUNT(*) as 'Количество фильмов, продолжительность которых больше средней продолжительности всех фильмов'
FROM sakila.film f
WHERE f.length > (SELECT AVG(length) FROM sakila.film)
```

![Cкриншот 2](screenshot/screen2.png)

---

### Задание 3

Получил информацию, за какой месяц была получена наибольшая сумма платежей, и добавил информацию по количеству
аренд за этот месяц.

```
SELECT p.`year` as 'Год',
	p.`month` as 'Месяц',
	p.sum_amount as 'Сумма платежей',
	COUNT(*) as 'Количество аренд за месяц'
FROM sakila.rental r
	INNER JOIN (
		SELECT YEAR(payment_date) AS year, MONTH(payment_date) as month, SUM(amount) as 'sum_amount'
		FROM sakila.payment
		GROUP BY 1,2
		ORDER BY 3 DESC
		LIMIT 1
				) p ON YEAR(r.rental_date) = p.`year` AND MONTH(r.rental_date) = p.`month` 
GROUP BY p.`month`, p.`year`
```

![Cкриншот 3](screenshot/screen3.png)

### Задание 4*

Посчитал количество продаж, выполненных каждым продавцом. Добавил вычисляемую колонку «Премия».
Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе будет «Нет».

```
SELECT CONCAT(s.first_name, ' ', s.last_name ) as 'Продавец',
	COUNT(*) as 'Количество продаж',
	CASE WHEN COUNT(*) > 8000 THEN 'Да' ELSE 'Нет' END as 'Премия'
FROM sakila.payment p
	LEFT JOIN sakila.staff s ON p.staff_id = s.staff_id
GROUP BY p.staff_id 
```

![Cкриншот 4](screenshot/screen4.png)

### Задание 5*

Нашел фильмы, которые ни разу не брали в аренду.

```
SELECT f.title as 'Название фильмов, которые ни разу не брали в аренду'
FROM sakila.film f
	LEFT JOIN sakila.inventory i ON f.film_id = i.film_id 
	LEFT JOIN sakila.rental r ON i.inventory_id = r.inventory_id
WHERE r.rental_id  IS NULL
```

![Cкриншот 5](screenshot/screen5.png)
