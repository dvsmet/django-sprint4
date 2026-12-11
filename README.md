# Блогикум. Спринт 6 «Формы в Django»

Учебный блог на Django с профилями пользователей, публикациями с изображениями и комментариями.

## Запуск в Windows

Установите Python 3.12. Откройте PowerShell в корне репозитория и выполните команды.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe blogicum/manage.py migrate
.\.venv\Scripts\python.exe blogicum/manage.py loaddata db.json
.\.venv\Scripts\python.exe blogicum/manage.py runserver
```

Откройте [127.0.0.1:8000](http://127.0.0.1:8000/). Команда `loaddata` загружает учебные публикации. Для запуска с пустой базой её можно пропустить.

## Тесты

```powershell
.\.venv\Scripts\python.exe -m pytest
```