# День 2 · Пара 1 · Что фиксирует форма

**Учебная практика РПО, 4 курс**

Проверил сайт на [Production](https://ga4-analytics-lab-nine.vercel.app/) на версии [2f55426](https://github.com/Aizenrix/ga4-analytics-lab/commit/2f554265f5838cd79aea1a2edcf90533b81c8c47). В Tag Assistant подключился поток GA4 Lab, `G-5LLB3RGRD0`. В Enhanced Measurement включены прокрутки, исходящие клики, скачивание файлов и взаимодействия с формами. На About наблюдалась прокрутка, в сводке GA4 появилось событие `scroll`.

## Журнал пяти действий

| Действие | Ожидаемое событие | Фактический результат | Параметры |
|---|---|---|---|
| Открыть GitHub | `click` | Открылась вкладка GitHub. `click` появился в GA4 Realtime. | Ссылка ведёт на `https://github.com/`. Значение `link_url` отдельно не раскрывалось. |
| Скачать материал | `file_download` | Браузер зафиксировал скачивание PDF. `file_download` появился в Realtime. | Проверен путь `assets/analytics-guide.pdf`. Параметр имени файла в GA4 отдельно не раскрывался. |
| Нажать «Посмотреть программу» | `cta_click` | Программа раскрылась. Имя события и значения параметров подтверждены в Tag Assistant и GA4 Realtime. | `button_name=program`, `page_section=hero`. |
| Отправить пустую форму | Без `generate_lead` | Браузер заблокировал отправку по обязательным полям. Обработчик успешной проверки не выполнился. | — |
| Отправить заполненную форму | `generate_lead` | Форма вывела «Учебная форма проверена. Данные не отправлены.». Событие получено в GA4, параметры отражены в Tag Assistant. | `lead_source=contact_form`. Имя и email отсутствуют в объекте пользовательского события. |

В отчёте Realtime после двух серий отладки появилось по **2 события** `cta_click` и `generate_lead`. Автоматические `form_start` и `form_submit` в проверенной сводке не наблюдались. В этой версии формы `generate_lead` означает прохождение проверки полей. `preventDefault()` останавливает POST, поэтому событие само по себе не подтверждает сохранение заявки.

Специальные параметры `Button name` (`button_name`) и `Page section` (`page_section`) зарегистрированы с областью «Событие». В списке недавних событий администратора `generate_lead` ещё не отображался на момент проверки. Получение подтверждено в Realtime. В DebugView отображалось отладочное устройство Apple, значения параметров подтверждены через Tag Assistant и карточки Realtime.

## Снимки

- [Настройки Enhanced Measurement](screens/05-enhanced-measurement.jpg)
- [Локальная проверка кнопки](screens/02-program-open.jpg), [пустой формы](screens/03-empty-form.jpg) и [результата полной формы](screens/04-validated-form.jpg)
- [cta_click в Tag Assistant](screens/07-cta-click-tag-assistant.jpg)
- [generate_lead: contact_form в GA4](screens/11-generate-lead-ga4.jpg)
- [cta_click: program в GA4](screens/13-cta-ga4-program.jpg) и [hero в GA4](screens/14-cta-ga4-hero.jpg)
- [Специальные определения](screens/09-custom-dimensions.jpg) и [устройство DebugView](screens/10-debugview.jpg)
