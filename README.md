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
- `icon-3d.png`, `shots/` — иконка и скриншоты для страницы `garage-3d.html` (`shots/screen_01_garage.jpg` … `screen_06_topics.jpg` — чистые экраны приложения; `shots/01_garage_3d.png` — промо-картинка для `og:image`);
- `index.html` — главная: описание приложения, возможности, приватность, поддержка;
- `privacy.html` — политика конфиденциальности (для карточки RuStore);
- `style.css` — общие стили (тёмная тема, адаптив под телефон/ПК, печать);
- `icon.png` — иконка 512×512 для сайта и `og:image`.

## Адреса страниц

- Сайт «АвоФиндер»: https://avofinder.github.io/avofinder-site/ (`index.html`)
- «АвоФиндер Гараж 3D»: https://avofinder.github.io/avofinder-site/garage-3d.html
- Политика «АвоФиндер Гараж 3D»: https://avofinder.github.io/avofinder-site/privacy-3d.html

## Как обновить сайт

1. Отредактировать файлы в этой папке.
2. Запустить из `D:\AVo_Flutter`:

   ```powershell
   .\обновить_сайт.ps1 "Что изменилось"
   ```

   Скрипт сам закоммитит изменения и отправит их в GitHub, используя токен из
   `D:\AVo_Flutter\github_token.txt` (в репозиторий токен не попадает; срок
   действия — до 14.01.2027, при необходимости его можно отозвать в GitHub:
   Settings → Developer settings → Personal access tokens).
3. Через 1–2 минуты изменения появятся на https://avofinder.github.io/avofinder-site/
   (статус сборки — вкладка **Actions** в репозитории).

## После публикации приложения в RuStore

Пока приложение не опубликовано, на главной стоит неактивная плашка
«Скоро в RuStore». После публикации замените её в `site/index.html` на ссылку
`https://www.rustore.ru/catalog/app/org.pawel.avofinder` (образец — в
комментарии рядом в коде) и обновите сайт скриптом `обновить_сайт.ps1`.
