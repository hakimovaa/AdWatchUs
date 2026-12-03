# AdWatchUs

Локальный контур для хакатона: публичные ленты и Telegram-бот, шесть фильтров на карточке, досье с хешем текста. Как это работает и что именно пишется на диск, разобрано в [RESEARCH.md](RESEARCH.md).

Экран инспектора — `frontend/index.html`. Презентация — `frontend/pptx.html`. Оба файла отдаёт FastAPI, они не связаны друг с другом.

## Запуск не нужен

Репозиторий на GitHub — это сдача кода, не запуск продукта. Для загрузки не нужно:

- нажимать Launch, Deploy или Publish;
- включать GitHub Pages, Actions или любой хостинг;
- собирать Docker: `docker-compose.yml` пустой, им проект не стартует;
- ставить сервер, домен и базу;
- вписывать ключи OpenAI, OpenRouter или Telegram, чтобы репозиторий просто появился.

Часовой патруль на машине жюри сам не начнётся. Ему нужен запущенный процесс, а для сдачи кода этот процесс не требуется. Ключ чат-модели для патруля тоже не требуется: обход идёт с `use_llm=False`, цитаты ищутся локально.

Пустые файлы `frontend/app.py` и `docker-compose.yml` запускать не нужно. Streamlit в `requirements.txt` есть, рабочего экрана на нём нет.

## Если открыть у себя

Это необязательный шаг. Нужен Python 3.12.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Дальше в браузере:

- экран инспектора: http://127.0.0.1:8000/
- презентация: http://127.0.0.1:8000/assets/pptx.html

Файл `.env` программа читает сама, если он лежит рядом. Без него патруль, правила и очередь работают. Без него не работают бот, живой Telegram-клиент и чат-модель. PaddleOCR, Playwright и Telethon тоже необязательны: нет библиотеки — шаг пропускается, карточка всё равно собирается. Локальный Tesseract и whisper.cpp используются, если они уже стоят на машине.

Второй процесс на порту 8000 поднимать не нужно.

## Что не класть в git

Уже закрыто `.gitignore`:

- `.env` — токен бота и ключи;
- `data/citizen/`, `data/uploads/`, `data/media/` — фото людей, загрузки, кадры;
- `tools/` — модели Whisper, tessdata и архивы;
- `__pycache__/`, `.venv/`.

`data/ad_queue.json` в игнор не входит. Это рабочая очередь с текстами публичных объявлений и метаданными жалоб. Перед публичным репозиторием посмотрите, нужен ли этот файл жюри. `data/inspectors.json` сейчас содержит одну тестовую учётку без пароля.

## Как загрузить на GitHub

Репозиторий ещё без коммитов, ветка `master`. На сайте GitHub создайте пустой репозиторий: без README, без .gitignore и без лицензии. Иначе первая отправка столкнётся с чужим первым коммитом.

В PowerShell из папки проекта:

```powershell
git status
git add .gitignore README.md RESEARCH.md requirements.txt backend frontend ml data docker-compose.yml
git status
```

Во втором `git status` не должно быть `.env`, `data/citizen`, `data/uploads` и `tools`. Если они появились в списке, не продолжайте, пока не уберёте их из индекса.

```powershell
git commit -m "Add the AdWatchUs inspector, patrol and dossier."
git branch -M main
git remote add origin https://github.com/ВАШ_АККАУНТ/ИМЯ_РЕПОЗИТОРИЯ.git
git push -u origin main
```

После этого на GitHub лежит код. Кнопку запуска нажимать не нужно. Жюри открывает файлы в репозитории. Кто захочет увидеть экран, запускает uvicorn локально, как в разделе выше.
