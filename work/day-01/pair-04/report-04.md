# РПО · 4 курс · День 01 · Пара 04 · Публикация и проверка сайта

Сайт опубликован на Vercel из ветки `main` в отдельном [репозитории GA4 Lab](https://github.com/Aizenrix/ga4-analytics-lab). На [Production](https://ga4-analytics-lab-nine.vercel.app/) проверен коммит `2f55426`, статус `Ready`. В каждом из трёх HTML-файлов установлен один Google Tag `G-5LLB3RGRD0`. Этот же ID указан в потоке GA4 Lab ресурса Winter Post.

- [Вход Telegram](https://ga4-analytics-lab-nine.vercel.app/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post)
- [Вход VK](https://ga4-analytics-lab-nine.vercel.app/?utm_source=vk&utm_medium=social&utm_campaign=winter_post)

| Страница | Путь | Результат на отладочном маршруте |
|---|---|---|
| Home | `/` (`index.html`) | Google Tag установлен. Realtime показал 3 просмотра. |
| About | `/about.html` | Google Tag установлен. Realtime показал 1 просмотр. |
| Contacts | `/contacts.html` | Google Tag установлен. Realtime показал 2 просмотра. |

Проверка началась в ночь с 15 на 16 декабря 2026 года по московскому времени. В итоговом окне за 30 минут GA4 показала **1 активного пользователя и 6 просмотров**. Повторные и отладочные визиты входят в это окно. Тег проверялся в Tag Assistant, приём просмотров — в отчётах реального времени. Источник последующих открытий страниц по этим агрегатам не определялся.

1. [Vercel Production, Ready, ветка, коммит и домен](screens/01-vercel-deployment.png)
2. [Опубликованная страница сайта](screens/02-site-production.png)
3. [Новый URL потока и Measurement ID](screens/03-ga4-stream.png)
4. [Google Tag в head файла index.html](screens/04-google-tag-code.png)
5. [Активный пользователь в Realtime](screens/05-ga4-realtime-user.png)
6. [Пути страниц и просмотры в Realtime](screens/06-ga4-page-view.png)
