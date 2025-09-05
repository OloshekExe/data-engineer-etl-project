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

Проект организован следующим образом:

- `csv_to_postgres_etl/` — основная задача: загрузка данных из CSV в PostgreSQL  
  - `company_loader.py` — скрипт загрузки с проверкой дубликатов  
  - `companies.csv` — исходный файл с данными  
  - `top_regions.sql` — SQL-запрос: топ-10 регионов по количеству компаний  

- `api_json_to_postgres/` — практика: загрузка JSON через API в PostgreSQL  

- `sql_inactive_companies/` — SQL-задача: выявление компаний без заказов  

- `fns_zakupki_etl/` — описание архитектуры регулярного обновления данных из ФНС  

- `deploy/` — автоматизация запуска  
  - `run_loader.bat` — скрипт для запуска в Windows  
  - `cron_setup.sh` — скрипт для настройки cron в Linux/WSL  

- `airflow/dags/` — оркестрация  
  - `company_loader_dag.py` — DAG для Airflow  

- `config/` — конфигурационные файлы  
  - `.env.example` — шаблон переменных окружения  

- `requirements.txt` — список зависимостей Python  

- `README.md` — этот файл  

- `LICENSE` — лицензия (MIT)  

- `Теоретическая_часть.md` — ответы на теоретические вопросы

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
