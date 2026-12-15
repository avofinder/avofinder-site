# Сайт «АвоФиндер»

Простые статические страницы без сборки, скриптов и внешних ресурсов.

## Опубликовано

- Сайт: **https://avofinder.github.io/avofinder-site/**
- Политика конфиденциальности: **https://avofinder.github.io/avofinder-site/privacy.html**
- Репозиторий: **https://github.com/avofinder/avofinder-site** (публичный, ветка `main`, GitHub Pages из корня)

Эта ссылка на политику указана в `lib/data/app_info.dart` (`kPrivacyPolicyUrl`)
и её нужно указать в карточке приложения в RuStore.

## Файлы

- `index.html` — главная: описание приложения, возможности, приватность, поддержка;
- `privacy.html` — политика конфиденциальности (для карточки RuStore);
- `style.css` — общие стили (тёмная тема, адаптив под телефон/ПК, печать);
- `icon.png` — иконка 512×512 для сайта и `og:image`.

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

В `index.html` кнопка «Скачать в RuStore» ведёт на
`https://www.rustore.ru/catalog/app/org.pawel.avofinder` — проверьте, что
ссылка открывает карточку приложения; при необходимости поправьте `href`.
