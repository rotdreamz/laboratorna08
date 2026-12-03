# Лабораторна робота 08. Контейнеризація проєкту

ПІБ: Конашук Владислав Сергійович
Група: ІПЗ-21
Склад команди: 1 особа (В.Конашук)
Тема проєкту: Інтернет магазин: Лимон
Репозиторій: https://github.com/rotdreamz/laboratorna08

## 1. Особистий внесок

Роботу виконано індивідуально на основі проєкту лабораторної роботи 7 (копія проєкту, новий репозиторій). **До роботи заключався ШІ-асистент Claude**: він пояснював кроки контейнеризації, запропонував вміст `Dockerfile`, `compose.yaml`, `compose.dev.yaml`, `.dockerignore`, `.env.example` та зміни в `app.py`, а також допомагав розібратися з помилками під час встановлення Docker Desktop (WSL 2) і запуску контейнерів. Увесь код я вставляв у проєкт, збирав образ, запускав контейнери, перевіряв `/health` і збереження даних після перезапуску самостійно. Результат роботи я розумію і можу пояснити.

Що зроблено:

- створено новий репозиторій і перенесено до нього код лабораторної 7;
- створено багатоетапний `Dockerfile` на базі `python:3.13-slim` з кешуванням шарів і health check;
- налаштовано `compose.yaml`: порти, `env_file`, named volume для SQLite, health check, `restart: unless-stopped`;
- базу даних SQLite винесено у volume `sqlite_data`, шлях береться зі змінної `DATABASE_PATH`;
- конфігурацію (`SECRET_KEY`, `FLASK_DEBUG`) винесено у `.env`, у репозиторії лише шаблон `.env.example`;
- додано `.dockerignore`, щоб в образ не потрапляли `venv`, `.git`, `.env`, локальна база й тести;
- у `app.py` додано endpoint `/health`, читання конфігурації зі змінних середовища та запуск на `0.0.0.0`;
- додано окрему конфігурацію для розробки `compose.dev.yaml`;
- описано backup і відновлення бази, типові проблеми та їх вирішення.

Історія комітів: https://github.com/rotdreamz/laboratorna08/commits/main

## 2. Запуск

Потрібен Docker Desktop (у Windows із WSL 2), він має бути запущений.

```
git clone https://github.com/rotdreamz/laboratorna08.git
cd laboratorna08
copy .env.example .env
docker compose up --build
```

У Linux і macOS замість `copy` використовуйте `cp`. У файлі `.env` треба замінити `SECRET_KEY` на випадковий рядок, його можна згенерувати так:

```
python -c "import secrets; print(secrets.token_hex(32))"
```

Після запуску застосунок доступний на http://localhost:5000, перевірка стану на http://localhost:5000/health. База даних спочатку порожня, товари додаються через адмін-панель http://localhost:5000/admin.

Запуск у фоні та керування:

```
docker compose up -d --build
docker compose ps
docker compose logs -f web
docker compose down
```

**Увага:** `docker compose down -v` видаляє також volume, тобто всю базу даних.

## 3. Архітектура та образ

```
Браузер ──► localhost:5000 ──► контейнер flask_app (python app.py)
                                     │
                                     │ DATABASE_PATH=/app/data/database.db
                                     ▼
                           named volume sqlite_data
                         (зберігається поза контейнером)
```

База даних лежить не в образі, а у named volume, тому дані переживають `docker compose down`, перезбирання образу та оновлення коду.

| Параметр | Значення |
|---|---|
| Базовий образ | `python:3.13-slim` |
| Багатоетапна збірка | так: етап `builder` встановлює залежності у `/opt/venv`, у фінальний образ копіюється лише готове віртуальне середовище |
| Розмір образу | 251 МБ на диску (59,2 МБ стисненого вмісту), команда `docker images` |
| Кешування шарів | `requirements.txt` копіюється окремо від коду |
| Health check | `HEALTHCHECK` перевіряє `/health` через Python (у `slim` немає `curl` і `wget`) |

## 4. Конфігурація

Сервіс `web` у `compose.yaml`:

