# РПО · 4 курс · День 01 · Пара 02 · UTM-метки

- [Ссылка Telegram](https://example.com/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post)
- [Ссылка VK](https://example.com/?utm_source=vk&utm_medium=social&utm_campaign=winter_post)

В [fixed.csv](fixed.csv) исправлены шесть приглашений. A — приведён к нижнему регистру источник. B — исправлена опечатка в ключе. C — метки перенесены из фрагмента в строку запроса. D — восстановлен разделитель `&`. E — исправлено имя кампании. F — удалён повторный `utm_source`.

1. На учебном стенде открыл исправленную ссылку A и перешёл на `/programma.html`. В адресе программы меток уже нет, а в записи сохранились `telegram / social / winter_post`. Стенд прочитал их при входе и восстановил из памяти вкладки в скрытые поля. [Сохранённый источник](source.png)
2. В отдельной попытке заменил `utm_source` на `utm_sorce` в приглашении VK. Стенд сохранил `(not set) / social / winter_post`. [Потерянный источник](missing.png)
3. Повторил маршрут по исправленной ссылке VK. В реестре появилось `vk / social / winter_post`. [Повторная проверка](vk-fixed.png)
