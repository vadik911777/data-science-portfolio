# Анализ ДТП

[Открыть тетрадь](notebook/collision-analysis.ipynb) · [Все проекты](../README.md)

Анализ обстоятельств зарегистрированных аварий и классификация водителей по признаку виновности в ДТП.

**Результат** — ROC-AUC 0,6814

**Инструменты** — PostgreSQL, SQLAlchemy, pandas, Random Forest

## Как запустить

Учебный проект Яндекс Практикума. Исходные данные в репозиторий не включены. Для подключения к PostgreSQL задайте переменную окружения `COLLISIONS_DATABASE_URL` со строкой подключения SQLAlchemy. Нужны таблицы `collisions`, `parties` и `vehicles`.

Из папки проекта в окружении Python 3.11 выполните

```bash
python -m pip install -r requirements.txt
python -m jupyter lab notebook/collision-analysis.ipynb
```

Запускайте ячейки последовательно из каталога `notebook/`.
