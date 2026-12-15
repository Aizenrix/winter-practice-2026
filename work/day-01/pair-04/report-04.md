# РПО · 4 курс · День 01 · Пара 04 · Публикация и проверка сайта

Создана отдельная [копия GA4 Lab](https://github.com/Aizenrix/ga4-analytics-lab) из шаблона преподавателя. Исходная версия первого дня сохранена отдельно в истории проекта. Все три страницы доступны при локальном запуске.

| Страница | Путь | Результат |
|---|---|---|
| Home | `/index.html` | Страница открылась по учебному URL с UTM, доступны ссылки About и Contacts. [Снимок](screens/local-home.jpg) |
| About | `/about.html` | Переход с Home выполнен. [Снимок](screens/local-about.jpg) |
| Contacts | `/contacts.html` | Страница с формой открылась из меню. [Снимок](screens/local-contacts.jpg) |

Vercel открыл страницу входа. Production URL и ссылки Telegram/VK на опубликованный домен пока отсутствуют. На проверенной локальной версии Google Tag не установлен. Сбор `page_view` и число пользователей в Realtime не проверены.

Для полной проверки понадобятся снимки `01-vercel-deployment.png`, `02-site-production.png`, `03-ga4-stream.png`, `04-google-tag-code.png`, `05-ga4-realtime-user.png` и `06-ga4-page-view.png`. Приложены снимки локальной навигации и [подготовленных настроек Winter Post](screens/ga4-settings-draft.jpg).
