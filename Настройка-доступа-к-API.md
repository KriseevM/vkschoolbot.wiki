Советую ознакомиться с [информацией об API](https://github.com/KriseevM/vkschoolbot/wiki/API-%D0%B1%D0%BE%D1%82%D0%B0), если вы ещё этого не сделали

Настройку доступа к API можно  разделить на 2 шага:
1. [Настройка базы данных для авторизации](#Настройка-базы-данных-для-авторизации)
2. [Изменение файла api/APIInternalInfo.php](#изменение-файла-apiapiinternalinfophp)

# Настройка базы данных для авторизации

Для работы авторизации API можно создать отдельную базу данных, названную, например, `bot_auth` (это название по умолчанию в скрипте api/APIInternalInfo.php). В ней нужно создать две таблицы. Первая должна называться `UserData` и содержать следующие столбцы:
* user VARCHAR(50) NOT NULL PRIMARY KEY
* pass TEXT NOT NULL

Можно воспользоваться готовым запросом:

    CREATE TABLE UserData (user VARCHAR(50) NOT NULL PRIMARY KEY, pass TEXT NOT NULL);

Вторая таблица должна называться `PassKeys` и содержать столбцы:
* passkey CHAR(64) NOT NULL
* user VARCHAR(50) NOT NULL 
* ip VARCHAR(45) NOT NULL
* expiration_time INT(10) UNSIGNED NOT NULL
* FOREIGN KEY (user) REFERENCES UserData(user) ON DELETE CASCADE ON UPDATE CASCADE

Готовый запрос:

    create table PassKeys (passkey char(64) not null, user varchar(50) not null, ip varchar(45) not null, expiration_time int(10) not null, FOREIGN KEY (user) REFERENCES UserData(user) on delete cascade on update cascade);

# Изменение файла api/APIInternalInfo.php

Осталось внести изменения в скрипт api/APIInternalInfo.php, указав там значения для доступа к базе данных. Это можно сделать аналогично тому, как это было сделано в конце соответствующей [секции](https://github.com/KriseevM/vkschoolbot/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BF%D0%B5%D1%80%D0%B2%D0%B8%D1%87%D0%BD%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B1%D0%BE%D1%82%D0%B0#%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B1%D0%B0%D0%B7%D1%8B-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85) статьи об установке бота. Если вы назвали таблицы по-другому, то измените соответствующие имена в этом же файле.

### Готово! Теперь у вас есть работающий API. Вы можете воспользоваться [этим клиентом](https://github.com/KriseevM/vkschoolbot_client)