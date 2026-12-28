# Машинное обучение · МАИ · 2026

**Рамалданов Рустамхан Ражудинович** · М8О-103СВ-26

| Работа | Метод | Результат | Условие зачёта |
|---|---|---|---|
| [1. Качество вина](lab1/lab1.ipynb) | CatBoost + ExtraTrees | R² **0,43716** · MAE 0,50328 | R² ≥ 0,40 |
| [2. Премиальное вино](lab2/lab2.ipynb) | CatBoost, порог 0,23822 | F1 **0,59211** · PR-AUC 0,59694 | F1 ≥ 0,55 |
| [3. Клиенты оптовика](lab3/lab3.ipynb) | log1p, стандартизация, K-средних | ARI **0,5135** · группы 252 и 188 | ARI ≥ 0,30 · минимум 20 клиентов |
| [4. Устойчивость электросети](lab4/lab4.ipynb) | Ручная байесовская сеть, BDeu | Balanced accuracy **0,78229** · log-loss 0,50505 | Balanced accuracy > 0,50 |

Для первой и второй работ указаны результаты на едином тесте после удаления дубликатов. В третьей работе Channel используется только для внешней проверки. В четвёртой работе сравнение проводится на отложенных 20% сценариев с прогнозом «всегда unstable».

## Запуск

Все ноутбуки сохранены с выводами. Проверено на Python 3.12.13. Из корня репозитория в новом окружении можно выполнить

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

У каждой работы есть отдельный файл зависимостей. Для запуска одной работы достаточно установить её зависимости, например `python -m pip install -r lab2/requirements.txt`. В Jupyter выберите ядро этого окружения и выполните **Restart Kernel and Run All Cells**.

* Работы 1–3 загружают архивы UCI через интернет. В [скрипте курса](tools/baselines.py) можно воспроизвести базовые метрики первых двух работ.
* Для работы 4 файл [electrical_grid_stability.csv](lab4/electrical_grid_stability.csv) из [архива Kaggle](https://www.kaggle.com/datasets/avikdas567/electrical-grid-stability-and-control-simulation) включён в репозиторий. 10 000 сценариев, 14 полей, цель `stabf`. Поле `stab` исключено, поскольку его знак раскрывает метку. Первоисточник — V. Arzamasov, [Electrical Grid Stability Simulated Data](https://doi.org/10.24432/C5PG66), 2018, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Правила сдачи и оценки](COURSE.md) · [Исходные задания и шаблоны](https://github.com/MikameO/mai-ml-labs-2026)
