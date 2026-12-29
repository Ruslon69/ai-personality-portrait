# Soul Arkana

A personal self-reflection and entertainment app exploring guided questions, Tarot and numerology content, personal reports and saved results.

**Development is on hold.** I’ve decided to pause Soul Arkana at the pre-release stage. I’m keeping this repository public so you can explore the app and the decisions behind it.

## My work as product owner

I took Soul Arkana from an idea to a working app in four languages. I set the priorities, reviewed each iteration, and shaped the visual design and the voice of the product.

I’m especially proud of what happens on a second visit. Someone might start with a few questions, an optional voice recording, or a Tarot spread. Weeks later, they can reopen a saved portrait or reading and see what stands out to them now. That possibility guided my decisions about navigation, history, and how much information to show at once.

I also worked on the tone of the results. Across English, Russian, Ukrainian, and Spanish, I wanted each interpretation to leave people room to draw their own conclusions.

## Review the project

- [User flow](docs/user-flow.md) — the intended journey through the product.
- [Screen catalogue](docs/screen-catalog.md) — the scope and purpose of the screens.
- [Release readiness](docs/release-readiness.md) — remaining work before a public launch.
- [Frontend](frontend/) and [backend](backend/) — implementation folders.

The app is intended for reflection and entertainment. Its interpretations are not medical or psychological diagnoses, scientific personality measurements or predictions.

<details>
<summary>Project documentation and local setup in Russian</summary>

## Название продукта

**Soul Arkana** — пространство для саморефлексии через Таро, нумерологию, личный портрет и сохранённый путь. **The answers are already within.**

## О продукте

Пользователь отвечает на короткие вопросы, записывает подготовленный текст голосом и указывает данные рождения. Сервис объединяет ответы, базовые особенности речи, интересы и интерпретационные блоки нумерологии и зодиака в понятный персональный отчёт с бережными рекомендациями.

Результат предназначен для саморефлексии и развлечения. Он не является диагнозом, научным измерением личности или прогнозом будущего.

## Текущий статус

**Я решил поставить разработку Soul Arkana на паузу до публичного запуска.** Оставляю репозиторий открытым, чтобы здесь можно было посмотреть, как устроено приложение и какие решения я принимал по ходу работы. Перед выпуском ещё предстоит проверить развёртывание, соблюдение требований к приватности и готовность сервиса к эксплуатации.

## Мой вклад в проект

Как владелец продукта я довёл Soul Arkana от идеи до работающего приложения на четырёх языках. Я определял, какие функции делать в первую очередь, проверял каждую новую версию и дорабатывал интерфейс и тексты.

Особенно горжусь тем, что к результатам можно вернуться. В первый раз человек может ответить на несколько вопросов, по желанию записать голос или сделать расклад Таро. Спустя несколько недель он может открыть сохранённый портрет или расклад и заметить в нём что-то новое. Поэтому я уделил столько внимания навигации, истории и тому, сколько информации показывать на одном экране.

Отдельно я работал над тем, как звучат интерпретации. Мне было важно, чтобы на русском, английском, украинском и испанском языках они оставляли человеку пространство для собственных выводов.

## Основные документы

- [Видение продукта](docs/product-vision.md)
- [Границы MVP](docs/mvp.md)
- [Основной пользовательский путь](docs/user-flow.md)
- [Правила проекта](docs/project-rules.md)
- [ДНК продукта](docs/product-dna.md)
- [Архитектура пользовательского опыта](docs/experience-architecture.md)
- [Модуль совместимости](docs/compatibility.md)
- [Принципы контента](docs/content-principles.md)
- [Информационная архитектура](docs/information-architecture.md)
- [Карта навигации](docs/navigation-map.md)
- [Каталог экранов](docs/screen-catalog.md)
- [Эмоциональный путь пользователя](docs/product-flow.md)
- [Философия дизайна](docs/design-philosophy.md)
- [Логика AI Engine](docs/ai-engine.md)
- [Приватность и безопасность](docs/privacy-security.md)
- [Архитектура монетизации](docs/monetization-architecture.md)
- [Дизайн-система](docs/design-system.md)
- [Текстовые спецификации экранов](docs/wireframes.md)
- [Требования к production-развёртыванию](docs/release-readiness.md)

## Внутренний рабочий процесс

- **ChatGPT** — архитектор и руководитель: формирует направление, требования и решения.
- **Codex** — исполнитель: изучает утверждённые документы, вносит небольшие проверяемые изменения и отчитывается о результате.
- **Пользователь** — владелец продукта и контролёр: утверждает продуктовые решения, приоритеты и переход к разработке.

Перед любыми изменениями необходимо сверяться с документами проекта. Изменения в продукте и разработка начинаются только после явного утверждения владельца продукта.

## Development

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Проверки frontend:

```bash
npm run lint
npm run format:check
npm run build
```

### Backend

```bash
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -e ".[dev]"
.venv/bin/uvicorn app.main:app --reload
```

После запуска health endpoint доступен по адресу `http://127.0.0.1:8000/health`.

Проверки backend:

```bash
.venv/bin/ruff check .
.venv/bin/ruff format --check .
```

</details>
