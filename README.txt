Zhenya Games — публикация сайта

Загружай в Cloudflare Pages только содержимое папки cloudflare-pages.
В этой папке есть index.html, style.css и assets/ChickenGunLogo.png.
Установщики лежат отдельно в папке downloads и не входят в Pages-деплой.

Причина: Pages ограничивает размер одного статического файла 25 MiB.
Оба установщика Zhenya Gun и ZIP-архив крупнее этого ограничения. Для скачивания их
нужно разместить в отдельном хранилище и заменить надписи «Скоро» ссылками.

Публикация через Cloudflare Dashboard:
1. Открой Workers & Pages → Create application → Get started → Drag and drop.
2. Создай проект, например zhenya-games.
3. Перетащи папку cloudflare-pages и выбери Deploy site.
4. После публикации Pages покажет адрес вида zhenya-games.pages.dev.
5. В проекте открой Custom domains → Set up a custom domain и введи zhenyagames.com.
   Для корневого домена Cloudflare просит добавить домен в аккаунт и настроить nameservers.

Не передавай никому пароль или API token. Для ссылки на установщики потребуется
настроить отдельное файловое хранилище (например, Cloudflare R2) и его адрес.

