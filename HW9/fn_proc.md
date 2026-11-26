# HW9. Хранимые процедуры и функции

## 1. Процедуры

**Запрос 1.** Изменить цену блюда. Установить для чизбургера цену 389 рублей и проверить результат.

```sql
CREATE OR REPLACE PROCEDURE set_dish_price(p_dish_id integer, p_price numeric)
LANGUAGE sql AS $$
    UPDATE dishes SET price = p_price WHERE id = p_dish_id;
$$;

BEGIN;
CALL set_dish_price(1, 389.00);
SELECT name, price FROM dishes WHERE id = 1;
ROLLBACK;
```

![Результат запроса 1](screenshots/01.png)

**Запрос 2.** Обновить номер телефона курьера № 1.

```sql
CREATE OR REPLACE PROCEDURE set_courier_phone(p_courier_id integer, p_phone text)
LANGUAGE sql AS $$
    UPDATE couriers SET phone = p_phone WHERE id = p_courier_id;
$$;

BEGIN;
CALL set_courier_phone(1, '+79991112233');
SELECT name, phone FROM couriers WHERE id = 1;
ROLLBACK;
```

![Результат запроса 2](screenshots/02.png)

**Запрос 3.** Изменить адрес доставки заказа № 4, пока заказ находится в статусе «создан».

```sql
CREATE OR REPLACE PROCEDURE change_delivery_address(p_order_id integer, p_address text)
LANGUAGE sql AS $$
    UPDATE orders
    SET delivery_address = p_address
    WHERE id = p_order_id AND status = 'создан';
$$;

BEGIN;
CALL change_delivery_address(4, 'Казань, ул. Гоголя, 12');
SELECT status, delivery_address FROM orders WHERE id = 4;
ROLLBACK;
```

![Результат запроса 3](screenshots/03.png)

**Запрос 4.** Посмотреть все процедуры текущей схемы и их параметры.

```sql
SELECT p.proname AS procedure_name,
       pg_get_function_identity_arguments(p.oid) AS parameters
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname = current_schema() AND p.prokind = 'p'
ORDER BY procedure_name, parameters;
```

![Результат запроса 4](screenshots/04.png)

## 2. Функции

**Запрос 5.** Посчитать заказы клиента № 1.

```sql
CREATE OR REPLACE FUNCTION customer_order_count(p_user_id integer)
RETURNS bigint LANGUAGE sql STABLE AS $$
    SELECT COUNT(*) FROM orders WHERE user_id = p_user_id;
$$;

SELECT customer_order_count(1) AS order_count;
```

![Результат запроса 5](screenshots/05.png)

**Запрос 6.** Найти самое дешёвое блюдо ресторана № 2. При совпадении цен выбрать блюдо с меньшим номером.

```sql
CREATE OR REPLACE FUNCTION cheapest_dish_name(p_restaurant_id integer)
RETURNS text LANGUAGE sql STABLE AS $$
    SELECT name FROM dishes WHERE restaurant_id = p_restaurant_id
    ORDER BY price, id LIMIT 1;
$$;

SELECT cheapest_dish_name(2) AS dish_name;
```

![Результат запроса 6](screenshots/06.png)

**Запрос 7.** Узнать, сколько порций входит в заказ № 1.

```sql
CREATE OR REPLACE FUNCTION order_portions(p_order_id integer)
RETURNS bigint LANGUAGE sql STABLE AS $$
    SELECT COALESCE(SUM(quantity), 0) FROM order_items WHERE order_id = p_order_id;
$$;

SELECT order_portions(1) AS portions;
```

![Результат запроса 7](screenshots/07.png)

## 3. Функции с переменными

**Запрос 8.** Рассчитать стоимость заказа № 1 со скидкой 10 %. Для расчёта использовать цены на момент заказа.

```sql
CREATE OR REPLACE FUNCTION discounted_order_total(p_order_id integer)
RETURNS numeric LANGUAGE plpgsql STABLE AS $$
DECLARE
    v_subtotal numeric;
    v_discount CONSTANT numeric := 0.10;
BEGIN
    SELECT COALESCE(SUM(quantity * price), 0) INTO v_subtotal
    FROM order_items WHERE order_id = p_order_id;
    RETURN ROUND(v_subtotal * (1 - v_discount), 2);
END;
$$;

SELECT discounted_order_total(1) AS discounted_total;
```

![Результат запроса 8](screenshots/08.png)

**Запрос 9.** Узнать средний чек доставленных заказов ресторана № 1. Если таких заказов пока нет, функция вернёт NULL.

```sql
CREATE OR REPLACE FUNCTION average_delivered_total(p_restaurant_id integer)
RETURNS numeric LANGUAGE plpgsql STABLE AS $$
DECLARE
    v_average numeric;
BEGIN
    SELECT AVG(total_price) INTO v_average
    FROM orders WHERE restaurant_id = p_restaurant_id AND status = 'доставлен';
    RETURN ROUND(v_average, 2);
END;
$$;

SELECT average_delivered_total(1) AS average_check;
```

