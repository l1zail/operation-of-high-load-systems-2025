## Linux Архитектура и файловые системы

### Задание 1. Kernel and Module Inspection

1. Продемонстрировать версию ядра вашей ОС.

<img src="img.png" width="50%" />

2. Показать все загруженные модули ядра.
```
lsmod
Module                  Size  Used by
9p                     77824  1
netfs                 520192  1 9p
uas                    32768  0
usb_storage            90112  1 uas
qrtr                   49152  2
joydev                 36864  0
input_leds             12288  0
hid_generic            12288  0
usbhid                 81920  0
hid                   184320  2 usbhid,hid_generic
snd_hda_codec_generic   114688  1
snd_hda_intel          57344  0
snd_intel_dspcfg       20480  1 snd_hda_intel
snd_hda_codec         208896  2 snd_hda_codec_generic,snd_hda_intel
snd_hda_core          163840  3 snd_hda_codec_generic,snd_hda_intel,snd_hda_codec
snd_hwdep              24576  1 snd_hda_codec
snd_pcm               196608  3 snd_hda_intel,snd_hda_codec,snd_hda_core
cfg80211             1249280  0
snd_timer              53248  1 snd_pcm
9pnet_virtio           20480  1
snd                   147456  6 snd_hda_codec_generic,snd_hwdep,snd_hda_intel,snd_hda_codec,snd_timer,snd_pcm
soundcore              16384  1 snd
9pnet                 106496  2 9p,9pnet_virtio
binfmt_misc            28672  1
nls_iso8859_1          12288  1
sch_fq_codel           24576  2
dm_multipath           49152  0
efi_pstore             12288  0
nfnetlink              20480  2
dmi_sysfs              24576  0
qemu_fw_cfg            24576  0
ip_tables              36864  0
x_tables               65536  1 ip_tables
autofs4                57344  2
btrfs                1929216  0
blake2b_generic        24576  0
raid10                 77824  0
raid456               212992  0
async_raid6_recov      24576  1 raid456
async_memcpy           16384  2 raid456,async_raid6_recov
async_pq               16384  2 raid456,async_raid6_recov
async_xor              16384  3 async_pq,raid456,async_raid6_recov
async_tx               16384  5 async_pq,async_memcpy,async_xor,raid456,async_raid6_recov
xor                    12288  2 async_xor,btrfs
xor_neon               16384  1 xor
raid6_pq              110592  4 async_pq,btrfs,raid456,async_raid6_recov
libcrc32c              12288  2 btrfs,raid456
raid1                  61440  0
raid0                  24576  0
crct10dif_ce           12288  1
polyval_ce             12288  0
polyval_generic        12288  1 polyval_ce
ghash_ce               24576  0
sm4                    12288  0
sha3_ce                16384  0
sha2_ce                20480  0
sha256_arm64           24576  1 sha2_ce
sha1_ce                12288  0
virtio_gpu             94208  0
virtio_rng             12288  0
virtio_dma_buf         12288  1 virtio_gpu
xhci_pci               28672  0
xhci_pci_renesas       24576  1 xhci_pci
aes_neon_bs            24576  0
aes_neon_blk           28672  1 aes_neon_bs
aes_ce_blk             36864  0
aes_ce_cipher          12288  1 aes_ce_blk
```
3. Отключить автозагрузку модуля cdrom.
![img_1.png](img_1.png)
   sudo modprobe -r cdrom

4. Найти и описать конфигурацию ядра (файл конфигурации, параметр CONFIG_XFS_FS).

![img_2.png](img_2.png)

Параметр CONFIG_XFS_FS=m означает, что поддержка файловой системы XFS скомпилирована как загружаемый модуль (m = module), а не встроена в ядро (y) или отключена (n).

### Задание 2. Наблюдение за VFS (20 баллов)
1. Используйте strace для анализа команды cat  /etc/os-release > /dev/null. Для этого запустите strace -e trace=openat,read,write,close cat/etc/os-release > /dev/null . Описать открываемый и читаемый файл, объяснить отсутствие записывающих вызовов в выводе.
```
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
close(3)                                = 0
openat(AT_FDCWD, "/lib/aarch64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0\267\0\1\0\0\0\360\206\2\0\0\0\0\0"..., 832) = 832
close(3)                                = 0
openat(AT_FDCWD, "/usr/lib/locale/locale-archive", O_RDONLY|O_CLOEXEC) = 3
close(3)                                = 0
openat(AT_FDCWD, "/etc/os-release", O_RDONLY) = 3
read(3, "PRETTY_NAME=\"Ubuntu 24.04.3 LTS\""..., 131072) = 400
write(1, "PRETTY_NAME=\"Ubuntu 24.04.3 LTS\""..., 400) = 400
read(3, "", 131072)                     = 0
close(3)                                = 0
close(1)                                = 0
close(2)                                = 0
+++ exited with 0 +++
```

