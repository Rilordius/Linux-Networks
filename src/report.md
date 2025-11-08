## **Part 1. Инструмент ipcalc**

1.1. Сети и маски

Определи и запиши в отчёт:

1) Адрес сети 192.167.38.54/13

<img src="./Screenshots/ipcalc1.png" alt="network_route" width="500"/>

	Адрес сети 192.160.0.0/13

2) Перевод маски 255.255.255.0 в префиксную и двоичную запись, /15 в обычную и двоичную, 11111111.11111111.11111111.11110000 в обычную и префиксную

<img src="./Screenshots/ipcalc1.2.png" alt="network_route" width="500"/>

	255.255.255.0 в префиксной: /24
	
	255.255.255.0 в двоичной: 11111111.11111111.11111111.00000000
	
<img src="./Screenshots/ipcalc1.3.png" alt="network_route" width="500"/>

	/15 в обычной: 255.254.0.0
	
	/15 в двоичной: 11111111.11111110.00000000.00000000
	
<img src="./Screenshots/ipcalc1.4.png" alt="network_route" width="500"/>

	11111111.11111111.11111111.11110000 в обычной: 255.255.255.240
	
	11111111.11111111.11111111.11110000 в префиксной: /28
	
	
3) Минимальный и максимальный хост в сети 12.167.38.4 при масках: /8, 11111111.11111111.00000000.00000000, 255.255.254.0 и /4

<img src="./Screenshots/ipcalc1.5.png" alt="network_route" width="500"/>

	На скрине минимальные и максимальные хосты в сети 12.167.38.4 по заданным маскам

1.2. localhost

Определи и запиши в отчёт, можно ли обратиться к приложению, работающему на localhost, со следующими IP: 194.34.23.100, 127.0.0.2, 127.1.0.1, 128.0.0.1

<img src="./Screenshots/ipcalc1.6.png" alt="network_route" width="500"/>

<img src="./Screenshots/ipcalc1.7.png" alt="network_route" width="500"/>

	194.34.23.100 - нет 
	127.0.0.2 - да
	127.1.0.1 - да
	128.0.0.1 - нет

1.3. Диапазоны и сегменты сетей

Определи и запиши в отчёт:

1) Какие из перечисленных IP можно использовать в качестве публичного, а какие только в качестве частных: 10.0.0.45, 134.43.0.2, 192.168.4.2, 172.20.250.4, 172.0.2.1, 192.172.0.1, 172.68.0.2, 172.16.255.255, 10.10.10.10, 192.169.168.1

<img src="./Screenshots/ipcalc1.8.png" alt="network_route" width="500"/>

<img src="./Screenshots/ipcalc1.9.png" alt="network_route" width="500"/>

<img src="./Screenshots/ipcalc1.10.png" alt="network_route" width="500"/>

<img src="./Screenshots/ipcalc1.11.png" alt="network_route" width="500"/>

	10.0.0.45 - частный
	134.43.0.2 - публичный
	192.168.4.2 - частный
	172.20.250.4 - частный
	172.0.2.1 - публичный
	192.172.0.1 - публичный
	172.68.0.2 - публичный
	172.16.255.255 - частный
	10.10.10.10 - частный
	192.169.168.1 - публичный

2) Какие из перечисленных IP-адресов шлюза возможны у сети 10.10.0.0/18: 10.0.0.1, 10.10.0.2, 10.10.10.10, 10.10.100.1, 10.10.1.255

<img src="./Screenshots/ipcalc1.12.png" alt="network_route" width="500"/>

	Возможны: 10.10.0.2, 10.10.10.10, 10.10.1.255
	10.0.0.1, 10.10.100.1 - вне диапазона.
	
	

## **Part 2. Статическая маршрутизация между двумя машинами**

С помощью команды ip a посмотри существующие сетевые интерфейсы.

<img src="./Screenshots/Part 2.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.1.png" alt="network_route" width="500"/>

	Опиши сетевой интерфейс, соответствующий внутренней сети, 
	на обеих машинах и задай следующие адреса и маски: 
	ws1 — 192.168.100.10, маска /16, ws2 — 172.24.116.8, маска /12.

<img src="./Screenshots/Part 2.2.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.3.png" alt="network_route" width="500"/>


	Выполни команду netplan apply для перезапуска сервиса сети.

<img src="./Screenshots/Part 2.4.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.5.png" alt="network_route" width="500"/>

2.1. Добавление статического маршрута вручную

	Добавь статический маршрут от одной машины до другой и обратно
	при помощи команды вида ip r add.
	Пропингуй соединение между машинами.

