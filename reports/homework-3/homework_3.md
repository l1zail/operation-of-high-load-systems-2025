## Сетевой стек

### Задание 1. Анализ состояний TCP-соединений (25 баллов)
- Запустите Python HTTP сервер на порту 8080:
``` python3 -m http.server 8080 ```

![img_1.png](img_1.png)

- Проверяйте слушающие TCP-сокеты с помощью утилиты ss. найдите сокет с вашим http сервером.

![img.png](img.png)

- Подключитесь к серверу через curl.

![img_2.png](img_2.png)

- Проанализируйте состояние TCP-сокетов для порта 8080, объясните, почему есть сокет в состоянии TIME-WAIT, его роль и почему его нельзя удалить.

![img_3.png](img_3.png)

TIME-WAIT возникает на стороне, которая инициировала закрытие соединения (в данном случае - curl). Это нормальное состояние TCP: оно нужно, чтобы убедиться, что все пакеты корректно доставлены и не осталось запоздалых данных в сети, которые могли бы попасть в новое соединение с теми же адресами и портами. Удалять такие сокеты вручную нельзя - ядро само очищает их через некоторое время. Удаление таких сокетов вручную нарушит корректность работы TCP и может привести к ошибкам в передаче данных.

- Опишите, к каким проблемам может привести большое количество TIME-WAIT сокетов.

Если TIME-WAIT-соединений становится слишком много (например, при большом количестве коротких HTTP-запросов), это может привести к нехватке свободных портов на клиенте или к увеличению нагрузки на память ядра.

### Задание 2. Динамическая маршрутизация с BIRD (35 баллов)
- Создайте dummy-интерфейс с адресом 192.168.15.77/32, назовите его service_0.

![img_10.png](img_10.png)

- При помощи BIRD проаннонсируйте этот адрес при помощи протокола RIP v2 включенного на вашем интерфейсе (eth0/ens33), а так же любой другой будущий адрес из подсети 192.168.15.0/24 но только если у него будет маска подсети /32 и имя будет начинаться на service_

```
log syslog all;

router id 192.168.15.77;

protocol kernel {
  ipv4 {
    export all;
    import all;
  };
  learn;
}

protocol device {
  scan time 10;
}

protocol direct {
  ipv4;
  interface "service_*"; 
}

filter export_service {
  if net ~ 192.168.15.0/24 && net.len = 32 && ifname ~ "service_*" then {
    accept;
  }
  reject;
}

protocol rip {
  ipv4 {
    import all;
    export filter export_service; 
};
```
- Создайте ещё три интерфейса:

  - service_1 192.168.15.1/30

  - service_2 192.168.10.4/32

  - srv_1 192.168.15.4/32

![img_4.png](img_4.png)

- С помощью tcpdump докажите, что анонсируются только нужные адреса, без лишних.

![img_11.png](img_11.png)

### Задание 3. Настройка фаервола/ Host Firewalling (25 баллов)
- С помощью iptables или nftables создайте правило, запрещающее подключения к порту 8080.
![img_5.png](img_5.png)

- Запустите веб сервер на питоне и продемонстрируйте работу вашего firewall при помощи tcpdump.
![img_6.png](img_6.png)

![img_7.png](img_7.png)

В начале в выводе видны только исходящие SYN-пакеты от curl, но никаких ответов от сервера. Повторяющиеся SYN-пакеты без SYN-ACK подтверждают, что соединение блокируется фаерволом. Cервер даже не получает запрос, потому что пакеты отбрасываются до передачи в userspace.
После удаления правила 'sudo nft delete rule inet filter input handle 2' команда curl сразу начинает работать, а в tcpdump появляется полный TCP-диалог.

### Задание 4. Аппаратное ускорение сетевого трафика (offloading) (15 баллов)
- С помощью ethtool исследуйте offload возможности вашего сетевого адаптера.

```
eleilyina@compute-vm-2-2-10-ssd-1760258058268:~$ ethtool -k eth0
Features for eth0:
rx-checksumming: on [fixed]
tx-checksumming: on
	tx-checksum-ipv4: off [fixed]
	tx-checksum-ip-generic: on
	tx-checksum-ipv6: off [fixed]
	tx-checksum-fcoe-crc: off [fixed]
	tx-checksum-sctp: off [fixed]
scatter-gather: on
	tx-scatter-gather: on
	tx-scatter-gather-fraglist: off [fixed]
tcp-segmentation-offload: on
	tx-tcp-segmentation: on
	tx-tcp-ecn-segmentation: on
	tx-tcp-mangleid-segmentation: off
	tx-tcp6-segmentation: on
generic-segmentation-offload: on
generic-receive-offload: on
large-receive-offload: off [fixed]
rx-vlan-offload: off [fixed]
tx-vlan-offload: off [fixed]
ntuple-filters: off [fixed]
receive-hashing: off [fixed]
highdma: on [fixed]
rx-vlan-filter: on [fixed]
vlan-challenged: off [fixed]
tx-lockless: off [fixed]
netns-local: off [fixed]
tx-gso-robust: on [fixed]
tx-fcoe-segmentation: off [fixed]
tx-gre-segmentation: off [fixed]
tx-gre-csum-segmentation: off [fixed]
tx-ipxip4-segmentation: off [fixed]
tx-ipxip6-segmentation: off [fixed]
tx-udp_tnl-segmentation: off [fixed]
tx-udp_tnl-csum-segmentation: off [fixed]
tx-gso-partial: off [fixed]
tx-tunnel-remcsum-segmentation: off [fixed]
tx-sctp-segmentation: off [fixed]
tx-esp-segmentation: off [fixed]
tx-udp-segmentation: off [fixed]
tx-gso-list: off [fixed]
fcoe-mtu: off [fixed]
tx-nocache-copy: off
loopback: off [fixed]
rx-fcs: off [fixed]
rx-all: off [fixed]
tx-vlan-stag-hw-insert: off [fixed]
rx-vlan-stag-hw-parse: off [fixed]
rx-vlan-stag-filter: off [fixed]
l2-fwd-offload: off [fixed]
hw-tc-offload: off [fixed]
esp-hw-offload: off [fixed]
esp-tx-csum-hw-offload: off [fixed]
rx-udp_tunnel-port-offload: off [fixed]
tls-hw-tx-offload: off [fixed]
tls-hw-rx-offload: off [fixed]
rx-gro-hw: on
tls-hw-record: off [fixed]
rx-gro-list: off
macsec-hw-offload: off [fixed]
rx-udp-gro-forwarding: off
hsr-tag-ins-offload: off [fixed]
hsr-tag-rm-offload: off [fixed]
hsr-fwd-offload: off [fixed]
hsr-dup-offload: off [fixed]
```

- Покажите включён ли TCP segmentation offload.

![img_8.png](img_8.png)

- Объясните, какую задачу решает TCP segmentation offload.

Обычно, когда приложение отправляет большой объём данных по TCP, ядро ОС разбивает его на сегменты, не превышающие MTU, добавляя к каждому заголовок TCP/IP. Эта операция требует процессорного времени и памяти.
При включённом TSO ядро передаёт один большой псевдопакет (до нескольких десятков килобайт) сетевой карте, а разбиение на сегменты выполняет сама сетевая карта на аппаратном уровне. Это снижает нагрузку на CPU и повышает производительность при передаче больших объёмов данных.
Таким образом, TSO - это технология аппаратного ускорения, которая перекладывает работу по фрагментации TCP-потока с процессора на сетевой адаптер.