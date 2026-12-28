# SECOM Fab Quality System (ЛР №18 — Итоговый проект)

Воспроизводимый прототип интеллектуальной системы прогнозирования брака полупроводниковых пластин на основе телеметрии производственных датчиков **UCI SECOM**.

## Архитектура системы
`secom_raw.csv` → разбиение `train / val / test` (60/20/20, без утечек) → `Pipeline` (`SimpleImputer` → `VarianceThreshold` → `StandardScaler` → `SelectKBest` → `RandomForestClassifier`) → подбор бизнес-порога (`Cost = 10·FN + 1·FP`) на валидации → однократная оценка на тесте → объяснимость (`Permutation Importance` + `SHAP`) → класс `SecomDefectDetector` с валидацией ввода и формой `ipywidgets`.

## Ключевые результаты на тестовой выборке (314 партий, 21 брак)
| Вариант | Precision | Recall | F1 | ROC-AUC | PR-AUC | Бизнес-стоимость |
|---|---:|---:|---:|---:|---:|---:|
| Dummy (baseline) | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.0669 | 210 |
| Финальная модель (порог 0.50) | 0.3333 | 0.0476 | 0.0833 | 0.7492 | 0.2220 | 202 |
| **Финальная модель (порог 0.19)** | **0.1119** | **0.7619** | **0.1951** | **0.7492** | **0.2220** | **177 (-15.7%)** |

- Выявлено **16 из 21** бракованных партий, время инференса — **0.14 мс/партию**.
- Пройдены все 10 тестовых сценариев устойчивости (5 обычных, 3 сложных, 2 некорректных — 0 `FAIL`).

## Структура проекта
```text
.
├── lab18_secom_project.ipynb    # Основной воспроизводимый ноутбук (Jupyter / Google Colab)
├── requirements.txt             # Зависимости проекта
├── data/
│   └── secom_raw.csv            # Исходный датасет UCI SECOM (CC BY 4.0)
└── lab18_artifacts/
    ├── models/
    │   ├── secom_defect_detector.joblib   # Сохранённый детектор (Pipeline + порог + SHAP)
    │   └── metadata.json                  # Версии библиотек, SEED, параметры
    ├── figures/                           # 9 графиков в высоком разрешении (150 DPI)
    └── summary_metrics.json               # Сводка всех метрик прогона
```

## Запуск в Google Colab
1. Откройте `lab18_secom_project.ipynb` в Google Colab (или через `https://colab.research.google.com/github/<ЛОГИН>/<РЕПО>/blob/main/lab18_secom_project.ipynb`).
2. При запуске `Runtime → Run all` пакет `shap` установится автоматически; если `secom_raw.csv` ещё не загружен в Colab, появится окно выбора файла — загрузите `data/secom_raw.csv`.
3. В разделе 9 используйте интерактивную форму `ipywidgets` для проверки партий и просмотра топ-5 SHAP-факторов.

## Локальный запуск
```bash
python -m venv .venv
pip install -r requirements.txt
jupyter notebook lab18_secom_project.ipynb
```
