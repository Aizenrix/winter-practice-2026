# День 3 · Пара 3 · От комментария до заявки

**Учебная практика РПО, 4 курс · 16 декабря 2026 г.**

## Пост и автоматизация

Опубликован учебный [пост «Как начать изучать backend»](https://www.instagram.com/p/DhBRx13vRI9/) с призывом написать **ГАЙД**. Поле для комментария доступно. [Снимок поста](screens/13-instagram-post.jpg).

В ManyChat настроено правило **IG · Backend Guide · Reel 01** и подтверждён статус **LIVE**. Триггер привязан к этой публикации и проверяет ключевое слово **ГАЙД** в первом комментарии. Для комментария «Спасибо» и для «ГАЙД» под другим постом срабатывание не ожидается. ManyChat запросил несколько разных формулировок публичного ответа. Все три предлагают проверить Direct. Личное сообщение настроено как **As private reply**. [Схема ManyChat](screens/14-manychat-flow-live.jpg) · [Тексты и конфигурация](post-and-automation.md).

В Preview проверены текст и кнопка «Получить материал». Нажатие из Preview открыло чек-лист с четырьмя UTM. Публичный ответ и доставка кнопки в Instagram Direct ожидают первого комментария с отдельного тестового аккаунта. [Снимок Preview](screens/15-manychat-preview.jpg).

## Опубликованный маршрут

В текущий сайт добавлены `guide.html` и `guide.js`. В обеих строках Google Tag указан ID `G-5LLB3RGRD0`. Production имеет статус Ready для коммита [34b1af5 · Add backend guide](https://github.com/Aizenrix/ga4-analytics-lab/commit/34b1af5). [Снимок деплоя](screens/01-vercel-ready.jpg) · [Чек-лист на сайте](screens/02-guide-production.jpg).

Открыл [материал с четырьмя UTM](https://ga4-analytics-lab-nine.vercel.app/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01), нажал «Перейти к заявке», выбрал Backend и отправил одну учебную заявку в авторизованной сессии владельца. Адрес [формы](https://ga4-analytics-lab-nine.vercel.app/contacts.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01) сохранил все четыре параметра.

| Метка | Материал | Форма | Реестр leads |
|---|---|---|---|
| `utm_source` | `instagram` | `instagram` | `instagram` |
| `utm_medium` | `social` | `social` | `social` |
| `utm_campaign` | `backend_guide` | `backend_guide` | `backend_guide` |
| `utm_content` | `reel01` | `reel01` в URL, скрытого поля нет | Поле отсутствует в схеме |

Связал [сообщение формы](screens/03-form-submitted.jpg) и строку реестра по номеру `REQ-4ACFB285-6DF0-4765-8B16-538F91BD2126`. Запись от **21:21:43 МСК** имеет направление `backend` и статус `new`. Отсутствие `utm_content` в реестре объясняется схемой приёмника. До адреса формы метка дошла.

## Контроль без кампании

Повторил маршрут по [материалу без utm_campaign](https://ga4-analytics-lab-nine.vercel.app/guide.html?utm_source=instagram&utm_medium=social&utm_content=reel01). В [адресе формы](https://ga4-analytics-lab-nine.vercel.app/contacts.html?utm_source=instagram&utm_medium=social&utm_content=reel01) сохранились `instagram`, `social` и `reel01`. Кампания отсутствовала уже на входе. Обработчик формы подставил `not_set` в скрытое поле. В строке `REQ-EEDEDFD1-BA2F-410A-A54E-C4C517350915` от **21:21:50 МСК** реестр подтвердил `instagram / social / not_set`, `backend` и `new`. [Форма после контрольной отправки](screens/04-control-submitted.jpg) · [Две обезличенные строки](screens/05-sheets-attribution.jpg).

## Подтверждение в GA4

- [Страницы Realtime](screens/06-ga4-pages.jpg) показали по два просмотра `/guide.html` и `/contacts.html`.
- В `page_view` сравнил [два значения page_location](screens/10-ga4-page-location.jpg). В первом URL есть `backend_guide`, во втором нет кампании, при этом `reel01` есть в обоих.
- В Realtime раскрыты параметры `cta_click` [button_name=guide_to_form](screens/08-ga4-cta.jpg) и [page_section=backend_guide](screens/09-ga4-page-section.jpg). В `generate_lead` подтверждён [lead_source=contact_form](screens/07-ga4-generate-lead.jpg). Отдельно подтвердил [подключение потока в Tag Assistant](screens/11-tag-assistant-connected.jpg) и [параметры CTA в его уровне данных](screens/12-tag-assistant-cta.jpg). На момент проверки DebugView не предоставил устройство для раскрытия отдельных событий. Значения page_location и параметры CTA подтверждены в Realtime.
- `generate_lead` подтверждает попытку отправки. Фактические записи подтверждены по двум отдельным `request_id` в Sheets. Сессионная атрибуция Traffic acquisition отдельно не сверялась.
