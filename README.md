# OOO Shoes (Django + MySQL)

## Основание и ограничения
- **Данные** берутся из MySQL БД `ooo_shoes`, как ты и требовал.
- **Скриншоты** использованы только чтобы понять *структуру колонок* (потому что DDL/SQL-схема не приложена). Значения со скринов не используются.
- Модели помечены `managed = False`, чтобы Django **не пытался создавать/менять** твои таблицы `Users/Products/Orders`.
- Все изменения (CRUD) идут в MySQL через ORM.

## Подключение к БД
По умолчанию уже стоят твои параметры:

MYSQL_HOST=localhost  
MYSQL_USER=postgres  
MYSQL_PASSWORD=1234  
MYSQL_DB=ooo_shoes  
MYSQL_PORT=5432  

Можно переопределить через переменные окружения или `.env`.

## Установка и запуск
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/Mac: source .venv/bin/activate

pip install -r requirements.txt

# создаст таблицы Django для сессий (django_session) в этой же базе
python manage.py migrate

python manage.py runserver
```

Открой: http://127.0.0.1:8000

## Роли и доступ
- Гость: товары `/products/` без фильтров/поиска/сортировки
- Авторизованный клиент: товары без фильтров + `/orders/` (только свои; `Orders.ClientName == Users.UserFullName`)
- Менеджер: товары с фильтрами/поиском/сортировкой + `/orders/` (все; только просмотр)
- Администратор: товары с фильтрами + CRUD; заказы CRUD

## Картинки товаров
В БД поле `Products.Image` ожидается как строка (например `1.jpg`).  
Файлы можно положить в папку `media/` проекта, тогда они будут доступны по `/media/<имя_файла>`.

## Если у тебя другие имена таблиц
По умолчанию:
- `Users`
- `Products`
- `Orders`

Если в твоей БД иначе, поправь `db_table` в `store/models.py`.
