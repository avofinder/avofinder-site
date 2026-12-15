# Сайт «АвоФиндер»

Простые статические страницы без сборки, скриптов и внешних ресурсов:

- `index.html` — главная: описание приложения, возможности, приватность, поддержка;
- `privacy.html` — политика конфиденциальности (для карточки RuStore);
- `style.css` — общие стили (тёмная тема, адаптив под телефон/ПК, печать);
- `icon.png` — иконка 512×512 для сайта и `og:image`.

## Как опубликовать (GitHub Pages)

1. Создайте на GitHub публичный репозиторий, например `avofinder-site`.
2. Загрузите в корень репозитория файлы из этой папки: `index.html`, `privacy.html`, `style.css`, `icon.png`.
3. В репозитории: **Settings → Pages → Build and deployment → Deploy from a branch**, ветка `main`, папка `/ (root)` → Save.
4. Через 1–2 минуты сайт будет доступен по адресу
   `https://<ваш-логин>.github.io/avofinder-site/`,
   а политика — `https://<ваш-логин>.github.io/avofinder-site/privacy.html`.
5. Проверьте ссылку в режиме инкогнито (без входа в GitHub) — страница должна открываться.
6. Впишите URL политики в `lib/data/app_info.dart` (`kPrivacyPolicyUrl`) и в карточку RuStore.

## Другой хостинг

Подойдёт любой статический хостинг (GitHub Pages, Cloudflare Pages, Netlify, обычный сайт): достаточно загрузить четыре файла из этой папки.

## После публикации приложения в RuStore

В `index.html` кнопка «Скачать в RuStore» ведёт на
`https://www.rustore.ru/catalog/app/org.pawel.avofinder` — проверьте, что ссылка открывает карточку приложения; при необходимости поправьте `href`.
