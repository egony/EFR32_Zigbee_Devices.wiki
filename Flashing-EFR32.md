⚠️ СТРАНИЦА В РАЗРАБОТКЕ ⚠️

Модули с чипами EFR32, используемые в координаторах V5/V6, требуют предварительной [прошивки бутлоадера](https://modkam.ru/2021/02/28/proshivka-stikov-efr32/) программатором, например J-Link (версии не ниже 9). И только после этого появляется возможность заливать в EFR32 основную прошивку через COM-порт или по Ethernet (хотя можно и программатором, конечно). 

Для прошивки EFR32 используется питоновский прошивальщик [Universal Silabs Flasher](https://github.com/NabuCasa/universal-silabs-flasher). Python нужно скачать с [официальной страницы](https://www.python.org/downloads/) и установить. Если питон под Windows - нужно перезагрузить компьютер.

Чтобы установить прошивальщик, в консоли нужно дать команду:

    pip install universal-silabs-flasher

Теперь нужно отключить все программы, которые используют координатор (zigbee2mqtt, zha итп), и можно проверить, видит ли прошивальщик ваш координатор:

    universal-silabs-flasher --device socket://192.266.3.211:6638 probe # <--- для проверки соединения по LAN (IP на свой замените)

или

    universal-silabs-flasher COM3 probe # <--- для проверки соединения по UART (COM порт на свой замените)

При успешном соединении будет выдано что-то типа

    INFO Detected ApplicationType.EZSP, version '8.0.2.0 build 397' (8.0.2.0.397) at 115200 baudrate # <--- если была основная прошивка

или

    INFO Detected ApplicationType.GECKO_BOOTLOADER, version '2.5.2' at 115200 baudrate # <--- если прошит только бутлоадер