<img src="./Screenshots/Part 2.6.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.7.png" alt="network_route" width="500"/>

2.2. Добавление статического маршрута с сохранением

	Перезапусти машины.

<img src="./Screenshots/Part 2.8.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.9.png" alt="network_route" width="500"/>

	Добавь статический маршрут от одной машины до другой с помощью файла /etc/netplan/00-installer-config.yaml.

<img src="./Screenshots/Part 2.10.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.11.png" alt="network_route" width="500"/>

	Пропингуй соединение между машинами.
	
<img src="./Screenshots/Part 2.12.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.13.png" alt="network_route" width="500"/>


## **Part 3. Утилита iperf3**

3.1. Скорость соединения

Переведи и запиши в отчёт: 
	
	8 Mbps = 1 MB/s	
	100 MB/s = 819200 Kbps
	1 Gbps = 1024 Mbps

3.2. Утилита iperf3

Измерь скорость соединения между ws1 и ws2.

`Для начала замера скорости на ws2 начинаем "слушать", используя команду iperf3 -s. Далее, на ws1 для замера скорости вводим команду iperf3 -c 172.24.116.8`

<img src="./Screenshots/Part 2.14.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.15.png" alt="network_route" width="500"/>


## **Part 4. Сетевой экран**

4.1. Утилита iptables

	Создай файл /etc/firewall.sh, имитирующий файрвол, на ws1 и ws2:

`firewall.sh для ws1`

<img src="./Screenshots/Part 2.16.png" alt="network_route" width="500"/>

`firewall.sh для ws2`

<img src="./Screenshots/Part 2.17.png" alt="network_route" width="500"/>

	Запусти файлы на обеих машинах командами chmod +x /etc/firewall.sh и /etc/firewall.sh.

<img src="./Screenshots/Part 2.18.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 2.19.png" alt="network_route" width="500"/>

	В отчёте опиши разницу между стратегиями, применёнными в первом и втором файлах.
	
`Разница в том, что если запрещающее правило стоит до разрешающего, то разрешающее правило не будет работать. Соотвественно, ws1 будет пинговаться, а ws2 не будет.`

4.2. Утилита nmap


Командой ping найди машину, которая не «пингуется», после чего утилитой nmap покажи, что хост машины запущен.
Проверка: в выводе nmap должно быть сказано: Host is up.

	Сначала с ws1 пингуем ws2 командой ping -c 5 172.24.116.8. Как видно из скрина, пингуется.
	
<img src="./Screenshots/Part 2.20.png" alt="network_route" width="500"/>

	Далее с ws2 пингуем ws1 командой ping -c 5 192.168.100.10. 
	Как видно из скрина, не пингуется.
	Командой sudo nmap 192.168.100.10 проверяем, 
	что хост машины запущен (в выводе команды прописано `Host is up`).
	
<img src="./Screenshots/Part 2.21.png" alt="network_route" width="500"/>

## **Part 5. Статическая маршрутизация сети**

<img src="./Screenshots/Set'.png" alt="network_route" width="1000"/>

	Подними пять виртуальных машин (3 рабочие станции (ws11, ws21, ws22) и 2 роутера (r1, r2)).

<img src="./Screenshots/Part 5.png" alt="network_route" width="500"/>

5.1. Настройка адресов машин

	Настрой конфигурации машин в etc/netplan/00-installer-config.yaml согласно сети на рисунке.

`Кофигурация для r1:`

<img src="./Screenshots/Part 5.1.1.png" alt="network_route" width="500"/>

`Конфигурация для r2:`

<img src="./Screenshots/Part 5.1.2.png" alt="network_route" width="500"/>

`Конфигурация для ws11:`

<img src="./Screenshots/Part 5.1.3.png" alt="network_route" width="500"/>

`Конфигурация для ws21:`

<img src="./Screenshots/Part 5.1.4.png" alt="network_route" width="500"/>

`Конфигурация для ws22:`

<img src="./Screenshots/Part 5.1.5.png" alt="network_route" width="500"/>


	Командой sudo netplan apply перезапустил сервис сети. 
	Если ошибок нет, командой ip -4 a проверь, 
	что адрес машины задан верно. 
	Также пропингуй ws22 с ws21. Аналогично пропингуй r1 с ws11.

`ip -4 a для r1`

<img src="./Screenshots/Part 5.1.6.png" alt="network_route" width="500"/>

`ip -4 a для r2`

<img src="./Screenshots/Part 5.1.7.png" alt="network_route" width="500"/>

`ip -4 a для ws11`

