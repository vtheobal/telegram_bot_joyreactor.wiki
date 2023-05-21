# В чём особенность бота

- Бот максимально гибки - вы можете развернуть его в терминале на любой платформе (я тестировал на raspberry pi 4, linux, windows и всё работает корректно)

- На одном боте можно развернуть любое количество пользователей и у каждого будет своя библиотека тегов/авторов. Ваш контент не будет пересекать с контент других пользователей бота.

- Работа с библиотекой тегов/авторов осуществляется через телеграмм. Вы в любой момент можете добавить или убрать тег/автора прям в чате с ботом.

- Бот умеет работать с контентом, заблокированным на территории РФ. 


# Как запустить бота у меня на компьютере / сервере

Для того чтобы развернуть бота
Вам понадобится репозиторий проекта, терминал и следующие библиотеки:
- requests
- BeautifulSoup4
- pyTelegramBotAPI
- cfscrape

```bash
pip install requests BeautifulSoup4 pyTelegramBotAPI cfscrape
```

Также вам необходимо отредактировать config файл, а конкретнее telegram token.

После того как установите библиотеки и отредактирует config - нужно запустить бота командой ниже из директории, в которой расположен бот.
```bash
while true; do python3 main.py; done
```

- Если вы хотите чтобы бот на вашем сервере тоже работал с заблокированным контентом на территории РФ, вам нужно развернуть vpn на сервере (можно использовать любой, я использую openVPN)

# Команды для бота

Для взаимодействия используются следующие команды:

### `/start`
Первая команда боту

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/start.gif" width=30% height=30%>

-----

### `/help`
Разворачивает панельку с кнопка (опционально).

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/help.gif" width=30% height=30%>

-----

### `/list`
Выводит список ваших тегов/авторов, по которым бот мониторит посты.

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/list.gif" width=30% height=30%>

-----

### `/add`
Добавляет новый тег/автора в вашу библиотеку тегов/авторов.

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/add.gif" width=30% height=30%>

-----

### `/remove`
Удаляет тег/автора из вашей библиотеки.

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/remove.gif" width=30% height=30%>

-----

### `/random_post`
Выгружает рандомный пост по тегу/автору, который вы ему пришлёте в ответном сообщении.

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/random_post.gif" width=30% height=30%>

-----

### `/one_post`
Выгружает конкретный пост по тегу/автору, который вы ему пришлёте в ответном сообщении.

<img src="https://github.com/vtheobal/telegram_bot_joyreactor/blob/main/wiki/one_post.gif" width=30% height=30%>

-----

### `/go`
Команда для запуска бота в случае перезагрузке сервера. Как правило - бот начинает свою работу после команды /start.

-----

## P.s. 

Кривой html код joyreactor'а в купе с отсутствуем api вынуждает сильно изголяться в работе с ботом, поэтому иногда могут появляться баги в виде не выгрузки единичных постов (как правило это касается gif анимаций, с рисками таких проблем замечено не было).











