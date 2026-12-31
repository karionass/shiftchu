# ShiftChu: как выложить в интернет (PythonAnywhere, бесплатно)

1. Зарегистрируйтесь на pythonanywhere.com. Адрес сайта будет `ЛОГИН.pythonanywhere.com`.
2. **Files**: загрузите `shiftchu_ready.zip`. **Consoles → Bash**:
   `unzip shiftchu_ready.zip && pip3 install --user -r shiftchu/requirements.txt`
3. В папке `shiftchu` создайте `.env` по образцу `.env.example`.
4. **Web → Add a new web app → Manual configuration** (самый новый Python; `pip3` берите той же версии, например `pip3.13`).
5. В WSGI-файле замените всё на:
   ```python
   import sys
   sys.path.insert(0, '/home/ЛОГИН/shiftchu')
   from app import app as application
   from werkzeug.middleware.proxy_fix import ProxyFix
   application.wsgi_app = ProxyFix(application.wsgi_app, x_proto=1, x_host=1)
   ```
6. Google Cloud Console → Credentials → ваш OAuth client → Authorized redirect URIs:
   `https://ЛОГИН.pythonanywhere.com/authorize`
7. **Web**: включите Force HTTPS и нажмите **Reload**.

## Чтобы сайт не выключился
Раз в месяц заходите в **Web** и нажимайте кнопку продления. Поставьте напоминание.

## Как пользоваться
- Один человек входит первым и приглашает остальных по email (Gmail).
- «Расписание по очереди» составляет дежурства; даты можно перетаскивать в календаре.
- «Сделано» спросит комментарий, например «тефтели».
