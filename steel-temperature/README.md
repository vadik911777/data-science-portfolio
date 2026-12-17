# Прогноз температуры стали

[Открыть тетрадь](notebook/steel-temperature.ipynb) · [Все проекты](../README.md)

Прогноз конечной температуры партии по данным о нагреве, продувке газом и подаче материалов. Сравнение случайного леса, CatBoost и нейронной сети.

**Результат** — MAE 5,805 °C

**Инструменты** — SQL, SQLite, pandas, scikit-learn, CatBoost

## Как запустить

Учебный проект Яндекс Практикума. Исходные данные в репозиторий не включены. База SQLite `data/ds-plus-final.db`.

Из папки проекта в окружении Python 3.11 выполните

```bash
python -m pip install -r requirements.txt
python -m jupyter lab notebook/steel-temperature.ipynb
```

Запускайте ячейки последовательно из каталога `notebook/`.