- /etc/ld.so.cache - это кэшированный файлик конфигурации динамического линкера (ld.so). Он используется для ускорения поиска путь к разделяемым библиотекам, которые требуются программе cat для запуска.

- /lib/aarch64-linux-gnu/libc.so.6 - это основная системная библиотека C (glibc). Она содержит основные функции, такие как read, write, openat и т.д., которые использует программа cat.

- /usr/lib/locale/locale-archive - этот файлик содержит данные для интернационализации. Он нужен для корректной обработки локали.

- /etc/os-release - это целевой файл, который мы попросили прочитать команду cat.

- Сначала файл открывается вызовом openat с дескриптором 3.

- Затем происходит вызов read(3, ...), который считывает до 131072 байт из дескриптора 3 (то есть из /etc/os-release). Результат показывает, что было считано 400 байт - это и есть полное содержимое файла.

- Следующий вызов read(3, "", 131072) возвращает 0, что сигнализирует о достижении конца файла.

- После этого файл закрывается вызовом close(3).

- Но записывающий вызов присутствует в выводе, а не как в условии задания

```bash
write(1, "PRETTY_NAME=\"Ubuntu 24.04.3 LTS\"..."..., 400) = 400
```
write - это системный вызов для записи данных. 1 - это файловый дескриптор (file descriptor). Команда cat прочитала данные из /etc/os-release и попыталась записать их в свой стандартный вывод (дескриптор 1).

Мы не видим вывод на экране, потому что в команде используется перенаправление вывода > /dev/null. Шелл интерпретирует это и перенаправляет стандартный вывод команды cat в файл /dev/null еще до того, как cat начинает выполняться.
Файл /dev/null - это специальное псевдо-устройство, которое немедленно отбрасывает все, что в него записывается. Операционная система выполняет запись, но данные просто исчезают. Вызов write при этом происходит успешно и возвращает количество записанных байт (400), что мы и видим в выводе strace.

Итог: Записывающий вызов (write) присутствует. Он записывает данные в стандартный вывод (дескриптор 1), который был перенаправлен шеллом в /dev/null, поэтому данные не появляются в терминале, но системный вызов фиксируется strace.

### Задание 3. LVM Management (40 баллов)

1. Добавить к своей виртуальной машине  диск /dev/sdb размером 2GB.

Было 

![img_3.png](img_3.png)

Стало 

![img_4.png](img_4.png)


2. Создать раздел на /dev/sdb, используя fdisk или parted.
![img_5.png](img_5.png)

3. Создать Physical Volume (PV) на этом разделе. ниже
4. Создать Volume Group (VG) с именем vg_highload. ниже
5. Создать два Logical Volume (LV): data_lv (1200 MiB) и logs_lv (оставшееся место).
![img_6.png](img_6.png)

6. Отформатировать data_lv как ext4 и примонтировать в /mnt/app_data.
![img_7.png](img_7.png)

7. Отформатировать logs_lv как xfs и примонтировать в /mnt/app_logs.
![img_8.png](img_8.png)

### Задание 4. Использование pseudo filesystem (25 баллов)
1. Извлечь из /proc модель CPU и объём памяти (KiB).
![img_9.png](img_9.png)

В системах на архитектуре ARM отсутствует человекочитаемое название процессора. Вместо этого модель определяется по комбинации полей:
- CPU implementer: 0x61 - идентификатор производителя. Значение 0x61 соответствует ASCII-символу 'a' и типично для эмуляции ARM-процессора в QEMU, при запуске Linux на Apple Silicon через виртуализацию (у меня UTM).
- CPU architecture: 8 - указывает на архитектуру ARMv8, то есть 64-битную ARM-систему.
- CPU part: 0x000 - говорит о том, что используется виртуальный или обобщённый CPU, а не конкретная физическая модель
- Наличие двух блоков (processor : 0 и processor : 1) означает, что система видит 2 логических ядра.

2. Используя /proc/\$$/status, найдите Parent Process ID (PPid) вашего текущего shell. что означает $$ ?

805 - Символ \$\$ в bash обозначает PID текущего shell-процесса. Таким образом, /proc/\$$/status - это файл статуса самого shell. PPid = 805 — это PID родительского процесса (обычно systemd, init или терминальный эмулятор).

3. Определить настройки I/O scheduler для основного диска /dev/sda.

[none] mq-deadline

4. Определить размер MTU для основного сетевого интерфейса (например, eth0 или ens33).
![img_10.png](img_10.png)

1500
 