<img src="./Screenshots/Part 5.1.8.png" alt="network_route" width="500"/>

`ip -4 a для ws21`

<img src="./Screenshots/Part 5.1.9.png" alt="network_route" width="500"/>

`ip -4 a для ws22`

<img src="./Screenshots/Part 5.1.10.png" alt="network_route" width="500"/>

`Пинг ws22 с ws21`

<img src="./Screenshots/Part 5.1.11.png" alt="network_route" width="500"/>

`Пинг r1 с ws11`

<img src="./Screenshots/Part 5.1.12.png" alt="network_route" width="500"/>

5.2. Включение переадресации IP-адресов

	Для включения переадресации IP выполни команду на роутерах:
	sysctl -w net.ipv4.ip_forward=1
	При таком подходе переадресация не будет работать после перезагрузки системы.
	
<img src="./Screenshots/Part 5.1.13.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 5.1.14.png" alt="network_route" width="500"/>

	Открой файл /etc/sysctl.conf и добавь в него следующую строку:
	net.ipv4.ip_forward = 1
	При использовании этого подхода, IP-переадресация включена на постоянной основе.
	
<img src="./Screenshots/Part 5.1.15.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 5.1.16.png" alt="network_route" width="500"/>
	
5.3. Установка маршрута по умолчанию

Пример вывода команды ip r после добавления шлюза:

default via 10.10.0.1 dev eth0
10.10.0.0/18 dev eth0 proto kernel scope link src 10.10.0.2

	Настрой маршрут по умолчанию (шлюз) для рабочих станций. 
	Для этого добавь default перед IP-роутера в файле конфигураций.

`etc/netplan/00-installer-config.yaml для ws11`

<img src="./Screenshots/Part 5.1.17.png" alt="network_route" width="500"/>

`etc/netplan/00-installer-config.yaml для ws21`

<img src="./Screenshots/Part 5.1.18.png" alt="network_route" width="500"/>

`etc/netplan/00-installer-config.yaml для ws22`

<img src="./Screenshots/Part 5.1.19.png" alt="network_route" width="500"/>

	Вызови ip r и покажи, что добавился маршрут в таблицу маршрутизации.

`ip r для ws11:`

<img src="./Screenshots/ipr1.png" alt="network_route" width="500"/>

`ip r для ws21:`

<img src="./Screenshots/ipr2.png" alt="network_route" width="500"/>

`ip r для ws22:`

<img src="./Screenshots/ipr3.png" alt="network_route" width="500"/>

	Пропингуй с ws11 роутер r2 и покажи на r2, что пинг доходит. Для этого используй команду:
	tcpdump -tn -i eth0
	
`Пинг с ws11 на r2`
	
<img src="./Screenshots/Part 5.1.20.png" alt="network_route" width="500"/>

`Проверяем, что пинг доходит`

<img src="./Screenshots/Part 5.1.21.png" alt="network_route" width="500"/>

5.4. Добавление статических маршрутов

Добавь в роутеры r1 и r2 статические маршруты в файле конфигураций. 
  
<img src="./Screenshots/Part 5.4.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 5.4.1.png" alt="network_route" width="500"/>

	Вызови ip r и покажи таблицы с маршрутами на обоих роутерах.
	
`ip r для r1` 

<img src="./Screenshots/Part 5.4.2.png" alt="network_route" width="500"/>

`ip r для r2`

<img src="./Screenshots/Part 5.4.3.png" alt="network_route" width="500"/>

	Запусти команды на ws11:
	ip r list 10.10.0.0/[маска сети] и ip r list 0.0.0.0/0

<img src="./Screenshots/Part 5.4.4.png" alt="network_route" width="500"/>

В отчёте объясни, почему для адреса 10.10.0.0/[маска сети] был выбран маршрут, отличный от 0.0.0.0/0, хотя он попадает под маршрут по умолчанию.

`Для адресов были выбраны разные маршруты, т.к. маршрутизатор выбирает маршрут с более длинной маской, т.к. такой путь является более точным.`

5.5. Построение списка маршрутизаторов

	Запусти на r1 команду дампа:
	tcpdump -tnv -i eth0

	При помощи утилиты traceroute построй список маршрутизаторов на пути от ws11 до ws21.
	
<img src="./Screenshots/Part 5.5.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 5.5.1.png" alt="network_route" width="500"/>
	
	В отчёте, опираясь на вывод, полученный из дампа на r1, 
	объясни принцип работы построения пути при помощи traceroute.
	
