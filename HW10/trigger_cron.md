# HW10. Триггеры и задания по расписанию

## 1. Триггеры

**Запрос 1.** Привести email нового клиента к нижнему регистру и убрать пробелы по краям.

```sql
CREATE OR REPLACE FUNCTION normalize_user_email() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.email := lower(trim(NEW.email));
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER normalize_email
BEFORE INSERT ON users
FOR EACH ROW EXECUTE FUNCTION normalize_user_email();

BEGIN;
INSERT INTO users (name, email)
VALUES ('Тестовый клиент', '  CLIENT10@Example.COM  ')
RETURNING email;
ROLLBACK;
```

![Результат запроса 1](screenshots/01.png)

**Запрос 2.** Убрать лишние пробелы в названии блюда при добавлении в меню.

```sql
CREATE OR REPLACE FUNCTION normalize_dish_name() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.name := trim(regexp_replace(NEW.name, '[[:space:]]+', ' ', 'g'));
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER normalize_name
BEFORE INSERT ON dishes
FOR EACH ROW EXECUTE FUNCTION normalize_dish_name();

BEGIN;
INSERT INTO dishes (name, price, restaurant_id)
VALUES ('  Салат   овощной  ', 220, 1)
RETURNING name;
ROLLBACK;
```

![Результат запроса 2](screenshots/02.png)

**Запрос 3.** Сохранить прежний и новый статус заказа при его изменении.

```sql
CREATE TABLE IF NOT EXISTS order_status_history (
    order_id integer NOT NULL,
    old_status text NOT NULL,
    new_status text NOT NULL,
    changed_at timestamptz NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION record_order_status() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO order_status_history (order_id, old_status, new_status)
    VALUES (NEW.id, OLD.status, NEW.status);
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER log_status_change
AFTER UPDATE OF status ON orders FOR EACH ROW
WHEN (OLD.status IS DISTINCT FROM NEW.status)
EXECUTE FUNCTION record_order_status();

BEGIN;
UPDATE orders SET status = 'готовится' WHERE id = 4;
SELECT order_id, old_status, new_status
FROM order_status_history WHERE order_id = 4;
ROLLBACK;
```

![Результат запроса 3](screenshots/03.png)

**Запрос 4.** После массового обновления меню один раз вывести количество блюд, у которых изменилась цена.

```sql
CREATE OR REPLACE FUNCTION report_price_changes() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
    v_count bigint;
BEGIN
    SELECT COUNT(*) INTO v_count
    FROM old_dishes o JOIN new_dishes n USING (id)
    WHERE o.price IS DISTINCT FROM n.price;
    RAISE NOTICE 'Изменена цена блюд: %', v_count;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER report_menu_update
AFTER UPDATE ON dishes
REFERENCING OLD TABLE AS old_dishes NEW TABLE AS new_dishes
FOR EACH STATEMENT EXECUTE FUNCTION report_price_changes();

BEGIN;
UPDATE dishes SET price = price + 10 WHERE id IN (1, 2);
ROLLBACK;
```

![Результат запроса 4](screenshots/04.png)

**Запрос 5.** При удалении блюда вывести его название и последнюю цену.

```sql
CREATE OR REPLACE FUNCTION report_removed_dish() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Удалено из меню: %, цена: % руб.', OLD.name, OLD.price;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER report_menu_removal
AFTER DELETE ON dishes
FOR EACH ROW EXECUTE FUNCTION report_removed_dish();

BEGIN;
INSERT INTO dishes (id, name, price, restaurant_id)
VALUES (-1001, 'Тост с сыром', 150, 1);
DELETE FROM dishes WHERE id = -1001;
ROLLBACK;
```

![Результат запроса 5](screenshots/05.png)

**Запрос 6.** После удаления нескольких позиций заказа вывести одно сообщение с общим числом удалённых порций.

```sql
CREATE OR REPLACE FUNCTION report_removed_portions() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
    v_portions bigint;
BEGIN
    SELECT COALESCE(SUM(quantity), 0) INTO v_portions FROM removed_items;
    RAISE NOTICE 'Всего удалено порций: %', v_portions;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER report_items_removal
AFTER DELETE ON order_items REFERENCING OLD TABLE AS removed_items
FOR EACH STATEMENT EXECUTE FUNCTION report_removed_portions();

BEGIN;
DELETE FROM order_items WHERE order_id IN (1, 2);
ROLLBACK;
```

![Результат запроса 6](screenshots/06.png)

**Запрос 7.** Посмотреть пользовательские триггеры текущей схемы, событие, момент и уровень срабатывания.

```sql
SELECT trigger_name, event_manipulation AS event,
       action_timing AS timing, action_orientation AS level
FROM information_schema.triggers
WHERE trigger_schema = current_schema()
ORDER BY event_object_table, trigger_name;
```

![Результат запроса 7](screenshots/07.png)

## 2. Задания по расписанию

Для запуска нужен PostgreSQL с `pg_cron` в `shared_preload_libraries`. Примеры выполняются в базе планировщика, в схеме `public`.

**Запрос 8.** Раз в минуту обновлять сводку заказов по статусам.

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;

CREATE MATERIALIZED VIEW IF NOT EXISTS order_status_summary AS
SELECT status, COUNT(*) AS order_count FROM orders GROUP BY status;

SELECT cron.schedule('hw10_order_summary', '* * * * *',
    $$REFRESH MATERIALIZED VIEW public.order_status_summary$$) AS job_id;
```

![Результат запроса 8](screenshots/08.png)

**Запрос 9.** Каждые две минуты обновлять количество свободных курьеров по виду транспорта.

```sql
CREATE MATERIALIZED VIEW IF NOT EXISTS available_courier_summary AS
SELECT transport_type, COUNT(*) AS courier_count
FROM couriers WHERE status = 'свободен'
GROUP BY transport_type;

SELECT cron.schedule('hw10_courier_summary', '*/2 * * * *',
    $$REFRESH MATERIALIZED VIEW public.available_courier_summary$$) AS job_id;
```

![Результат запроса 9](screenshots/09.png)

**Запрос 10.** Каждые три минуты проверять историю статусов и удалять записи старше 90 дней.

```sql
SELECT cron.schedule('hw10_history_cleanup', '*/3 * * * *',
    $$DELETE FROM public.order_status_history
      WHERE changed_at < now() - interval '90 days'$$) AS job_id;
```

![Результат запроса 10](screenshots/10.png)

**Запрос 11.** Посмотреть расписание и состояние трёх заданий.

```sql
SELECT jobid, jobname, schedule, active
FROM cron.job
WHERE jobname IN ('hw10_order_summary', 'hw10_courier_summary', 'hw10_history_cleanup')
ORDER BY jobid;
```

![Результат запроса 11](screenshots/11.png)

**Запрос 12.** После срабатывания расписания посмотреть последний запуск каждого задания и ответ PostgreSQL.

```sql
SELECT DISTINCT ON (j.jobid) j.jobname, r.start_time, r.status, r.return_message
FROM cron.job j JOIN cron.job_run_details r USING (jobid)
WHERE j.jobname IN ('hw10_order_summary', 'hw10_courier_summary', 'hw10_history_cleanup')
ORDER BY j.jobid, r.runid DESC;
```

![Результат запроса 12](screenshots/12.png)
