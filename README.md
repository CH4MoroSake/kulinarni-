# StudyBot — чат-бот поддержки для кулинаров :

Веб-приложение «Чат-бот поддержки»: пользователь регистрируется, входит в систему, создаёт сессию диалога и общается с ботом. Бот отвечает по ключевым словам (учебная тематика) и сохраняет историю переписки.

## Стек

- **Backend:** FastAPI, SQLAlchemy 2, Alembic, Pydantic, PyJWT, bcrypt
- **БД:** SQLite (по умолчанию), настраивается через `.env`
- **Тесты:** pytest + httpx (TestClient)
- **Frontend:** HTML5, CSS3, JavaScript (ES-модули, fetch, async/await, localStorage)

## Структура проекта
```text
Mproject/
├── backend/
│ ├── app/
│ │ ├── main.py # точка входа FastAPI, CORS, подключение роутеров
│ │ ├── config.py # настройки из .env (SECRET_KEY, DATABASE_URL)
│ │ ├── database.py # engine, SessionLocal, Base, get_db
│ │ ├── dependencies.py # get_current_user (проверка JWT)
│ │ ├── models/ # SQLAlchemy-модели: User, ChatSession, Message
│ │ ├── schemas/ # Pydantic-схемы запросов/ответов
│ │ ├── routers/ # эндпоинты: auth.py, chat.py
│ │ └── services/ # бизнес-логика: auth.py (хэши, JWT), bot.py
│ ├── migrations/ # Alembic-миграции
│ ├── tests/ # pytest: conftest.py, test_auth.py, test_chat.py
│ ├── alembic.ini
│ └── requirements.txt
├── frontend/
│ ├── css/ # стили (CSS-переменные, адаптивность)
│ ├── js/ # модули: API-клиент, отрисовка чата, логика
│ ├── index.html # окно чата
│ ├── login.html # вход
│ └── register.html # регистрация
├── .env.example
├── .gitignore
└── README.md
```

## Возможности

### Аутентификация
- Регистрация (`POST /auth/register`) с проверкой уникальности email и username.
- Вход (`POST /auth/login`) с выдачей JWT-токена (срок жизни 60 минут).
- Пароли хранятся только в виде bcrypt-хэша.
- Защищённые эндпоинты проверяют токен через `Depends(get_current_user)`.

### Чат
- Создание сессии диалога (`POST /chat/session`).
- Отправка сообщения (`POST /chat/message`): сохраняется сообщение пользователя, генерируется и сохраняется ответ бота.
- История диалога (`GET /chat/history/{session_id}`).
- Список сессий пользователя (`GET /chat/sessions`).
- Удаление сессии (`DELETE /chat/session/{session_id}`) с каскадным удалением сообщений.
- Доступ к чужой сессии запрещён (404) — проверяется принадлежность `user_id`.

### Бот
- Ответы по ключевым словам: приветствие, `python`, `html`, `экзамен`.
- Ответ по умолчанию, если совпадений нет.

### Валидация и ошибки
- Pydantic-схемы проверяют типы, email, длину и непустые значения.
- Корректные HTTP-коды: 201, 400, 401, 404, 422.