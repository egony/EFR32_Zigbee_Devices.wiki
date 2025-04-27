СТРАНИЦА В РАЗРАБОТКЕ И СОДЕРЖИТ НЕЛЕПЫЙ ФАРШ!!! :) 

# Zigbee Ethernet координаторы V5 и V6

[Координаторы V4](https://github.com/egony/cc2652p_E72-2G4M20S1E) с чипами cc1352p/cc2652p до сих пор являются надежным и проверенным решением для построения сетей Zigbee. Мне захотелось попробовать в работе чипы EFR32MG21/MG24 и заодно понять, как собирать прошивки для них. Еще один момент - рынок завален USB стиками с EFR32, поэтому мои координаторы будут подключаться по сети Ethernet - в этом тоже хотелось разобраться. 

![](https://github.com/egony/EFR32_Zigbee_LAN/blob/main/images/EFR32_LAN_Coordinators.jpg)

Сетевые координаторы на EFR32 известны давно, например, [ZigbeeLink](https://github.com/ZigbeeLink/EFR32_version) на LAN чипе от Ebyte, устройства [Tube Gateways](https://github.com/tube0013/tube_gateways) на сетевых модулях ESP32. Я пощипал идеи из этих и других проектов и сделал иначе :)

Оба координатора выполнены в форм-факторе [ZigStar](https://zig-star.com/projects/zigbee-gw-lan) - это обусловлено и доступностью комплектующих, и наличием корпусов. 

Оба координатора могут работать с двумя вариантами LAN плат - [Ebyte NT1](https://www.cdebyte.com/products/NT1), (чип тот же, что в проекте [ZigbeeLink](https://github.com/ZigbeeLink/EFR32_version)) и с [WT32-ETH01](https://aliexpress.ru/popular/wt32-eth01), как в ZigStar.

⚠️ Внимание! На данном этапе всё прекрасно работает, но проекты считаются экспериментальными.

## Координатор V5LAN

Почему V5LAN? Ну, просто клон стика SkyConnect [назвали V5](https://modkam.ru/2024/01/31/delaem-svoj-personalnyj-home-assistant-skyconnect/), а я приделал к нему LAN (даже два) :) 

Координатор V5 использует прошивку и bootloader от SkyConnect. Проблема бутлоадера SkyConnect в том, что его невозможно вызвать принудительно, кнопкой. Порывшись в репозитории с [прошивками от darkxst](https://github.com/darkxst/silabs-firmware-builder) стало очевидно, что стик slzb07 использует те же пины, что и SkyConnect, но при этом в его бутлоадер можно войти по кнопке. 

Вообще, EFR32 прекрасно шьются и без всяких кнопок, но хотелось иметь возможность аварийного вызова бутлоадера.

Я проверил работу всех комбинаций бутлоадеров и прошивок от SkyConnect и slzb07 - всё прекрасно работает в любом случае. А это значит, что в мой координатор я буду шить бутлоадер от slzb07. А прошивку от него же или от SkyConnect. Нет смысла городить свою прошивку - всё уже украдено до нас :)





# Дальше не читаем

Устройства прошиваются через jtag [аналогично чипу cc2538](https://modkam.ru/?p=1188), но следует выбрать чип **CC1352P1F**. Также можно прошивать через jtag, [используя Raspberry Pi](https://www.youtube.com/watch?v=0XOozGlbU7U), но этот способ не всегда работает. 

После первой прошивки через jtag возможно прошивать без использования программатора, с помощью встроенного в чип BSL - backdoor serial loader. Стики прошиваются через USB, шилды - прямо на одноплатнике. Инструкция по прошивке - [на этой странице](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki/Flashing).

Некоторые модули поставляются с активированным BSL. Их можно прошивать сразу без программатора. Проблема в том, что невозможно предсказать, будет ли активирован BSL в конкретном модуле.

Ниже представлены устройства (ZigBee координаторы) на базе этих модулей. 

Размеры и тип компонентов:
- C1,2 - танталовые, b-case или a-case.
- C3,4 - 0805 
- R1-3 - 0805
- LED1 - green, LED2 - red, 1206. !!! Внимание! Зеленый светодиод паять на место R, красный - на место G
- Buttons 3*4mm.
- Толщина PCB - 1.6mm.

## Плата для фабричного корпуса.

Плата для корпуса [VG-S48](https://aliexpress.ru/item/33004560005.html)/[AK-N-12](https://aliexpress.ru/item/32764195967.html)

![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0.jpg)
![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0_sch.png)

Элементы Auto BSL используются для автоматической активации бутлоадера при прошивке. Их можно не устанавливать, но тогда придется нажимать кнопки (информация [в памятке](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Flashing_v4.zip)). Транзисторы - NPN, например BC847C в корпусе SOT-23 (маркировка 1G).

Возможно использование как USB-A, так и Micro-USB.

Внимание! Маркировка светодиодов на плате перепутана! Зеленый светодиод паять на место R, красный - на место G.

В устройстве использован USB-UART чип CH340C (именно "C" в конце!). Из-за этого в конфиге zigbee2mqtt порт будет НЕ ttyAMA0! 

Будет примерно так:

    serial:
      port: /dev/ttyUSB0 # <--- уточнить, какой порт в системе появился при включении стика

    advanced:
      baudrate: 115200
      rtscts: false


[Герберы](https://github.com/egony/cc2652p_cc1352p_RF-STAR/raw/main/files/cc2652_RF-STAR_coordinator_rev1.0.zip) этой платы.

## Шилд для одноплатников.

Шилд для одноплатников типа Raspberry Pi, Orange Pi и совместимых по разъему GPIO. Устанавливается на край гребенки GPIO (для Raspbery Pi 2..4 это пины 1-10).

![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0.jpg)
![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0_sch.png)

Следует помнить, что использование USB3 на одноплатнике может негативно влиять на работоспособность шилда (впрочем, это справедливо и для USB стиков).

Для получения базовой информации по конфигурированию одноплатников смотрите [памятку](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

[Герберы](https://github.com/egony/cc2652p_cc1352p_RF-STAR/raw/main/files/Pi_Shield_2652_RF-STAR_rev1.0.zip) этой платы.

----

## Как приобрести

Если вас заинтересовали эти устройства и их более новые версии - обращайтесь в [Telegram](http://t.me/Egony).
