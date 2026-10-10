# Zigbee координаторы V5 и V6 первых версий

⚠️ ЭТИ УСТРОЙСТВА НЕ ПОДДЕРЖИВАЮТСЯ ⚠️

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

Обновления прошивок EFR32 (от SkyConnect или от slzb07) берите в [этом](https://github.com/darkxst/silabs-firmware-builder) или [этом](https://github.com/Nerivec/silabs-firmware-builder) репозиториях.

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

