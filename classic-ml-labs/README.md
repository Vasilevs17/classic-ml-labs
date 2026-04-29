# Classic ML Labs

Учебный репозиторий с лабораторными работами по классическому машинному обучению. Проект объединяет полный цикл базовых ML-задач: от первичной обработки данных и исследовательского анализа до построения моделей регрессии, кластеризации и классификации.

Репозиторий оформлен как единая навигационная точка по курсу: каждая лабораторная работа находится в отдельной папке, содержит исходный Jupyter Notebook и собственный `README.md` с описанием цели, данных, методов и результата.

## Содержание

| № | Раздел | Тема | Данные | Основные инструменты |
|---:|---|---|---|---|
| 01 | [`01-data-preprocessing`](labs/01-data-preprocessing) | Предварительная обработка данных | `salary.csv` | `pandas` |
| 02 | [`02-eda-and-visualization`](labs/02-eda-and-visualization) | Исследовательский анализ и визуализация | `drivers2.csv` | `pandas`, `numpy`, `matplotlib`, `seaborn` |
| 03 | [`03-regression`](labs/03-regression) | Регрессионные модели | `salary.csv` | `scikit-learn`, `LinearRegression`, `PolynomialFeatures`, `KNN`, `DecisionTreeRegressor` |
| 04 | [`04-clustering`](labs/04-clustering) | Кластеризация | синтетические данные, `ecommerce_fraud.csv` | `KMeans`, `AgglomerativeClustering`, `PCA`, `silhouette_score` |
| 05 | [`05-classification`](labs/05-classification) | Классификационные модели | `ecommerce_fraud.csv` | `KNN`, `DecisionTreeClassifier`, `LogisticRegression`, `RandomForestClassifier`, `GridSearchCV` |

## Структура репозитория

```text
classic-ml-labs/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── labs/
│   ├── 01-data-preprocessing/
│   ├── 02-eda-and-visualization/
│   ├── 03-regression/
│   ├── 04-clustering/
│   └── 05-classification/
├── assets/
│   └── figures/
└── reports/
```

## Что изучается в проекте

В лабораторных работах последовательно рассматриваются основные этапы классического машинного обучения:

- загрузка и первичная проверка табличных данных;
- анализ структуры датасета, типов признаков, пропусков и дубликатов;
- исследовательский анализ данных и визуализация распределений;
- построение и интерпретация графиков;
- подготовка признаков для обучения моделей;
- разделение данных на обучающую и тестовую выборки;
- стандартизация числовых признаков;
- обучение моделей регрессии;
- оценка качества регрессионных моделей по `MAE`, `MSE`, `RMSE`, `R²`;
- обучение моделей кластеризации;
- подбор числа кластеров с помощью метода локтя и коэффициента силуэта;
- визуализация кластеров с использованием PCA;
- обучение моделей классификации;
- оценка качества классификации по `accuracy`, `precision`, `recall`, `F1`, `ROC-AUC`;
- подбор гиперпараметров с помощью `GridSearchCV`.

## Технологический стек

- Python
- Jupyter Notebook / Google Colab
- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-learn

## Данные

Датасеты не хранятся в репозитории. Это сделано для того, чтобы не добавлять в GitHub учебные материалы, большие файлы или данные с ограничениями на распространение.

Ожидаемая структура данных описана в [`data/README.md`](data/README.md). Перед запуском ноутбуков файлы данных нужно поместить в папку:

```text
data/raw/
```

## Запуск проекта локально

1. Склонировать репозиторий:

```bash
git clone https://github.com/<your-username>/classic-ml-labs.git
cd classic-ml-labs
```

2. Создать виртуальное окружение:

```bash
python -m venv .venv
```

3. Активировать окружение.

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

4. Установить зависимости:

```bash
pip install -r requirements.txt
```

5. Запустить Jupyter Notebook:

```bash
jupyter notebook
```

6. Открыть нужную лабораторную работу из папки `labs/`.

## Навигация по лабораторным

- [`labs/01-data-preprocessing`](labs/01-data-preprocessing) — первичная обработка данных о зарплатах специалистов в сфере Data Science.
- [`labs/02-eda-and-visualization`](labs/02-eda-and-visualization) — анализ поездок, визуализация распределений и связей между признаками.
- [`labs/03-regression`](labs/03-regression) — построение и сравнение регрессионных моделей.
- [`labs/04-clustering`](labs/04-clustering) — кластеризация синтетических и прикладных данных.
- [`labs/05-classification`](labs/05-classification) — классификация мошеннических транзакций и сравнение моделей.

## Формат лабораторных работ

Каждая лабораторная папка содержит:

```text
README.md
*.ipynb
```

`README.md` объясняет назначение работы и используемые методы, а `.ipynb` содержит код, расчёты, графики и текстовые выводы.
