![](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/images/LAN_ESP_lite.jpg)

LAN плата [WT32‐ETH01](https://github.com/egnor/wt32-eth01) на [AliExpress](https://aliexpress.ru/popular/wt32-eth01) встречается также в виде [ESP32‐ETH01](https://aliexpress.ru/popular/esp32-eth01). Функционально это одно и то же, но последнее - оно длиннее, и оно - разной степени "качества" сборки.

Плата является мостом UART-LAN, аналогично плате [Ebyte NT1](https://github.com/egony/EFR32_Zigbee_LAN/wiki/LAN-board-Ebyte-NT1). Но при этом может "нажимать кнопки" для удаленной перезагрузки координатора или вызова бутлоадера (хоть последнее обычно не нужно).

Чтобы плата заработала, нужно прошить ее с помощью [esptool](https://github.com/egony/EFR32_Zigbee_Devices/blob/main/firmware/ESP32/esptool.zip). В архиве также находится .bat файл с примером командной строки. Следует отредактировать его, указав нужный COM порт и имя файла прошивки.

Прошивку (файл с расширением .bin) следует брать из [этой директории](https://github.com/egony/EFR32_Zigbee_Devices/tree/main/firmware/ESP32). Там же находится .yaml файл конфигурации прошивки ESPhome, на случай, если захотите пересобрать прошивку под себя, например, чтобы работать с WiFi или статическим IP.

Веб интерфейс прошивки уныл, но через него можно перезагрузить устройство или вызвать бутлоадер EFR32.