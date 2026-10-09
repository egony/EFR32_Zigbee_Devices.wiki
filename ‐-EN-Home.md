Welcome to the EFR32_Zigbee_LAN wiki!
Sorry, not written yet...


# Zigbee координаторы V5 и V6

[Координаторы V4](https://github.com/egony/cc2652p_E72-2G4M20S1E) с чипами cc1352p/cc2652p до сих пор являются надежным и проверенным решением для построения сетей Zigbee. Мне захотелось попробовать в работе чипы EFR32MG21/MG24 и заодно понять, как собирать прошивки для них. Также хотелось разобраться с подключением координаторов по сети Ethernet.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/EFR32_LAN_Coordinators.jpg)

### Общая информация

Сетевые координаторы на EFR32 известны давно, например, [ZigbeeLink](https://github.com/ZigbeeLink/EFR32_version) на LAN чипе от Ebyte, устройства [Tube Gateways](https://github.com/tube0013/tube_gateways) на сетевых модулях ESP32. Я пощипал идеи из этих и других проектов и сделал как вижу :)

Мои сетевые координаторы выполнены из доступных комплектующих и имеют форм-фактор [ZigStar](https://zig-star.com/projects/zigbee-gw-lan). Работа сетевых координаторов через USB или как-то иначе не предусмотрена и не планируется.

Координаторы работают с аппаратным управлением потоком данных UART (hardware flow control сигналами RTS и CTS).

Все резисторы и конденсаторы на платах - размера 0805 (C1 и С2 - 1206, но это наследие еще от V3, можно и 0805 поставить). Транзисторы - NPN, например BC847C в корпусе SOT-23 (маркировка 1G). Не обозначенные компоненты не используются.

### Сетевая часть LAN координаторов

Оба координатора могут работать с двумя вариантами LAN плат - [Ebyte NT1](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-Ebyte-NT1), (чип тот же, что в проекте ZigbeeLink) и с [WT32-ETH01](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-ESP32-(WT32%E2%80%90ETH01)) (ESP32), как в ZigStar. Об особенностях этих плат, об их прошивке и настройке рассказано по ссылкам в этом абзаце.

Соединения плат показаны на фото. Обратите внимание на разъёмы - используются разъёмы с удлиненными ножками:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/LAN_connections.jpg)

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

# Координатор V5LAN

Почему V5LAN? Ну, просто клон стика SkyConnect [назвали V5](https://modkam.ru/2024/01/31/delaem-svoj-personalnyj-home-assistant-skyconnect/), а я приделал к нему LAN (даже два) :) 

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V5LAN_Coordinator.jpg)

Координатор V5 использует прошивку и bootloader от SkyConnect. Проблема бутлоадера SkyConnect в том, что его невозможно вызвать принудительно, кнопкой. Порывшись в репозитории с [прошивками от darkxst](https://github.com/darkxst/silabs-firmware-builder) стало очевидно, что стик slzb07 использует те же пины, что и SkyConnect, но при этом в его бутлоадер можно войти по кнопке. 

Вообще, EFR32 прекрасно шьются и без всяких кнопок, просто захотелось иметь возможность аварийного вызова бутлоадера.

Я проверил работу комбинаций бутлоадеров и прошивок от SkyConnect и slzb07 - всё прекрасно работает. А это значит, что в мой координатор я буду шить бутлоадер от slzb07. И прошивку от него же или от SkyConnect. Нет смысла городить свою прошивку - всё уже украдено до нас :)

V5LAN построен на базе модуля Ebyte [E104-BT11G-IPX](https://www.cdebyte.com/products/E104-BT11G-IPX) с чипом **EFR32MG21**A020F1024IM32.

По ножкам чипа раскладка такая:

| **Назначение** | MG21 pin |
| ----- | ----- | 
| TX | PA06 |
| RX | PA05 |
| CTS | PB01 |
| RTS | PB00 |
| BOOT | PA00 |

Универсальная схема для обоих вариантов LAN плат:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V5LAN_Schematic.png)

Если плата собирается с [LAN на основе ESP32](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-ESP32-(WT32%E2%80%90ETH01)), то компоненты, обведенные красным - обязательны. Для [LAN платы Ebyte NT1](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-Ebyte-NT1) они не нужны.

Расположение компонентов на плате:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V5LAN_Layout.png)

Резистор R10 устанавливается с обратной стороны платы и его расположение там не очень удачно - плата экспериментальная, делалась для проверки всех вариантов, потому так и втиснуто. 

Физическая кнопка вызова бутлоадера тоже не разведена по этим же причинам. Но и смысла от нее почти нет - она нужна только в случае заливки "не той" прошивки. И в варианте с LAN платой ESP32 бутлоадер можно активировать через веб-страницу. В варианте с LAN платой NT1 можно просто замкнуть указанные контакты перед подачей питания. 
        
Антенна подключается к модулю через коаксиальный кабель - с одной стороны разъёмы IPX кабеля и модуля стыкуются, с другой стороны кабель припаивается к плате и центральному контакту разъёма RP-SMA.

В собранном виде V5LAN отлично помещается в печатный корпус для ZigStar.

[Герберы](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/V5LAN_rev1.1_gerber.zip) этой платы.

Обновления прошивок EFR32 (от SkyConnect или от slzb07) берите в [этом](https://github.com/darkxst/silabs-firmware-builder) или [этом](https://github.com/Nerivec/silabs-firmware-builder) репозиториях. Если я что-то и выложу, то будет это в [этом разделе](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/V5) моего репозитория. Сейчас там просто сохранены бутлоадер и прошивка от slzb07.

# Координатор V6LAN rev.1.0

Сетевой координатор V6LAN ревизии 1.0 построен на базе модуля RF-Star [RF-BM-MG24B1](https://www.rfstariot.com/rf-bm-mg24b1-ble5-3-matter-zigbee-thread-efr32mg24-module_p105.html) с чипом **EFR32MG24**A4**1**0F1536IM48. Этот чип имеет усилитель до 10 dBm, 1536 Kb flash и 256 Kb RAM.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6LAN_Coordinator.jpg)

Назначение выводов чипа:

| **Назначение** | MG24 pin |
| ----- | ----- | 
| TX | PA05 |
| RX | PA06 |
| CTS | PB01 |
| RTS | PB00 |
| BOOT | PB05 |

Универсальная схема для обоих вариантов LAN плат:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6LAN_Schematic.png)

Если плата собирается с [LAN на основе ESP32](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-ESP32-(WT32%E2%80%90ETH01)), то компоненты, обведенные красным - обязательны. Для [LAN платы Ebyte NT1](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-Ebyte-NT1) они не нужны.

Расположение компонентов на плате:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6LAN_Layout.png)

Плата ревизии 1.0 - экспериментальная, делалась для проверки всех вариантов, потому физическая кнопка вызова бутлоадера не разведена. Но и смысла от нее почти нет - она нужна только в случае заливки "не той" прошивки. И в варианте с LAN платой ESP32 бутлоадер можно активировать через веб-страницу. В варианте с LAN платой NT1 можно просто замкнуть указанные контакты перед подачей питания. 
        
Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание RP-SMA разъема непосредственно к ним. Идея точно такая же, как и в ранних стиках V4.

Дорожки, отмеченные красным, нужно удалить и зачистить места для пайки антенного разъема (изображен модуль от V4, но картинка понимание даёт):

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/E72_Antenna_Cut.jpg)

