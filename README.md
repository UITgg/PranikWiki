# Вики PranikSL

Страницы находятся в папке `docs/`. Меню задаётся в `zensical.toml`.

## Редактирование

В GitHub откройте **Settings → Collaborators → Add people** и пригласите редакторов по их GitHub-логинам. На странице вики кнопка с карандашом открывает Markdown-файл в ветке `zensical`. Можно сохранить изменение в `zensical` или отправить pull request с целью `zensical`. После обновления ветки GitHub Actions пересобирает и публикует сайт.

## Публикация

В GitHub откройте **Settings → Pages** и выберите **GitHub Actions** в качестве источника публикации. Вики использует адрес [ui2506.github.io/PranikGitBook](https://ui2506.github.io/PranikGitBook/).

Для собственного адреса укажите поддомен в **Settings → Pages → Custom domain**. У DNS-провайдера создайте для него запись `CNAME` на `ui2506.github.io.`. Укажите новый адрес в `site_url` файла `zensical.toml`, а после проверки DNS включите **Enforce HTTPS**.

## Локальный предпросмотр

В окружении Python 3.11 или новее выполните:

```sh
python -m pip install -r requirements.txt
zensical serve
```
