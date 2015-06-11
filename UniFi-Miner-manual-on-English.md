# UniFi Miner

**Beware, Google Translate here!**

It is a small tool for real-time data obtaining from the UniFi controller in a form suitable for use with Zabbix.
With it, any indicators and settings that are available through the API provided by Ubiquiti can be delivered to Zabbix.

## Tool using

`unifi_miner.pl [-o object] [-i id | -m mac] [-k key] [-l location] [-s site] [-u username] [-p password] [-v controller_ver] [-a action] [-d debug_level] [-n null_replacer] [-c sec]`

where:

`-o` [ _wlan_ ] type of object: _uap_, _wlan_, other;

`-i` the internal object ID;

`-m` object MAC-address ;

`-k` кey of metrics, the value of which must be obtained;

`-l` [ _https://127.0.0.1:8443_ ] Controller Interface location;

`-s` [ _default_ ] site name existing into the UniFi controller;

`-u` [ _stat_ ] username to access the controller via the API;

`-p` [ _stat_ ] the user's password to access the controller;

`-v` [ _v4_ ] controller release: _v2_, _v3_, _v4_;

`-a` [ _count_ ] action performed on metrics that if the list of objects being processed (for example - all UAP): _count_, _sum_;

`-d` [ _0_ ] - debug level: _0..3_;

`-n` JSON:null value replace symbol;

`-c` time to live of cached data.

# Notes and comments on the use of options 

Most parameters are specified in the code, and can be overridden by a simple editing.

UniFi controller to interact with the external software using data interchange format JSON. This should be considered for understanding the principles of UniFi Miner work.

Type of the object is a string and is used in most cases for the selection of JSON objects by key _type_. Thus, for example, when using the _uap_ type _count_ group operation will be applied only to objects containing data of UniFi Access Points. An exception is the type _wlan_, which is processed in a special way for the formation of LLD-response. It is also worth noting that the objects _wlan_ almost always exist on the controller that allows you to use the obtaining LLD-response procedure for debugging purposes.


The internal object ID is generated directly by the controller, and did not seem to relate to any data of the connected device. Find out device-specific ID may be in LLD-response, or the console output at a high level debugging (3).

When using the controller _v4_  rapid way to get the data via the API for objects with MAC-address is available. In this case, specify the object ID is not required.

The metric's key is the name of the key JSON-object. See API output (_https://<unifi:84443>/api/s/default/stat/ device_) or explore the console output at a high level debugging (3) to learn available key names.

Composite keys represent a structure consisting of the name of the embedded object and key. So, for example, a composite key _stat.tx_dropped_, means that the requested key metric _tx_dropped_, located in a nested object _stat_. Also, there is a key _items_num_, which not supported by the controller, and be treated in a special way. It is used to quickly count the number of selected objects, for example - the number of registered UAP.

Despite the fact that using the option `-l` can specify the location of the controller interface other than localhost, in my opinion more productive use UniFi Miner on the same host where UniFi controller placed. 
The benefits of this will occur on systems that serve a large number of equipment units (JSON-response of the controller may be very large) or connected through public or other highly loaded network channels.

Some key values preferably treated on the side of UniFi Miner. In this case, Zabbix can quickly get answers to the questions: 'how many access points within the site in a isolated state'. So, the keys _adopted _ / _ isolated _ / _ is_guest_ / etc are Boolean, the number of objects in a given state, can be obtained by simply summing the values of the keys which represent this state.

В качестве имени пользователя для доступа к контроллеру через API можно использовать аккаунт администратора, создаваемого при первичной настройке контроллера, но необходимо учитывать, что его пароль служит паролем для доступа по протоколу ssh к физическим устройствам UniFi. В связи с этим разумным выглядит использование для доступа чераз API учетных данных дополнительно созданного на контроллере пользователя.

Значения некоторых ключей (например _ng_ast_txto_) могут трактоваться неоднозначно - иногда они равны 0, иногда null. Но null (пустая строка, выводимая в stdout) так же возвращается, если задан ошибочный ключ. В связи с этим элементы данных Zabbix, связанные с такими "нестабильными" ключами, переходят в состояние UNSUPPORTED. Для обхода такой ситуации можно использовать опцию `-n`, с помощью которой заменять null на 0. Но необходимо учитывать, что необдуманное использование данного обходного решения приведет к маскировке реальных проблем и затруднит понимание результатов работы UniFi Miner.

Для ускорения обработки данных, полученных с контроллера, UniFi Miner использует кэширование JSON. При этом также достигается некоторая синхронизация передаваемых Zabbix-серверу значений ключей - например, при достаточном сроке жизни кэша, ответы на последовательные запросы со стороны Zabbix количества клиентов, обслуживаемых точками доступа, будут относиться к одному временному промежутку, а значит их общее количество (сумма), полученное от UniFi Miner совпадет с суммой клиентов, посчитанных на стороне Zabbix. Такое свойство полезно использовать для получения красивых комплексных графиков и составления отчетов.
Значение времени жизни и путь к каталогу, в котором хранятся кэшированные данные, заданы в программном коде и могут быть исправлены. Лучшим местом для хранения кэша, на мой взгляд, является RAM-диск (/run/shm для Linux). В этом случае экземпляр UniFi Miner, запущенный после истечения времени жизни кэша, быстрее обновит его вновь полученными данными. Минимальное время устаревания данных в кэше стоит соотнести с минимальным временем обновления данных в веб-интерфейсе контроллера. Значение параметра равное 0 отключает все процедуры, связанные с кэшированием, а данные запрашиваются напрямую с контроллера.

# Примеры использования UniFi Miner

Получение LLD-ответа для группы объектов по умолчанию 

`./unifi_miner.pl`

Получение LLD-ответа для группы объектов "точка доступа"

`./unifi_miner.pl -o uap`

То же самое, но при работе с контроллером v3, находящимся по адресу https://127.0.0.2:8443

`./unifi_miner.pl -o uap -v v3 -l https://127.0.0.2:8443`

Получение количества UAP, зарегистрированных на контроллере

`./unifi_miner.pl -o uap -k items_num`

Получение количества UAP, находящихся в состоянии _adopted_

`./unifi_miner.pl -o uap -k adopted -a sum`

Получение количества клиентов, обслуживаемых на данный момент всеми UAP

`./unifi_miner.pl -o uap -k num_sta -a sum`

Получение количества клиентов, обслуживаемых на данный момент конкретной UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k guest-num_sta`

Получение значения ключа tx_dropped, находящегося в таблице (вложенном объекте) stat конкретной UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k stat.tx_dropped`

Получение версии прошивки (ПО) конкретной UAP 

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k version`

Получение количества гостевых сетей, обслуживаемых конкретной UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k vap_table.is_guest -a sum`

Получение имен ключей и внутренних идентификаторов точек доступа в файл report.txt

`./unifi_miner.pl -o uap -d 3 > report.txt`

Получение LLD-ответа для группы объектов "точка доступа" напрямую с контроллера (без учета кэша)

`./unifi_miner.pl -o uap -c 0`

Получение количества UAP, зарегистрированных на контроллере с проверкой актуальности кэша (60 сек)

`./unifi_miner.pl -o uap -k items_num -c 60`

Получение самых актуальных данные о количестве клиентов, подключенных на данный момент к UAP с MAC 00:27:22:d8:33:23

`./unifi_miner.pl -o uap -m 00:27:22:d8:33:23 -k guest-num_sta -с 0`

# Подключение UniFi Miner к Zabbix

Самым простым способом взаимодействия UniFi Miner и Zabbix сервера является использование UserParameter в конфигурационном файле zabbix-агента, установленного на сервере, обслуживающем контроллер UniFi. В этом случае наилучшим вариантом видится применение Linux-версии ПО контроллера.

Например, можно поместить в zabbix_agentd.conf строки:
`UserParameter=unifi.discovery[*],/usr/local/bin/zabbix/unifi_miner.pl -o  -u  -p `
`UserParameter=unifi.uap.state[*],/usr/local/bin/zabbix/unifi_miner.pl -o uap -i  -k `
`UserParameter=unifi.site.state[*],/usr/local/bin/zabbix/unifi_miner.pl -o  -k  -a `

Затем, создать на Zabbix-сервере элементы данных со следующими ключами:
_unifi.discovery[uap, {$USERNAME}, {$PASSWORD}]_ - для правила LLD, получающего в ответ перечень UAP's.
_unifi.uap.state[{#ID}, num_sta]_ - для прототипа элемента данных LLD, получающего текущее количество клиентов на заданной UAP 
_unifi.site.state[uap, isolated, count]_ - для количества UAP, находящихся в состоянии _isolated_

Как можно видеть выше, данные учетной записи пользователя, имеющего доступ к API контроллера UniFi, такие как имя пользователя и пароль, можно задать через макросы {$USERNAME} и {$PASSWORD}, которые должны быть заведены в Zabbix-сервере на уровне узла. Если вы не желаете передавать в запросе, передающимся по сети в виде простого текста, эти секретные сведения, необходимо соответствующим образом изменить как _UserParameter_, так и ключ элемента данных Zabbix - убрать все упоминания об опциях `-u` и `-p` или указать их значения прямо в zabbix_agentd.conf.