>Tracerout строить путь, отправляя серию пакетов с постепенно увеличивающимся ttl, пока запрос не попадет адресату. Так как вместо ICMP-запроса он отправяет UDP-запрос, в каждом запросе есть порт отправителя и порт получателя. Когда запрос попадает на хост назначения, этот хост отправит в ответ "Destination port unreachable" - это значит, что адресат получил запрос. Этот ответ  traceroute воспринимет как завершение трассировки.


5.6. Использование протокола ICMP при маршрутизации

	Запусти на r1 перехват сетевого трафика, проходящего через eth0 с помощью команды:
	tcpdump -n -i eth0 icmp

	Пропингуй с ws11 несуществующий IP (например, 10.30.0.111) с помощью команды:
	ping -c 1 10.30.0.111

<img src="./Screenshots/Part 5.6.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 5.6.1.png" alt="network_route" width="500"/>

## **Part 6. Динамическая настройка IP с помощью DHCP**

	Для r2 настрой в файле /etc/dhcp/dhcpd.conf конфигурацию службы DHCP:
	
<img src="./Screenshots/Part 6.png" alt="network_route" width="500"/>

	2) В файле resolv.conf пропиши nameserver 8.8.8.8.

<img src="./Screenshots/Part 6.1.png" alt="network_route" width="500"/>

	Перезагрузил службу DHCP командой systemctl restart isc-dhcp-server:
	
<img src="./Screenshots/Part 6.2.png" alt="network_route" width="500"/>

	Машину ws21 перезагрузил при помощи reboot: 
	
<img src="./Screenshots/Part 6.3.png" alt="network_route" width="500"/>

	Через ip a покажи, что она получила адрес:

<img src="./Screenshots/Part 6.4.png" alt="network_route" width="500"/>
 	
	Также пропинговал ws22 с ws21:
	
<img src="./Screenshots/Part 6.5.png" alt="network_route" width="500"/>

	Укажи MAC-адрес у ws11, для этого в etc/netplan/00-installer-config.yaml надо добавить строки: 
	macaddress: 10:10:10:10:10:BA, dhcp4: true.

<img src="./Screenshots/Part 6.6.png" alt="network_route" width="500"/>


Для r1 настрой аналогично r2, но сделай выдачу адресов с жесткой привязкой к MAC-адресу (ws11). Проведи аналогичные тесты.

	 Настройка dhcpd.conf для r1:

<img src="./Screenshots/Part 6.7.png" alt="network_route" width="500"/>

	Рестарт isc-dhcp-server для r1:

<img src="./Screenshots/Part 6.8.png" alt="network_route" width="500"/>

	Измененный файл resolv.conf для r1: 
	
<img src="./Screenshots/Part 6.9.png" alt="network_route" width="500"/>

	После перезагрузки ws11 проверяем через ip a, что ws11 получил адрес.

<img src="./Screenshots/Part 6.10.png" alt="network_route" width="500"/>

	Пропинговал ws22 с ws21:
	
<img src="./Screenshots/Part 6.13.png" alt="network_route" width="500"/>
	
	Запроси с ws21 обновление IP-адреса.
	С помощью команды sudo dhclient -v освобождаю текущий адрес, 
	далее с помощью команды sudo dhclient запрашиваю новый адрес.

В отчёте помести скрины IP до и после обновления.
	
	ip a до обновления (как видим из скрина, ip 10.20.0.3/26):
	
<img src="./Screenshots/ip do1.png" alt="network_route" width="500"/>

	ip a после обновления (как видим из скрина, ip стал 10.20.0.5/26):
	
<img src="./Screenshots/ip posle1.png" alt="network_route" width="500"/>

	В отчёте опиши, какими опциями DHCP сервера пользовался в данном пункте.

В данном пункте пользовался следующими опциями DHCP сервера:

- option routers ip-address - адреса шлюзов для клиентской сети.

- option domain-name-servers - список DNS серверов доступных клиенту.


## **Part 7. NAT**

	
	В файле /etc/apache2/ports.conf на ws22 и r1 измени строку Listen 80 на Listen 0.0.0.0:80, 
	то есть сделай сервер Apache2 общедоступным.

<img src="./Screenshots/Part 7.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 7.1.png" alt="network_route" width="500"/>

	Запусти веб-сервер Apache командой service apache2 start на ws22 и r1.

<img src="./Screenshots/Part 7.2.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 7.3.png" alt="network_route" width="500"/>

	Добавь в фаервол, созданный по аналогии с фаерволом из Части 4, на r2 следующие правила:

	1) Удаление правил в таблице filter — iptables -F;

	2) Удаление правил в таблице «NAT» — iptables -F -t nat;

	3) Отбрасывать все маршрутизируемые пакеты — iptables --policy FORWARD DROP.

