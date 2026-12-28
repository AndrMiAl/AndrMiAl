# AndrewMi · Python и аналитика данных

Разрабатываю сервисы на Python и автоматизирую отчётность. Пишу SQL-запросы, проверяю данные в pandas и переношу повторяющиеся операции из Excel в веб-приложения.

**Рассматриваю стажировки и junior-позиции** в Python-разработке и аналитике данных.

## Опыт работы

- **КонсультантПлюс** · На стажировке готовил аналитические выборки с помощью оконных функций SQL, очищал и преобразовывал данные ЖКХ в pandas. Разрабатывал прототип на Flask по макетам из Figma, настраивал проверку ввода, тестировал пользовательские сценарии и исправлял ошибки.
- **Метрополитен, Единый центр методологии и аттестации** · Разрабатывал внутренние веб-приложения для сотрудников. Проектировал REST API, переносил ручные операции из Excel в веб-формы и автоматизировал обработку данных на Python. Ввёл в эксплуатацию несколько модулей на Flask и React.
- **ОАО «РЖД», Дирекция аварийно-восстановительных средств** · Вёл учёт производственных данных подразделения, сверял записи в реестрах и готовил регулярную отчётность. С помощью Python и Power Query автоматизировал обработку реестров и подготовку сводных таблиц в Excel.
- **ООО «Консалтинг по управлению ИТ»** · Занимался сбором и анализом корпоративных данных, автоматизировал регулярную отчётность. На Python и pandas выстраивал обработку выгрузок от загрузки и очистки данных до формирования отчётов в Excel. Настраивал обработку так, чтобы одни и те же правила можно было применять к данным из разных источников.

## Основные проекты

В [инженерном портфолио](https://github.com/AndrMiAl/engineering-portfolio) собрал схемы и разборы проектов. Для закрытых и командных разработок подготовил отдельные примеры кода без рабочих данных.

| Проект | Задача и решение | Стек |
| --- | --- | --- |
| [**AtlasProf · Атлас профессий**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/atlasprof.md) | Карта показывает профессии, подразделения и пути обучения. Через [Flask API](https://github.com/AndrMiAl/engineering-portfolio/blob/main/examples/atlasprof/flask_routes.py) она получает данные из каталога. | Flask, PostgreSQL, React |
| [**Поиск по документам**](https://github.com/AndrMiAl/document-search-api) | Сервис [загружает 1 500 документов](https://github.com/AndrMiAl/document-search-api/blob/main/app/seed.py) из CSV. Elasticsearch находит совпадения по тексту, а API возвращает записи из PostgreSQL. [Тесты](https://github.com/AndrMiAl/document-search-api/blob/main/tests/test_search_api.py) | FastAPI, SQLAlchemy, PostgreSQL, Elasticsearch |
| [**Теплоснабжение и геоданные**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/hakaton-2024.md) | На хакатоне 2024 года мы обучили модель искать ошибки в данных теплоснабжения. Связали результаты с адресами и [нанесли объекты на карту](https://github.com/AndrMiAl/engineering-portfolio/blob/main/examples/hakaton-2024/map_pipeline.py). | pandas, scikit-learn, TensorFlow, Folium |
| [**ЖКХ40**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/zhkh40.md) | Сервис помогает найти ответ в базе знаний, рассчитать плату за услуги и [составить заявление](https://github.com/AndrMiAl/engineering-portfolio/blob/main/examples/zhkh40/document_service.py) на перерасчёт. | Python, Flask, JavaScript, DOCX |
| [**Панель для двух VPS-провайдеров**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/unified-vps-panel.md) | [Адаптеры](https://github.com/AndrMiAl/engineering-portfolio/blob/main/examples/unified-vps-panel/provider_adapter.py) приводят данные двух площадок к общему формату. Панель показывает статусы сервисов обеих площадок и разделяет их настройки. | Flask, Linux, nginx, n8n |
| [**Автоматизация в n8n**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/n8n-automation.md) | Сценарии передают события в Python-сервисы, повторяют запросы при сбоях и отправляют уведомления. [Пример проверки доступности сервиса](https://github.com/AndrMiAl/engineering-portfolio/blob/main/examples/n8n-automation/workflow.example.json) | n8n, Python, REST API, systemd |

## Мой вклад в командные проекты

- **СКУД.РУТ** · Реализовал выборку одобренных заявок на временные пропуска для проверки на КПП. Участвовал в разработке экспорта в Word и PDF.
- **РУТ (МИИТ) и РЖД** · В команде делали прототип для составления схем транспортных происшествий. Я спроектировал REST API, описал форматы запросов и ответов и работал над хранением версий схем.

## Другие разработки

- [**PageKeeper**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/pagekeeper.md) — расширение для сохранения длинных веб-страниц и чатов в PDF с текстовым слоем или в редактируемый документ Word.
- [**Boberchik Infrastructure**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/boberchik-infrastructure.md) — развёртывание Linux-сервисов, автоматические проверки их состояния, резервное копирование и восстановление.
- [**Обработка видео**](https://github.com/AndrMiAl/engineering-portfolio/blob/main/docs/anime-factory.md) — автоматизация анализа, монтажа и публикации коротких роликов с помощью Python, FFmpeg и n8n.

## Стек и инструменты

**Python / Backend**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)
![REST API](https://img.shields.io/badge/REST-API-005571)

**Data / ML / AI**

![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)

**Automation / DevOps**

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?logo=n8n&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-Linux-000000?logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

**Базы данных**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

**Frontend / Web**

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

**Тестирование / качество**

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?logo=ruff&logoColor=black)

## Учебные проекты

- [**ml-neural-networks-labs**](https://github.com/AndrMiAl/ml-neural-networks-labs) — Jupyter Notebook по ML и нейронным сетям.
- [**kotlin-practice**](https://github.com/AndrMiAl/kotlin-practice) — алгоритмы, коллекции, функции высшего порядка и ООП на Kotlin.
