## WEB. High Performance WEB and CDN

### Задание 1. Создание Server Pool для backend (10 баллов)
Создайте у себя в home dir 2 папки ~/backend1 и ~/backend2, в каждой из которых должен лежать 1 index.html
```
"<h1>Response from Backend Server 1</h1>" для backend1
"<h2>*** Response from Backend Server 2 ***</h2>"  для backend2
```
внутри этих папок запустите питоновый http сервер на портах 8081 и 8082 соответсвенно.

![img.png](img.png)

### Задание 2. DNS Load Balancing с помощью dnsmasq (20 баллов) //TODO:
При помощи dnsmasq создайте 2 A записи
- my-awesome-highload-app.local,127.0.0.1
- my-awesome-highload-app.local,127.0.0.2

![img_1.png](img_1.png)

Запустите  dnsmasq и при помощи dig обратитесь к 127.0.0.1 для резолва my-awesome-highload-app.local

![img_2.png](img_2.png)

Проанализируйте вывод, что произойдет с DNS записями если backend2 сервер сломается?

![img_3.png](img_3.png)

DNS не узнает об этом автоматически. Клиенты будут продолжать получать оба IP адреса, и половина запросов будут падать на недоступный сервер.

### Задание 3. Балансировка Layer 4 с  с помощью IPVS (35 баллов)
Создайте dummy1 интерфейс с адресом 192.168.100.1/32

![img_4.png](img_4.png)

Используя ipvsadm создайте VS для TCP порта 80 ведущего в 127.0.0.1:8081 и 127.0.0.1:8082 использующего round-robin тип балансировки.

![img_5.png](img_5.png)

Используя curl сходите в http://192.168.100.1 продемонстрируйте счетчики на ipvs, убедитесь, что балансировка происходит.

![img_6.png](img_6.png)

### Задание 4. Балансировка L7 с помощью NGINX (35 баллов)
Создайте пул из  127.0.0.1:8081 и 127.0.0.1:8082 в nginx с active-backup балансировкой.

Убедитесь, что переключение на backup сервер происходит после 7 неудачных попыток сходить в активный сервер.

![img_7.png](img_7.png)

- сразу начинает ходить в активный сервер

![img_8.png](img_8.png)

Nginx должен слушать только 127.0.0.1 tcp порт 8888 и проставлять заголовок X-high-load-test 123 проксируя в аптсрим. Покажите при помощи tshark http запрос и ответ

