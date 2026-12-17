# Удовлетворённость сотрудников и риск увольнения

[Открыть тетрадь](notebook/employee-analytics.ipynb) · [Все проекты](../README.md)

Оценка удовлетворённости работой и прогноз увольнения. Результат первой модели используется как признак во второй задаче.

**Результат** — SMAPE 13,59% и ROC-AUC 0,929

**Инструменты** — pandas, scikit-learn, деревья решений

В авторском тексте встречаются значения предыдущих запусков. В README приведены метрики из вывода ячеек с тестированием.

## Как запустить

Учебный проект Яндекс Практикума. Исходные данные в репозиторий не включены. В папке `data/` рядом с README разместите `train_job_satisfaction_rate.csv`, `test_features.csv`, `test_target_job_satisfaction_rate.csv`, `train_quit.csv`, `test_target_quit.csv`.

Из папки проекта в окружении Python 3.11 выполните

```bash
python -m pip install -r requirements.txt
python -m jupyter lab notebook/employee-analytics.ipynb
```

Запускайте ячейки последовательно из каталога `notebook/`.