| Елемент | Призначення |
|---|---|
| `build: .` | збірка образу з `Dockerfile` |
| `ports: 5000:5000` | доступ до застосунку з хоста |
| `env_file: .env` | змінні середовища з файлу `.env` |
| `volumes: sqlite_data:/app/data` | зберігання бази SQLite |
| `restart: unless-stopped` | автоматичний перезапуск контейнера |
| `healthcheck` | кожні 30 с перевіряє `/health`, статус `healthy` видно в `docker compose ps` |

Змінні середовища (шаблон у `.env.example`):

| Змінна | Значення за замовчуванням | Призначення |
|---|---|---|
| `SECRET_KEY` | `change-this-to-random-string` | секретний ключ Flask (сесії, flash), у `.env` має бути випадковий рядок |
| `FLASK_DEBUG` | `0` | `1` вмикає режим налагодження, у робочому середовищі має бути `0` |
| `DATABASE_PATH` | `/app/data/database.db` | шлях до файлу бази, задається в `Dockerfile` і `compose.yaml` |

Файл `.env` додано до `.gitignore` і `.dockerignore`, тому він не потрапляє ні в репозиторій, ні в образ.

## 5. Режим розробки

У `compose.dev.yaml` код проєкту підключається в контейнер через bind mount, а `FLASK_DEBUG=1` вмикає автоперезапуск, тому зміни видно без перезбирання образу. Обидві конфігурації використовують порт 5000, тому спочатку зупиніть звичайний режим:

```
docker compose down
docker compose -f compose.dev.yaml up --build
```

Повернення до звичайного режиму:

```
docker compose -f compose.dev.yaml down
docker compose up -d
```

## 6. Backup і відновлення бази

SQLite зберігає всю базу в одному файлі, тому backup це копіювання цього файлу. Контейнер має працювати.

Копія на хост:

```
docker cp flask_app:/app/data/database.db ./backup.db
```

Відновлення:

```
docker cp ./backup.db flask_app:/app/data/database.db
docker compose restart web
```

Файл `backup.db` додано до `.gitignore`.

## 7. Типові проблеми

| Симптом | Рішення |
|---|---|
| `failed to connect to the docker API` | Docker Desktop не запущений: запустіть і дочекайтеся **Engine running** |
| `'docker' is not recognized` | Docker не встановлено або термінал відкрито до встановлення: перезапустіть VS Code й відкрийте новий термінал |
| `Virtual Machine Platform ... not enabled` при встановленні | У PowerShell від імені адміністратора виконати `wsl --install`, перезавантажити ПК або встановити Docker у режимі **All-users** |
| `WSL ... is too old` | `wsl --update` у PowerShell від імені адміністратора, потім перезапустити Docker Desktop |
| `env file .env not found` | Створити `.env` із шаблону: `copy .env.example .env` |
| `port is already allocated` | Порт 5000 зайнятий: зупинити інший процес або змінити ліву частину в `ports`, наприклад `"5001:5000"` |
| Сторінка не відкривається | У `app.run()` має бути `host='0.0.0.0'` |
| Контейнер постійно перезапускається | Причина в логах: `docker compose logs web` |
| Зміни коду не видно | Образ містить копію коду на момент збірки: `docker compose up --build` або режим розробки |
| `ModuleNotFoundError` | Додати бібліотеку в `requirements.txt` і перезібрати образ |

Корисні команди для діагностики:

```
docker compose ps
docker compose logs -f web
docker compose exec web sh
docker compose exec web ls -la /app/data
docker inspect --format "{{json .State.Health}}" flask_app
```

## 8. Тести

Тести з лабораторної 7 залишилися в проєкті й запускаються локально (в образ не потрапляють, див. `.dockerignore`):

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pytest -v
```

Опис тестових сценаріїв дивіться в [TESTING.md](TESTING.md).

## 9. Висновки

Проєкт інтернет-магазину контейнеризовано: застосунок запускається однією командою `docker compose up --build`. Багатоетапна збірка та `.dockerignore` зменшують розмір образу й не пропускають у нього зайві файли та секрети. База SQLite зберігається у named volume, тому дані не втрачаються при видаленні контейнера й перезбиранні образу. Health check і `restart: unless-stopped` підвищують надійність, а окремий `compose.dev.yaml` робить зручною розробку. Під час роботи я розібрався з образами, контейнерами та volumes, особливостями SQLite у контейнерах і типовими помилками запуску.