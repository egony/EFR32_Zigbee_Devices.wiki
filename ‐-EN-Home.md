Welcome to the EFR32_Zigbee_LAN wiki!
Sorry, not written yet...


# Zigbee координатор V6

[Координаторы V4](https://github.com/egony/cc2652p_E72-2G4M20S1E) с чипами cc1352p/cc2652p до сих пор являются надежным и проверенным решением для построения сетей Zigbee. Мне захотелось попробовать в работе чипы EFR32MG24 и заодно понять, как собирать прошивки для них. 

Так появились координаторы V6 (подключение по USB) и V6LAN (подключение по сети Ethernet).

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/EFR32_LAN_Coordinators.jpg)

### Общая информация

Координаторы работают с аппаратным управлением потоком данных UART (hardware flow control сигналами RTS и CTS).

Все резисторы и конденсаторы на платах - размера 0805 (C1 и С2 - 1206, но это наследие еще от V3, можно и 0805 поставить). Транзисторы - NPN, например BC847C в корпусе SOT-23 (маркировка 1G). Не обозначенные компоненты не используются.

### Прошивка чипов EFR32

Для заливки бутлоадера в чипы EFR32 потребуется программатор [J-Link версии не ниже 9](https://aliexpress.ru/wholesale?SearchText=j-link+v9). Процедура описана [в этой статье](https://modkam.ru/2021/02/28/proshivka-stikov-efr32/). Также с помощью J-Link можно залить и основную прошивку.

В чипы с прошитым бутлоадером прошивку можно заливать и без помощи программатора. Информация про обновление прошивки в устройства на EFR32 представлена [на этой странице](https://github.com/egony/EFR32_Zigbee_Devices/wiki/Flashing-EFR32).

### Настройка Zigbee2MQTT

Для работы LAN координаторов с zigbee2mqtt требуется прописать в конфигурации следующее:

    serial:
      adapter: ember
      port: 'tcp://192.266.3.210:6638' # <--- заменить IP адрес на нужный, порт 6638 по умолчанию

Для работы USB координаторов конфигурация такая:

    serial:
      adapter: ember
      port: /dev/ttyUSB0 # <--- уточнить, какой порт в системе появился при включении стика
      baudrate: 115200   # <--- зависит от прошивки, по умолчанию 115200
      rtscts: true

# Координатор V6LAN

Сетевые координаторы на EFR32 известны давно, например, [ZigbeeLink](https://github.com/ZigbeeLink/EFR32_version) на LAN чипе от Ebyte, устройства [Tube Gateways](https://github.com/tube0013/tube_gateways) на сетевых модулях ESP32. Я пощипал идеи из этих и других проектов и сделал как вижу :)

Мои сетевые координаторы выполнены из доступных комплектующих и имеют форм-фактор [ZigStar](https://zig-star.com/projects/zigbee-gw-lan). Работа сетевых координаторов через USB или как-то иначе не предусмотрена и не планируется.

### Сетевая часть LAN координаторов

Координаторы могут работать с двумя вариантами LAN плат - [Ebyte NT1](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-Ebyte-NT1), (чип тот же, что в проекте ZigbeeLink) и с [WT32-ETH01](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-ESP32-(WT32%E2%80%90ETH01)) (ESP32), как в ZigStar. Об особенностях этих плат, об их прошивке и настройке рассказано по ссылкам в этом абзаце.

Соединения плат показаны на фото. Обратите внимание на разъёмы - используются разъёмы с удлиненными ножками:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/LAN_connections.jpg)

### Аппаратное исполнение

Сетевой координатор V6LAN ревизии построен на базе модуля RF-Star [RF-BM-MG24B2i](https://www.rfstariot.com/rf-bm-mg24b2i-matter-zigbee-openthread-ble-multiprotocol-efr32mg24-module_p128.html) с чипом **EFR32MG24**A4**2**0F1536IM48. Этот чип имеет усилитель до 19.5 dBm, 1536 Kb flash и 256 Kb RAM.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6LAN_rev2.0_Coordinators.jpg)

Назначение выводов чипа:

| **Назначение** | MG24 pin |
| ----- | ----- | 
| TX | PA05 |
| RX | PA06 |
| CTS | PB01 |
| RTS | PB00 |
| BOOT | PB05 |

Универсальная схема для обоих вариантов LAN плат:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6LAN_rev2.0_Schematic.png)

Если плата собирается с [LAN на основе ESP32](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-ESP32-(WT32%E2%80%90ETH01)), то компоненты, обведенные красным - обязательны. Для [LAN платы Ebyte NT1](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-Ebyte-NT1) они не нужны.

Расположение компонентов на плате:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6LAN_rev2.0_Layout.png)

[Прошивку и бутлоадер](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/V6) пришлось собирать самому из-за нестандартных подстроечных значений генератора модуля RF-BM-MG24B2i.

[Герберы](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/V6LAN_rev2.0_gerber.zip) этой платы.

# Координатор V6 USB

USB стик V6 в Zigbee части является копией V6LAN и также построен на базе модуля RF-Star RF-BM-MG24B2i. Назначение выводов чипа то же самое, что и у сетевого собрата. Отличие только в способе подключения - стик подключается напрямую к компьютеру через USB.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6_rev1.0_Coordinator.jpg)

Схема стика V6 rev.1.0:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6_rev1.0_Schematic.png)

Расположение компонентов на плате:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6_rev1.0_Layout.png)

[Прошивка и бутлоадер](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/V6) для модуля RF-BM-MG24B2i те же.

[Герберы](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/V6_rev1.0_gerber.zip) этой платы.

----

# Как приобрести

Если вас заинтересовали эти устройства и их более новые версии - обращайтесь в [Telegram](http://t.me/Egony).

----

![](https://github.com/egony/egony.github.io/blob/master/Devices/V6LAN/images/V6LAN_rev2.0_Coordinators_Case.jpg)