# Как опубликовать сайт на GitHub Pages (бесплатно, без командной строки)

1. Зарегистрируйтесь на github.com (если нет аккаунта) и нажмите **New repository**. Название, например, `edu-cloud`. Тип **Public**. Нажмите **Create repository**.
2. На странице репозитория нажмите **uploading an existing file** (или Add file → Upload files).
3. Перетащите в окно содержимое папки `site`: файл `index.html`, папки `img` и `materials`, файл `.nojekyll`. Нажмите **Commit changes**.
   Файл `.nojekyll` на Mac скрыт: в Finder нажмите Cmd+Shift+. (точка), чтобы показать скрытые файлы. Если он не загрузился, ничего страшного, сайт работает и без него.
4. Откройте **Settings → Pages**. В разделе Build and deployment выберите Source: **Deploy from a branch**, Branch: **main**, папка **/ (root)**, нажмите **Save**.
5. Через 1–2 минуты сверху появится адрес вида `https://ваш-логин.github.io/edu-cloud/`. Это ссылка для студентов.

Обновление: загрузите изменённые файлы тем же способом, сайт обновится сам.
Не загружайте в репозиторий `token.json`, `client_secret.json`, `platform.db` и токен бота.
