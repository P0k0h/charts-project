# Визиты и регистрации

Проект про визиты, регистрации и рекламу с марта по август 2023 года.

- [`ads.csv`](ads.csv) -исходная таблица с расходами и названиями рекламных кампаний. Взяли её из [материалов задания](https://drive.google.com/file/d/12vCtGhJlcK_CBcs8ES3BfEPbk6OJ45Qj/view).
- [`charts_project.ipynb`](charts_project.ipynb) - ноутбук с расчётами. Он загружает [визиты](https://data-charts-api.hexlet.app/visits?begin=2023-03-01&end=2023-09-01) и [регистрации](https://data-charts-api.hexlet.app/registrations?begin=2023-03-01&end=2023-09-01) из API Hexlet, убирает ботов и повторные визиты, считает конверсию и строит графики.
- [`conversion.json`](conversion.json) - визиты, регистрации и конверсия по дням и платформам.
- [`ads.json`](ads.json) -визиты, регистрации и расходы на рекламу по дням.
- [`charts/`](charts/) - девять графиков, которые сохраняет ноутбук.

Открой `charts_project.ipynb` в Google Colab [мой Colab](https://colab.research.google.com/drive/1v87Xavg4rmfBNNINDwOT50vho2kTuxqV)  и нажми «Выполнить все». Ноутбук попробует скачать `ads.csv` сам. Если скачивание не сработает, загрузи файл через панель «Файлы» слева.
