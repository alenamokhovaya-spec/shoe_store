# ООО «Обувь» — приложение для учета обуви

## Описание проекта

Проект представляет собой приложение для учета товаров обувного магазина ООО «Обувь».

## Используемые технологии

- Python 3.13
- Flet
- PostgreSQL
- psycopg2

## Структура проекта

- `main.py` — основной файл запуска приложения.
- `database.py` — работа с базой данных.
- `config.py` — настройки приложения и подключения к базе данных.
- `config.example.py` — пример файла конфигурации без настоящего пароля.
- `modules/` — дополнительные модули приложения.
- `assets/` — изображения и другие ресурсы приложения.
- `storage/` — папка для хранения данных.

## ER-диаграмма базы данных

Схема базы данных проекта представлена в виде ER-диаграммы. Графическое изображение находится в директории `docs/ER-diagram.png`.

Основные сущности базы данных:

- **`tovar`** — справочник товаров (обуви). Содержит артикул, наименование, единицу измерения, цену, информацию о поставщике и производителе, категорию, действующую скидку, количество на складе, описание и фото.
- **`orders`** — информация о заказах. Включает номер заказа, даты оформления и доставки, адрес пункта выдачи, ФИО авторизованного клиента, код для получения и текущий статус заказа.
- **`order_pick_up_points`** — справочник адресов пунктов выдачи заказов.
- **`orders_articles`** — связующая таблица (состав заказа), которая хранит информацию о том, какие именно товары (`tovar_id`) и в каком количестве входят в конкретный заказ (`Номер заказа`).
- **`users`** — данные пользователей системы. Содержит роль сотрудника, ФИО, логин и пароль для авторизации.

## Установка и запуск

1. Установить Python 3.13.
2. Установить PostgreSQL.
3. Установить необходимые зависимости:

   ```bash
   pip install -r requirements.txt
   ```

4. Создать файл `config.py` на основе `config.example.py` и указать параметры подключения к базе данных.
5. Запустить приложение:

   ```bash
   python main.py
   ```

## Запуск PostgreSQL через Docker Compose

### Предварительные требования
- Windows 10/11, Docker Desktop с Linux containers, Docker Compose v2.
- Python 3.10 и зависимости проекта (`pip install -r requirements.txt`).
- Файл резервной копии БД `db_shoe_store.sql` (custom-дамп `pg_dump`, формат 1.16, создан PostgreSQL 18).

### Создание .env
Скопируйте `.env.example` в `.env` и задайте локальный пароль:
POSTGRES_DB=shoe_store
POSTGRES_USER=shoe_user
POSTGRES_PASSWORD=<локальный пароль>
POSTGRES_HOST_PORT=5433
`.env` исключён из Git (`.gitignore`); не коммитьте его.

### Команды запуска
docker compose up --build -d
docker compose ps
Ожидаемое состояние: `db` — `Up (healthy)`, `db-check` — `Exited (0)`.

### Импорт БД
docker compose cp db_shoe_store.sql db:/tmp/db_shoe_store.dump
docker compose exec db pg_restore --no-owner --no-privileges --no-acl --dbname=shoe_store --username=shoe_user --verbose /tmp/db_shoe_store.dump
Ожидается 5 таблиц.

### Адрес подключения приложения
В `config.py` в словаре `DB_CONFIG`:
- `host`: `localhost`
- `port`: `5433`
- `database`: `shoe_store`
- `user`: `shoe_user`
- `password`: значение `POSTGRES_PASSWORD` из `.env`

Сервис `db-check` внутри Compose подключается к `db:5432` по имени сервиса. Приложение PyQt5 в Windows подключается к `localhost:5433` — опубликованному порту контейнера.

### Проверка
docker compose run --rm db-check
Ожидается: `OK: база=shoe_store; таблиц=5`.
docker compose exec db pg_isready -U shoe_user -d shoe_store
Ожидается: `accepting connections`.

### Остановка
docker compose stop
docker compose start

Постоянное хранение и сети
В проекте настроено постоянное хранение данных PostgreSQL и изолированная сеть для взаимодействия сервисов.

Именованный том (Volume)
Для сохранения данных базы данных используется именованный том db_data.

Он монтируется в контейнер db по пути /var/lib/postgresql (для PostgreSQL 18+).

Благодаря тому, данные сохраняются даже при удалении или пересоздании контейнера (например, командой docker compose down или docker compose up --force-recreate).

Резервное копирование и восстановление
Резервные копии сохраняются в локальную папку backups/, которая исключена из Git (добавлена в .gitignore).

Создание резервной копии:

bash
# Создать дамп базы внутри контейнера
docker compose exec db pg_dump -U shoe_user -d shoe_store -f /tmp/backup.sql
# Скопировать дамп на компьютер
docker compose cp db:/tmp/backup.sql ./backups/backup.sql
Восстановление из резервной копии:

bash
# Скопировать дамп в контейнер
docker compose cp ./backups/backup.sql db:/tmp/restore.sql
# Выполнить восстановление
docker compose exec db psql -v ON_ERROR_STOP=1 -U shoe_user -d shoe_store -f /tmp/restore.sql
(Примечание: замените shoe_user и shoe_store на ваши актуальные значения из .env, если они отличаются).

Запуск проекта
bash
docker compose up -d --build
Сетевые адреса
Внутри Docker-сети (shoe-backend): Сервисы общаются по именам. Например, db-check подключается к базе по адресу db:5432.

Из Windows (хост-системы): Приложение PyQt5 подключается к базе через опубликованный порт 127.0.0.1:5433. Порт доступен только на локальном интерфейсе.

⚠️ Важное предупреждение
Никогда не выполняйте docker compose down -v, если не хотите потерять данные!
Флаг -v удаляет именованные тома, объявленные в compose.yaml. Это приведет к полной потере данных в базе PostgreSQL. Для обычной остановки используйте docker compose down (без -v).

## Сборка Windows-приложения

Приложение упаковано в исполняемый файл (EXE) с помощью **PyInstaller** в режиме `onedir`.

*   **Версия Python:** 3.13.x (уточните вашу версию, если она отличается).
*   **Версия PyInstaller:** 6.22.x.
*   **Команда сборки:**
    ```bash
    python -m PyInstaller --noconfirm --clean --onedir --name ShoeStore --add-data "assets:assets" main.py
Структура сборки
dist/ShoeStore/ — готовый к запуску каталог. Содержит ShoeStore.exe и папку _internal с библиотеками. Нельзя переносить только EXE, необходимо копировать папку целиком.

ShoeStore.spec — файл конфигурации сборки, сохранен в репозитории для воспроизводимости.

Конфигурация
Приложение использует внешний файл config.ini, который должен находиться в той же папке, что и ShoeStore.exe. Это позволяет менять настройки подключения к базе данных без повторной пересборки программы.

text

---

### 💾 3. Что делать дальше (Git)

После того как вы создали и отредактировали эти файлы:

1. **Проверьте `.gitignore`**. Убедитесь, что там есть строки для исключения временных файлов сборки и архивов:
   ```text
   build/
   dist/
   .venv/
   ShoeStore-release/
   ShoeStore-release.zip
Сделайте коммит (как требует задание):

powershell
git status
git add README.md INSTALL.md .gitignore ShoeStore.spec
git commit -m "Подготовлена Windows-сборка и комплект поставки"
git push -u origin feature/windows-build

## Автор

alenamokhovaya-spec

Разработка проекта ведется с использованием системы контроля версий Git.