![Результат запроса 9](screenshots/09.png)

**Запрос 10.** Найти разницу между самой высокой и самой низкой ценой в меню ресторана № 1.

```sql
CREATE OR REPLACE FUNCTION menu_price_range(p_restaurant_id integer)
RETURNS numeric LANGUAGE plpgsql STABLE AS $$
DECLARE
    v_min_price numeric;
    v_max_price numeric;
BEGIN
    SELECT MIN(price), MAX(price) INTO v_min_price, v_max_price
    FROM dishes WHERE restaurant_id = p_restaurant_id;
    RETURN v_max_price - v_min_price;
END;
$$;

SELECT menu_price_range(1) AS price_difference;
```

![Результат запроса 10](screenshots/10.png)

**Запрос 11.** Посмотреть все функции текущей схемы, их параметры и тип результата.

```sql
SELECT p.proname AS function_name,
       pg_get_function_identity_arguments(p.oid) AS parameters,
       pg_get_function_result(p.oid) AS result_type
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname = current_schema() AND p.prokind = 'f'
ORDER BY function_name, parameters;
```

![Результат запроса 11](screenshots/11.png)

## 4. Блоки PL/pgSQL

**Запрос 12. DO.** Однократно подсчитать свободных курьеров и вывести их количество.

```sql
DO $$
DECLARE
    v_available bigint;
BEGIN
    SELECT COUNT(*) INTO v_available FROM couriers WHERE status = 'свободен';
    RAISE NOTICE 'Свободных курьеров: %', v_available;
END;
$$;
```

![Результат запроса 12](screenshots/12.png)

**Запрос 13. IF.** Проверить, можно ли изменить адрес заказа № 4.

```sql
DO $$
DECLARE
    v_status text;
BEGIN
    SELECT status INTO v_status FROM orders WHERE id = 4;
    IF NOT FOUND THEN
        RAISE NOTICE 'Заказ № 4 не найден';
    ELSIF v_status = 'создан' THEN
        RAISE NOTICE 'Адрес доставки ещё можно изменить';
    ELSE
        RAISE NOTICE 'Адрес уже зафиксирован. Статус заказа: %', v_status;
    END IF;
END;
$$;
```

![Результат запроса 13](screenshots/13.png)

**Запрос 14. CASE.** Вывести подсказку клиенту в зависимости от статуса заказа № 3.

```sql
DO $$
DECLARE
    v_status text;
BEGIN
    SELECT status INTO STRICT v_status FROM orders WHERE id = 3;
    CASE v_status
        WHEN 'создан' THEN RAISE NOTICE 'Заказ принят';
        WHEN 'готовится' THEN RAISE NOTICE 'Ресторан готовит блюда';
        WHEN 'в пути' THEN RAISE NOTICE 'Курьер везёт заказ';
        WHEN 'доставлен' THEN RAISE NOTICE 'Заказ доставлен';
        ELSE RAISE NOTICE 'Уточните статус у оператора';
    END CASE;
END;
$$;
```

![Результат запроса 14](screenshots/14.png)

**Запрос 15. WHILE.** Рассчитать стоимость от одной до трёх порций чизбургера по текущей цене.

```sql
DO $$
DECLARE
    v_quantity integer := 1;
    v_price numeric;
BEGIN
    SELECT price INTO STRICT v_price FROM dishes WHERE id = 1;
    WHILE v_quantity <= 3 LOOP
        RAISE NOTICE 'Порций: %, стоимость: % руб.', v_quantity, v_quantity * v_price;
        v_quantity := v_quantity + 1;
    END LOOP;
END;
$$;
```

![Результат запроса 15](screenshots/15.png)

**Запрос 16. EXCEPTION.** Попробовать установить нулевую цену блюда и обработать нарушение ограничения. После ошибки проверить исходную цену.

```sql
DO $$
BEGIN
    CALL set_dish_price(1, 0);
EXCEPTION
    WHEN check_violation THEN
        RAISE NOTICE 'Цена блюда должна быть больше нуля';
END;
$$;

SELECT name, price FROM dishes WHERE id = 1;
```

![Результат запроса 16](screenshots/16.png)

**Запрос 17. RAISE.** Вывести сообщение для курьера с номером заказа № 4 и адресом доставки.

```sql
DO $$
DECLARE
    v_order_id CONSTANT integer := 4;
    v_address text;
BEGIN
    SELECT delivery_address INTO STRICT v_address FROM orders WHERE id = v_order_id;
    RAISE NOTICE 'Заказ № %. Адрес доставки: %', v_order_id, v_address;
END;
$$;
```

![Результат запроса 17](screenshots/17.png)
