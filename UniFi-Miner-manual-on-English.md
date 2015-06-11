**Beware, Google Translate here!**

# UniFi Miner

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

The user's credentials on behalf of which are accessed via an API to the UniFi controller, can be the _admin_ user credentials, that created during the initial setup, but must take into account that these data are used to access via _ssh_ protocol to the physical UniFi devices. Thereby, it seems reasonable to use for API access credentials further created on the handheld user.

The values of some keys (eg _ng_ast_txto_) can be interpreted ambiguously - sometimes they are equal to 0, sometimes NULL. But the NULL (empty string that is writed to stdout) also returned if the wrong key was given. In this regard, the Zabbix data elements, associated with such "unstable" keys, move to the state UNSUPPORTED. To work around this situation, you can use the `-n` option, with which to replace the null to 0. But be aware that the thoughtless use of this workaround will lead to disguise the real problems and obscure the results of UniFi Miner work.

To speed up the processing of the data which must be received from the controller, UniFi Miner uses JSON caching. It also achieved some synchronization transmitted to Zabbix-server key values ​​- for example, a sufficient lifetime of the cache, the answers to serial requests from the Zabbix, that distributed along the timeline, like 'how much clients served by the access points?' will be treated to the same time span, and thus the total number (sum) obtained by UniFi Miner coincide with the amount of customers, counted on the side of Zabbix server. This property is useful for getting a right complex graphs and reports.

The life time and the path to the directory in which to store the cached data, defined in the code, and can be corrected. The best place to store the cache, in my opinion, is a RAM-disk (/run/shm for Linux). In this case, a process of UniFi Miner, started beyond the lifetime of the cache, update it by the newly received data very fast. The minimum data aging time in the cache must be correlated with minimal data updating time, which can be set in the controller's web interface. The parameter's value of 0 disables all procedures related to caching, and data They will be requested directly from the controller.

# Examples of using UniFi Miner

Getting LLD-response for a default group of objects 

`./unifi_miner.pl`

Getting LLD-response for a group of objects "access point"

`./unifi_miner.pl -o uap`

The same, but when working with the controller _v3_, located at https://127.0.0.2:8443

`./unifi_miner.pl -o uap -v v3 -l https://127.0.0.2:8443`

Getting the number of UAP, registered on the controller

`./unifi_miner.pl -o uap -k items_num`

Getting the number of UAP, with a _adopted_ state 

`./unifi_miner.pl -o uap -k adopted -a sum`

Getting the number of clients served at the moment all the UAP

`./unifi_miner.pl -o uap -k num_sta -a sum`

Getting the number of clients served at the moment a particular UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k guest-num_sta`

Getting key _tx_dropped_ value , located in a table (nested objects) _stat_ of given UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k stat.tx_dropped`

Getting the firmware (software) version of specific UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k version`

Getting the number of guest networks served by a given UAP

`./unifi_miner.pl -o uap -i 5523fe519932508ffaf3b404 -k vap_table.is_guest -a sum`

Write debug data, that contain key names and internal identifiers of "access points" objects to the file report.txt

`./unifi_miner.pl -o uap -d 3 > report.txt`

Getting LLD-response for a group of objects "access point" directly to the controller (without cache using)

`./unifi_miner.pl -o uap -c 0`

Getting the number of UAP, registered on the controller with checking the relevance of the cache (60 sec)

`./unifi_miner.pl -o uap -k items_num -c 60`

Getting the actual data about the number of clients currently connected to the UAP with the MAC 00:27:22:d8:33:23

`./unifi_miner.pl -o uap -m 00:27:22:d8:33:23 -k guest-num_sta -с 0`

# Connecting UniFi Miner to the Zabbix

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