<img src="./Screenshots/Part 7.4.png" alt="network_route" width="500"/>

	Запусти файл также, как в Части 4.

<img src="./Screenshots/Part 7.5.png" alt="network_route" width="500"/>

	Проверь соединение между ws22 и r1 командой ping.
	При запуске файла с этими правилами, ws22 не должна «пинговаться» с r1.
	
<img src="./Screenshots/Part 7.6.png" alt="network_route" width="500"/>

Добавь в файл ещё одно правило:

	4) Разрешаю маршрутизацию всех пакетов протокола ICMP. Измененный файл firewall.sh:

<img src="./Screenshots/icmp.png" alt="network_route" width="500"/>

	Выдаю права на запуск командой `sudo chmod +x /etc/firewall.sh` и запускаю файл `sudo bash /etc/firewall.sh`

	Проверь соединение между ws22 и r1 командой ping.
	При запуске файла с этими правилами, ws22 «пингуется» с r1.
	
<img src="./Screenshots/Part 7.7.png" alt="network_route" width="500"/>

Добавь в файл ещё два правила:

	5) Включи SNAT, а именно маскирование всех локальных IP из локальной сети, 
	находящейся за r2 (по обозначениям из Части 5 — сеть 10.20.0.0).
	
<img src="./Screenshots/Part 7.8.png" alt="network_route" width="500"/>

	6) Включи DNAT на 8080 порт машины r2 и добавить к веб-серверу Apache, 
	запущенному на ws22, доступ извне сети.

<img src="./Screenshots/Part 7.9.png" alt="network_route" width="500"/>

	Проверь соединение по TCP для SNAT: для этого с ws22 подключиться к серверу Apache на r1 командой:
	telnet [адрес] [порт]
	
<img src="./Screenshots/Part 7.10.png" alt="network_route" width="500"/>

	Проверь соединение по TCP для DNAT: для этого с r1 подключиться к серверу Apache на ws22 командой telnet 
	(обращаться по адресу r2 и порту 8080).
	
<img src="./Screenshots/Part 7.11.png" alt="network_route" width="500"/>

## **Part 8. Дополнительно. Знакомство с SSH Tunnels**

	Запускаю на r2 фаервол с правилами из Части 7.

<img src="./Screenshots/Part 8.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 8.1.png" alt="network_route" width="500"/>

	Запускаю веб-сервер Apache на ws22 только на localhost 
	(то есть в файле /etc/apache2/ports.conf изменил строку Listen 80 на Listen localhost:80).
	
<img src="./Screenshots/Part 8.2.png" alt="network_route" width="500"/>

<img src="./Screenshots/Part 8.3.png" alt="network_route" width="500"/>

	Воспользуйся Local TCP forwarding с ws21 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws21.
	
Вводим команду на машине ws21 `ssh 10.20.0.20` - команда не выполняется. Проверяем конфигурацию SSH на ws22 командой `sudo vim /etc/ssh/sshd_config`. В ней видим, что порт стоит 2022, изменяем его на 22:

<img src="./Screenshots/Part 8.4.png" alt="network_route" width="500"/>

Перезапускаем ssh-сервер командой `sudo systemctl restart ssh`.

Далее еще раз на машине ws21 вводим команду `ssh 10.20.0.20`, как видим, подключение  выполнено:

<img src="./Screenshots/Part 8.5.png" alt="network_route" width="500"/>

	Для проверки, сработало ли подключение, перешел во второй терминал (клавишами Alt + F2) и выполнил команду:
	telnet 127.0.0.1 [локальный порт]

<img src="./Screenshots/Part 8.6.png" alt="network_route" width="500"/>

	Воспользуйся Remote TCP forwarding c ws11 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws11.

Для выполнения данного пункта изменяется наш фаервол на r2:

<img src="./Screenshots/Part 8.7.png" alt="network_route" width="500"/>

>1-я добавленная строка: разрешает пересылку TCP-пакетов с портами **отправителя** 22, 80, 8080 (фильтрует по портам отправителя)

>2-я добавленная строка: разрешает все соединения, где портами **назначения** будут 22, 80, 8080.

Далее с ws11 подключаемся к ws22:

<img src="./Screenshots/Part 8.8.png" alt="network_route" width="500"/>

	Для проверки, сработало ли подключение, перешел во второй терминал (клавишами Alt + F2) и выполнил команду:
	telnet 127.0.0.1 [локальный порт]
	
<img src="./Screenshots/Part 8.9.png" alt="network_route" width="500"/>