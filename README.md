# Сайт «АвоФиндер»

Простые статические страницы без сборки, скриптов и внешних ресурсов.

## Опубликовано

- Сайт: **https://avofinder.github.io/avofinder-site/**
- Политика конфиденциальности: **https://avofinder.github.io/avofinder-site/privacy.html**
- Репозиторий: **https://github.com/avofinder/avofinder-site** (публичный, ветка `main`, GitHub Pages из корня)

Эта ссылка на политику указана в `lib/data/app_info.dart` (`kPrivacyPolicyUrl`)
и её нужно указать в карточке приложения в RuStore.

## Файлы

- `privacy-3d.html` — политика конфиденциальности «АвоФиндер Гараж 3D»;
- `garage-3d.html` — страница приложения «АвоФиндер Гараж 3D» (3D-гараж, возможности, скриншоты, приватность);
- `icon-3d.png`, `shots/` — иконка и скриншоты для страницы `garage-3d.html` (галерея использует чистые экраны `shots/screen_01_garage.jpg` … `screen_06_topics.jpg`; `shots/01_garage_3d.png` — промо-картинка для `og:image`; старые `shots/hero_start.png`, `shots/02_assistant.png` … `06_topics.png` оставлены для совместимости с ранее закешированным HTML и текущими страницами не используются);
- `index.html` — главная: описание приложения, возможности, приватность, поддержка;
- `privacy.html` — политика конфиденциальности (для карточки RuStore);
- `style.css` — общие стили (тёмная тема, адаптив под телефон/ПК, печать);
- `icon.png` — иконка 512×512 для сайта и `og:image`.

## Адреса страниц

- Сайт «АвоФиндер»: https://avofinder.github.io/avofinder-site/ (`index.html`)
- «АвоФиндер Гараж 3D»: https://avofinder.github.io/avofinder-site/garage-3d.html
- Политика «АвоФиндер Гараж 3D»: https://avofinder.github.io/avofinder-site/privacy-3d.html

## Как обновить сайт

Рабочая копия репозитория — `D:\avofinder-site`. Копия `D:\AVo_Flutter\site` устарела, а скрипт `D:\AVo_Flutter\обновить_сайт.ps1` коммитит и пушит именно её — не запускать его для публикации.

1. Отредактировать файлы в `D:\avofinder-site`.
2. Закоммитить изменения и отправить их в `main` из `D:\avofinder-site`. Токен
   лежит в `D:\AVo_Flutter\github_token.txt` (в репозиторий не попадает; срок
   действия — до 14.01.2027, при необходимости его можно отозвать в GitHub:
   Settings → Developer settings → Personal access tokens):

   ```powershell
   git add -A
   git commit -m "Что изменилось"
   $tok = (Get-Content "D:\AVo_Flutter\github_token.txt" -Raw).Trim()
   $b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("x-access-token:$tok"))
   git -c "http.extraheader=AUTHORIZATION: basic $b64" push origin main
   ```
3. Через 1–2 минуты изменения появятся на https://avofinder.github.io/avofinder-site/
   (статус сборки — вкладка **Actions** в репозитории). Перед публикацией
   учитывать кеш браузера: проверять живые страницы, а при правке CSS менять
   версию `?v=...` в ссылке на `style.css`.
4. Опубликованные файлы не удалять и не переименовывать — на них могут
   ссылаться кеш и старые страницы.

## После публикации приложений в RuStore

- «АвоФиндер Гараж 3D» (`garage-3d.html`): пока стоит неактивная плашка
  «Скоро в RuStore» (`span`); после публикации заменить её на ссылку
  `https://www.rustore.ru/catalog/app/org.pawel.avofinder3d` (образец — в
  комментарии рядом в коде).
- Flutter-«АвоФиндер» (`index.html`): заменить плашку «Скоро в RuStore» на
  ссылку `https://www.rustore.ru/catalog/app/org.pawel.avofinder` (образец —
  в комментарии рядом в коде).
