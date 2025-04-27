СТРАНИЦА В РАЗРАБОТКЕ И СОДЕРЖИТ НЕЛЕПЫЙ ФАРШ!!! :) 

# ZigBee стик v4 (модули RF-STAR)

### Платы для стика v4 на базе модулей RF-STAR (чипы cc2652p/cc1352p)
_____
Все семейство координаторов на базе чипов cc1352p/cc2652p получило общее название **ZigBee стик v4**, т.к. является наследниками [стика v3](https://github.com/egony/MODKAM-STICK-V3).

Модули RF-STAR c чипами cc2652p/cc1352p несколько дороже [модулей Ebyte](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki), но при этом у них есть варианты с IPX разъемом и выходом на внешнюю антенну на плате. Рекомендую использовать модули вроде RF-BM-2652P2 с распаянным разъемом IPX - с такими модулями меньше всего мороки. Купить модули можно, например, [в этом магазине](https://aliexpress.ru/item/1005001585991549.html). Функционально модули E-Byte и RF-STAR одинаковы (в них один и тот же чип cc2652p).

Модули совместимы с прошивками для Launchpad от [Koenkk](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_3.x.0/bin). Следует использовать прошивку с названием CC1352P2_CC2652P_launchpad_*.zip.

Я сделал [прошивку координатора](https://github.com/egony/cc2652p_cc1352p_RF-STAR/tree/main/firmware/coordinator) на основе патчей от [Koenkk](https://github.com/Koenkk/Z-Stack-firmware/blob/master/coordinator/Z-Stack_3.x.0/firmware.patch). С особенностями прошивки можно ознакомиться в описании.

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