Из-за такого расположения антенны корпус от ZigStar не подходит. Пришлось смещать отверстие. Корпус для этой версии платы можно [скачать по этой ссылке](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/Egony_V6_rev.1.0_Case.zip).

[Прошивку и бутлоадер](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/V6/RF-BM-MG24B1) пришлось собирать самому из-за нестандартных подстроечных значений генератора модуля RF-BM-MG24B1.

[Герберы](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/V6LAN_rev1.0_gerber.zip) этой платы.

# Координатор V6LAN rev.2.0

Сетевой координатор V6LAN ревизии 2.0 построен на базе модуля RF-Star [RF-BM-MG24B2i](https://www.rfstariot.com/rf-bm-mg24b2i-matter-zigbee-openthread-ble-multiprotocol-efr32mg24-module_p128.html) с чипом **EFR32MG24**A4**2**0F1536IM48. Этот чип имеет усилитель до 19.5 dBm, 1536 Kb flash и 256 Kb RAM.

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

[Прошивку и бутлоадер](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/V6/RF-BM-MG24B2i) пришлось собирать самому из-за нестандартных подстроечных значений генератора модуля RF-BM-MG24B2i.

[Герберы](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/V6LAN_rev2.0_gerber.zip) этой платы.

# Координатор V6 USB rev.1.0

USB стик V6 ревизии 1.0 в Zigbee части является копией V6LAN rev.2.0 и также построен на базе модуля RF-Star RF-BM-MG24B2i. Назначение выводов чипа то же самое, что и у сетевого собрата. Отличие только в способе подключения - стик подключается напрямую к компьютеру через USB.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6_rev1.0_Coordinator.jpg)

Схема стика V6 rev.1.0:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6_rev1.0_Schematic.png)

Расположение компонентов на плате:

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/V6_rev1.0_Layout.png)

[Прошивка и бутлоадер](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/V6/RF-BM-MG24B2i) для модуля RF-BM-MG24B2i также подходят от V6LAN rev.2.0.

[Герберы](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/files/V6_rev1.0_gerber.zip) этой платы.

----

# Как приобрести

Если вас заинтересовали эти устройства и их более новые версии - обращайтесь в [Telegram](http://t.me/Egony).

----

![](https://github.com/egony/egony.github.io/blob/master/Devices/V6LAN/images/V6LAN_rev2.0_Coordinators_Case.jpg)