```
eleilyina@compute-vm-2-2-40-ssd-1761302679091:~$ sudo tshark -i lo -Y "http and (tcp.port == 8081 or tcp.port == 8082)" -V
Running as user "root" and group "root". This could be dangerous.
Capturing on 'Loopback: lo'
127.0.0.1 - - [24/Oct/2025 11:04:20] "GET / HTTP/1.0" 200 -
                                                           Frame 11: Packet, 183 bytes on wire (1464 bits), 183 bytes captured (1464 bits) on interface lo, id 0
    Section number: 1
    Interface id: 0 (lo)
        Interface name: lo
        Interface description: Loopback
    Encapsulation type: Ethernet (1)
    Arrival Time: Oct 24, 2025 11:04:20.919783422 UTC
    UTC Arrival Time: Oct 24, 2025 11:04:20.919783422 UTC
    Epoch Arrival Time: 1761303860.919783422
    [Time shift for this packet: 0.000000000 seconds]
    [Time delta from previous captured frame: 24.481 microseconds]
    [Time since reference or first frame: 243.096 microseconds]
    Frame Number: 11
    Frame Length: 183 bytes (1464 bits)
    Capture Length: 183 bytes (1464 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
    [Protocols in frame: eth:ethertype:ip:tcp:http]
    Character encoding: ASCII (0)
Ethernet II, Src: 00:00:00_00:00:00 (00:00:00:00:00:00), Dst: 00:00:00_00:00:00 (00:00:00:00:00:00)
    Destination: 00:00:00_00:00:00 (00:00:00:00:00:00)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: 00:00:00_00:00:00 (00:00:00:00:00:00)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv4 (0x0800)
    [Stream index: 0]
Internet Protocol Version 4, Src: 127.0.0.1, Dst: 127.0.0.1
    0100 .... = Version: 4
    .... 0101 = Header Length: 20 bytes (5)
    Differentiated Services Field: 0x00 (DSCP: CS0, ECN: Not-ECT)
        0000 00.. = Differentiated Services Codepoint: Default (0)
        .... ..00 = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    Total Length: 169
    Identification: 0x5d42 (23874)
    010. .... = Flags: 0x2, Don't fragment
        0... .... = Reserved bit: Not set
        .1.. .... = Don't fragment: Set
        ..0. .... = More fragments: Not set
    ...0 0000 0000 0000 = Fragment Offset: 0
    Time to Live: 64
    Protocol: TCP (6)
    Header Checksum: 0xdf0a [validation disabled]
    [Header checksum status: Unverified]
    Source Address: 127.0.0.1
    Destination Address: 127.0.0.1
    [Stream index: 0]
Transmission Control Protocol, Src Port: 34184, Dst Port: 8082, Seq: 1, Ack: 1, Len: 117
    Source Port: 34184
    Destination Port: 8082
    [Stream index: 2]
    [Stream Packet Number: 4]
    [Conversation completeness: Incomplete, ESTABLISHED (7)]
        ..0. .... = RST: Absent
        ...0 .... = FIN: Absent
        .... 0... = Data: Absent
        .... .1.. = ACK: Present
        .... ..1. = SYN-ACK: Present
        .... ...1 = SYN: Present
        [Completeness Flags: ···ASS]
    [TCP Segment Len: 117]
    Sequence Number: 1    (relative sequence number)
    Sequence Number (raw): 2270497328
    [Next Sequence Number: 118    (relative sequence number)]
    Acknowledgment Number: 1    (relative ack number)
    Acknowledgment number (raw): 3074880651
    1000 .... = Header Length: 32 bytes (8)
    Flags: 0x018 (PSH, ACK)
        000. .... .... = Reserved: Not set
        ...0 .... .... = Accurate ECN: Not set
        .... 0... .... = Congestion Window Reduced: Not set
        .... .0.. .... = ECN-Echo: Not set
        .... ..0. .... = Urgent: Not set
        .... ...1 .... = Acknowledgment: Set
        .... .... 1... = Push: Set
        .... .... .0.. = Reset: Not set
        .... .... ..0. = Syn: Not set
        .... .... ...0 = Fin: Not set
        [TCP Flags: ·······AP···]
    Window: 512
    [Calculated window size: 65536]
    [Window size scaling factor: 128]
    Checksum: 0xfe9d [unverified]
    [Checksum Status: Unverified]
    Urgent Pointer: 0
    Options: (12 bytes), No-Operation (NOP), No-Operation (NOP), Timestamps
        TCP Option - No-Operation (NOP)
            Kind: No-Operation (1)
        TCP Option - No-Operation (NOP)
            Kind: No-Operation (1)
        TCP Option - Timestamps: TSval 1744219545, TSecr 1744219545
            Kind: Time Stamp Option (8)
            Length: 10
            Timestamp value: 1744219545
            Timestamp echo reply: 1744219545
    [Timestamps]
        [Time since first frame in this TCP stream: 34.790 microseconds]
        [Time since previous frame in this TCP stream: 24.481 microseconds]
    [SEQ/ACK analysis]
        [iRTT: 10.309 microseconds]
        [Bytes in flight: 117]
        [Bytes sent since last PSH flag: 117]
    [Client Contiguous Streams: 1]
    [Server Contiguous Streams: 1]
    TCP payload (117 bytes)
Hypertext Transfer Protocol
    GET / HTTP/1.0\r\n
        Request Method: GET
        Request URI: /
        Request Version: HTTP/1.0
    X-high-load-test: 123\r\n
    Host: backend_pool\r\n
    Connection: close\r\n
    User-Agent: curl/8.5.0\r\n
    Accept: */*\r\n
    \r\n
    [Full request URI: http://backend_pool/]

Frame 15: Packet, 114 bytes on wire (912 bits), 114 bytes captured (912 bits) on interface lo, id 0
    Section number: 1
    Interface id: 0 (lo)
        Interface name: lo
        Interface description: Loopback
    Encapsulation type: Ethernet (1)
    Arrival Time: Oct 24, 2025 11:04:20.920542781 UTC
    UTC Arrival Time: Oct 24, 2025 11:04:20.920542781 UTC
    Epoch Arrival Time: 1761303860.920542781
    [Time shift for this packet: 0.000000000 seconds]
    [Time delta from previous captured frame: 34.977 microseconds]
    [Time delta from previous displayed frame: 759.359 microseconds]
    [Time since reference or first frame: 1.002455 milliseconds]
    Frame Number: 15
    Frame Length: 114 bytes (912 bits)
    Capture Length: 114 bytes (912 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
    [Protocols in frame: eth:ethertype:ip:tcp:http:data-text-lines]
    Character encoding: ASCII (0)
Ethernet II, Src: 00:00:00_00:00:00 (00:00:00:00:00:00), Dst: 00:00:00_00:00:00 (00:00:00:00:00:00)
    Destination: 00:00:00_00:00:00 (00:00:00:00:00:00)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: 00:00:00_00:00:00 (00:00:00:00:00:00)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv4 (0x0800)
    [Stream index: 0]
Internet Protocol Version 4, Src: 127.0.0.1, Dst: 127.0.0.1
    0100 .... = Version: 4
    .... 0101 = Header Length: 20 bytes (5)
    Differentiated Services Field: 0x00 (DSCP: CS0, ECN: Not-ECT)
        0000 00.. = Differentiated Services Codepoint: Default (0)
        .... ..00 = Explicit Congestion Notification: Not ECN-Capable Transport (0)
    Total Length: 100
    Identification: 0xb9dc (47580)
    010. .... = Flags: 0x2, Don't fragment
        0... .... = Reserved bit: Not set
        .1.. .... = Don't fragment: Set
        ..0. .... = More fragments: Not set
    ...0 0000 0000 0000 = Fragment Offset: 0
    Time to Live: 64
    Protocol: TCP (6)
    Header Checksum: 0x82b5 [validation disabled]
    [Header checksum status: Unverified]
    Source Address: 127.0.0.1
    Destination Address: 127.0.0.1
    [Stream index: 0]
Transmission Control Protocol, Src Port: 8082, Dst Port: 34184, Seq: 186, Ack: 118, Len: 48
    Source Port: 8082
    Destination Port: 34184
    [Stream index: 2]
    [Stream Packet Number: 8]
    [Conversation completeness: Incomplete, DATA (15)]
        ..0. .... = RST: Absent
        ...0 .... = FIN: Absent
        .... 1... = Data: Present
        .... .1.. = ACK: Present
        .... ..1. = SYN-ACK: Present
        .... ...1 = SYN: Present
        [Completeness Flags: ··DASS]
    [TCP Segment Len: 48]
    Sequence Number: 186    (relative sequence number)
    Sequence Number (raw): 3074880836
    [Next Sequence Number: 234    (relative sequence number)]
    Acknowledgment Number: 118    (relative ack number)
    Acknowledgment number (raw): 2270497445
    1000 .... = Header Length: 32 bytes (8)
    Flags: 0x018 (PSH, ACK)
        000. .... .... = Reserved: Not set
        ...0 .... .... = Accurate ECN: Not set
        .... 0... .... = Congestion Window Reduced: Not set
        .... .0.. .... = ECN-Echo: Not set
        .... ..0. .... = Urgent: Not set
        .... ...1 .... = Acknowledgment: Set
        .... .... 1... = Push: Set
        .... .... .0.. = Reset: Not set
        .... .... ..0. = Syn: Not set
        .... .... ...0 = Fin: Not set
        [TCP Flags: ·······AP···]
    Window: 512
    [Calculated window size: 65536]
    [Window size scaling factor: 128]
    Checksum: 0xfe58 [unverified]
    [Checksum Status: Unverified]
    Urgent Pointer: 0
    Options: (12 bytes), No-Operation (NOP), No-Operation (NOP), Timestamps
        TCP Option - No-Operation (NOP)
            Kind: No-Operation (1)
        TCP Option - No-Operation (NOP)
            Kind: No-Operation (1)
        TCP Option - Timestamps: TSval 1744219546, TSecr 1744219546
            Kind: Time Stamp Option (8)
            Length: 10
            Timestamp value: 1744219546
            Timestamp echo reply: 1744219546
    [Timestamps]
        [Time since first frame in this TCP stream: 794.149 microseconds]
        [Time since previous frame in this TCP stream: 34.977 microseconds]
    [SEQ/ACK analysis]
        [iRTT: 10.309 microseconds]
        [Bytes in flight: 48]
        [Bytes sent since last PSH flag: 48]
    [Client Contiguous Streams: 1]
    [Server Contiguous Streams: 1]
    TCP payload (48 bytes)
    TCP segment data (48 bytes)
[2 Reassembled TCP Segments (233 bytes): #13(185), #15(48)]
    [Frame: 13, payload: 0-184 (185 bytes)]
    [Frame: 15, payload: 185-232 (48 bytes)]
    [Segment count: 2]
    [Reassembled TCP length: 233]
    [Reassembled TCP Data […]: 485454502f312e3020323030204f4b0d0a5365727665723a2053696d706c65485454502f302e3620507974686f6e2f332e31322e330d0a446174653a204672692c203234204f637420323032352031313a30343a323020474d540d0a436f6e74656e742d747970653a2]
Hypertext Transfer Protocol
    HTTP/1.0 200 OK\r\n
        Response Version: HTTP/1.0
        Status Code: 200
        [Status Code Description: OK]
        Response Phrase: OK
    Server: SimpleHTTP/0.6 Python/3.12.3\r\n
    Date: Fri, 24 Oct 2025 11:04:20 GMT\r\n
    Content-type: text/html\r\n
    Content-Length: 48\r\n
        [Content length: 48]
    Last-Modified: Fri, 24 Oct 2025 10:54:36 GMT\r\n
    \r\n
    [Request in frame: 11]
    [Time since request: 759.359 microseconds]
    [Request URI: /]
    [Full request URI: http://backend_pool/]
    File Data: 48 bytes
Line-based text data: text/html (1 lines)
    <h2>*** Response from Backend Server 2 ***</h2>\n
```