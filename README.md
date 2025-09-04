# 📊 Data Engineer ETL Project  
**Практическое задание на позицию Data Engineer (ETL/интеграция)**

Проект демонстрирует навыки:
- Загрузки и очистки данных
- Работы с API и PostgreSQL
- SQL-аналитики
- Автоматизации (cron / Airflow)
- Архитектуры ETL-пайплайнов

---

## 🏗️ Структура проекта

data-engineer-etl-project/
├── 📁 csv_to_postgres_etl/ # Основная задача: CSV → PostgreSQL
│ ├── company_loader.py # Загрузка с проверкой дубликатов
│ ├── companies.csv # Пример данных
│ └── top_regions.sql # SQL: топ-10 регионов
│
├── 📁 api_json_to_postgres/ # Практика: JSON по API → PostgreSQL
│
├── 📁 sql_inactive_companies/ # SQL: компании без заказов
│
├── 📁 fns_zakupki_etl/ # Описание регулярного обновления
│
├── 📁 deploy/ # Автоматизация
│ ├── run_loader.bat # Запуск в Windows
│ └── cron_setup.sh # Запуск в Linux/WSL
│
├── 📁 airflow/dags/
│ └── company_loader_dag.py # DAG для Airflow
│
├── 📁 config/
│ └── .env.example # Шаблон переменных окружения
│
├── requirements.txt # Зависимости
├── README.md # Этот файл
├── LICENSE # Лицензия (MIT)
└── Теоретическая_часть.md # Ответы на теоретические вопросы

## 🛠️ Технологии

| Категория | Инструменты |
|---------|-----------|
| Язык | Python 3.8+ |
| ETL | Pandas, SQLAlchemy |
| База данных | PostgreSQL |
| API | `requests` |
| Оркестрация | Apache Airflow, cron |
| Автоматизация | WSL, Планировщик Windows |
| Конфигурация | `.env`, `python-dotenv` |
| Управление зависимостями | `pip`, `requirements.txt` |

---