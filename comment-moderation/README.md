# Модерация комментариев

[Открыть тетрадь](notebook/comment-moderation.ipynb) · [Все проекты](../README.md)

Классификация англоязычных комментариев по признаку токсичности. Сравнение трёх моделей после лемматизации и векторизации текстов.

**Результат** — F1 0,7867

**Инструменты** — NLTK, TF-IDF, scikit-learn

Для NLTK 3.9 перед запуском выполните `python -m nltk.downloader averaged_perceptron_tagger_eng`.

## Как запустить

Учебный проект Яндекс Практикума. Исходные данные в репозиторий не включены. В папке `data/` рядом с README разместите `toxic_comments.csv`.

Из папки проекта в окружении Python 3.11 выполните

```bash
python -m pip install -r requirements.txt
python -m jupyter lab notebook/comment-moderation.ipynb
```

Запускайте ячейки последовательно из каталога `notebook/`.
