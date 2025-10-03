# Проект базы данных для интернет-магазина
## Часть 1: ER-диаграмма
<img width="692" height="372" alt="image" src="https://github.com/user-attachments/assets/1f7d11b2-b9dc-4612-a22f-37706a12933c" />

## Часть 2: Структура базы данных

### Пусть в базе данных есть следующие таблицы

```sql
customers (
    id SERIAL,
    name VARCHAR(50),
    address TEXT
);

categories (
    id SERIAL,
    name VARCHAR(50),
    parent_id INTEGER
);

products (
    id SERIAL,
    name VARCHAR(255),
    quantity INTEGER,
    price DECIMAL(10,2),
    category_id INTEGER
);

orders (
    id SERIAL,
    customer_id INTEGER
);

order_items(
     id SERIAL,
     order_id INTEGER,
     product_id INTEGER,
     quantity INTEGER
);
```
### 2.1. Получение информации о сумме товаров заказанных под каждого клиента (Наименование клиента, сумма)
```sql
SELECT customers.name, SUM(products.price*order_items.quantity) FROM orders
JOIN order_items ON order_items.order_id=orders.id
JOIN products ON order_items.product_id=products.id
JOIN customers ON orders.customer_id=customers.id
GROUP BY customers.id, customers.name;
```
### 2.2. Найти количество дочерних элементов первого уровня вложенности для категорий номенклатуры.
```sql
SELECT p.name, 
(SELECT COUNT(*) FROM categories ch
WHERE ch.parent_id=p.id)
FROM categories p
WHERE p.parent_id IS NULL;
```
