![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/LAN_NT1_lite.jpg)

Конвертер UART-Ethernet [Ebyte NT1](https://www.cdebyte.com/products/NT1) построен на базе чипа EBT3001, как и модуль Ebyte NS1. Это простое, недорогое и функциональное решение, которое умеет в аппаратный контроль обмена по UART. 

В сравнении с [LAN платой на ESP32](https://github.com/egony/EFR32_Zigbee_Devices/wiki/LAN-board-ESP32-(WT32%E2%80%90ETH01)), плата NT1 заточена только на проброс данных между UART и LAN, поэтому она делает это без программных задержек. Но, к сожалению, она не умеет "нажимать кнопки" для удаленной перезагрузки координатора или вызова бутлоадера (последнее и не особо нужно, конечно).

С завода (или после сброса к заводским значениям) плата приходит со статическим IP 192.168.3.7, и требует изменения настроек. По умолчанию логин и пароль - admin/admin. Следует зайти в веб-интерфейс платы и поменять настройки, обведенные красным - DHCP, Flow, Local port. Настройки для координаторов V5/V6 приведены на картинке ниже.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/Ebyte_NT1_Settings.PNG)

Если вы понимаете, что делаете, можете настроить по своему вкусу :)

Также можно залить [готовый конфиг](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/firmware/Ebyte_LAN/Ebyte_LAN.config) через [EBYTE Config Tool](https://www.cdebyte.com/products/NT1/4#Downloads). Интерфейс программы интуитивно понятен.

С помощью этой же утилиты можно обновить прошивку платы. Но нужно-ли - не понятно - описаний прошивок нет. Я шью [эту прошивку](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/firmware/Ebyte_LAN/FW-9013-8-16%20neutral.ebin). Работает. Чем она лучше той, что установлена на заводе - без понятия :/

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/Ebyte_Config_Tool.PNG)

Для сброса к заводским значениям нужно замкнуть на землю (GND) не менее чем на 5 секунд вывод IO_RST.

![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/NT1_Reset.png)