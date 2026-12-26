<div align="center">
  <img src="assets/openreversetether.png" width="104" height="104" alt="OpenReverseTether icon">
  <h1>OpenReverseTether</h1>
  <p>Share your computer’s internet with Android over USB.<br>Передавайте интернет с компьютера на Android по USB.</p>
  <p><a href="#english">English</a> · <a href="#русский">Русский</a> · <a href="https://github.com/wolflingEE/OpenReverseTether-releases/releases/tag/v2.0.0-beta.1">Downloads / Скачать</a></p>
</div>

## English

**OpenReverseTether gives an Android phone Internet access through a computer and a USB data cable.** Use it when the computer is already online and the phone cannot use Wi-Fi, has weak mobile coverage, or needs to save mobile data. The app is free to download and use. Android root, an account, and a remote relay service are unnecessary.

### How it works

The Android app creates a local VPN with your permission. It routes the phone’s IPv4 traffic through the USB cable to the desktop app. The computer connects to the Internet on the phone’s behalf using its existing Wi-Fi or Ethernet connection.

- **USB Accessory** uses Android Open Accessory. Choose this mode on compatible phones to connect with USB debugging off.
- **ADB Reverse** uses Android’s USB debugging connection. Choose this mode if USB Accessory is unavailable and your phone allows USB debugging.
- The desktop window shows the active transport, transfer speed, and data usage. Use **Проверить подключение** to run diagnostics and **Сохранить отчёт…** to export a report.

### Download and requirements

Download the **Android APK** and one desktop package. The APK is also included in the desktop packages as `tools/OpenReverseTether.apk`.

| Device | Requirements and availability | Download |
| --- | --- | --- |
| Android phone or tablet | Android 8 or later and a USB data connection. USB Accessory also requires device support for Android Open Accessory. | [Android APK][apk] |
| Linux x86‑64 | DEB package for compatible Debian, Ubuntu and Linux Mint systems. The portable archive needs CPython 3.11–3.14, Tk and libusb. ADB Reverse also needs ADB. | [DEB package][deb] · [Portable archive][linux] |
| Windows 10 or 11 x64 | Portable ZIP with Python/Tk and ADB included. USB Accessory may require a compatible WinUSB driver for the accessory interface. | [Windows ZIP][windows] |

You also need a computer with a working Internet connection and a USB cable that carries data. AOA Internet access was verified on Linux Mint with a Galaxy S23 Ultra while USB debugging, Wi-Fi and mobile data were off. The Windows application and relay were tested in Wine. USB connectivity with a phone on native Windows is still unverified. [Release notes][release] · [SHA-256 checksums][checksums]

### Install and connect

1. **Android.** Open the APK on the phone. If Android asks, allow APK installation for the app you used to open the file, then install OpenReverseTether.
2. **Linux.** Open the DEB with your package installer and launch **OpenReverseTether** from the app menu. For the portable build, extract the archive and run `OpenReverseTether` from the extracted folder.
3. **Windows.** Extract the whole ZIP and start `OpenReverseTether.exe` from the extracted folder.
4. **Connect.** Plug in the unlocked phone. In the desktop app, choose **USB Accessory**, select the phone and click **Подключить** (Connect). Confirm the USB mode switch on the computer. Choose **OpenReverseTether AOA VPN** on Android if prompted, then approve the VPN request.
5. **Use and disconnect.** Open a website or app on the phone. You can turn off Wi-Fi and mobile data to check that the phone is using USB. To stop sharing, click **Отключить** (Disconnect) on the computer or use the Android VPN notification.

For **ADB Reverse**, enable USB debugging in Android’s Developer options and authorize your computer on the phone. Select **ADB Reverse** in the desktop app and connect. If the APK is missing, **Установить Android APK…** installs the bundled copy through ADB.

### Troubleshooting

| What you see | What to try |
| --- | --- |
| The phone does not appear | Unlock the phone, try a USB data cable, and plug directly into another USB port. If you selected ADB Reverse, check the USB debugging prompt on the phone. |
| USB Accessory does not connect on Linux | Reconnect the phone after installing the DEB so Linux can apply its USB access rules. If the device still is not recognized in USB Accessory mode, try ADB Reverse if your phone allows it. |
| Windows reports a USB driver error | Check for a compatible WinUSB driver on the accessory interface. See the [libusb Windows guide][winusb]. ADB Reverse is another option if Windows can see the debugging interface. |
| Android asks for permission, or VPN stays disconnected | Unlock the phone and accept the accessory and VPN prompts. If another VPN is active, disconnect it before trying again. |
| VPN is connected but websites do not load | Check that the computer itself can open a website. Reconnect the tunnel, then use **Проверить подключение** in the desktop app. |
| File transfer or Samsung DeX disappeared | USB Accessory uses a different USB mode. Stop the tunnel and reconnect the cable to return to the phone’s normal USB mode. |
| Android will not install the APK | Check that your Android version is supported and that the file is the APK from this release. An update requires the same signing certificate as the installed app. This APK can be installed alongside OpenReverseTether 0.1.3. |

## Русский

**OpenReverseTether даёт Android-телефону доступ в интернет через компьютер и USB-кабель.** Это удобно, если компьютер уже подключён к интернету, а на телефоне недоступен Wi-Fi, слабый мобильный сигнал или нужно сэкономить мобильный трафик. Приложение можно бесплатно скачать и использовать. Для работы не нужны root, учётная запись или внешний сервер-посредник.

### Как это работает

С вашего разрешения приложение создаёт на Android подключение VPN и направляет IPv4-трафик телефона к настольной программе по USB. Компьютер отправляет запросы в интернет через своё действующее подключение, например Wi-Fi или Ethernet.

- **USB Accessory** использует Android Open Accessory. На совместимом телефоне этот режим работает с выключенной USB-отладкой.
- **ADB Reverse** использует USB-отладку Android. Выберите этот режим, если USB Accessory недоступен, а телефон разрешает отладку.
- В настольном окне видны способ подключения, скорость и объём переданных данных. Кнопка **Проверить подключение** запускает диагностику, а **Сохранить отчёт…** экспортирует результат.

### Скачать и системные требования

Скачайте **APK для Android** и один пакет для компьютера. В настольных пакетах APK также лежит по пути `tools/OpenReverseTether.apk`.

| Устройство | Требования и доступность | Скачать |
| --- | --- | --- |
| Телефон или планшет Android | Android 8 или новее и USB с поддержкой передачи данных. Для режима USB Accessory нужна поддержка Android Open Accessory. | [APK для Android][apk] |
| Linux x86‑64 | DEB для совместимых систем Debian, Ubuntu и Linux Mint. Для переносимого архива нужны CPython 3.11–3.14, Tk и libusb. Для ADB Reverse также нужен ADB. | [Пакет DEB][deb] · [Переносимый архив][linux] |
| Windows 10 или 11 x64 | Переносимый ZIP с Python/Tk и ADB внутри. Для USB Accessory может потребоваться совместимый драйвер WinUSB на интерфейсе аксессуара. | [ZIP для Windows][windows] |

Понадобятся компьютер с интернетом и USB-кабель для передачи данных. Интернет через AOA проверен на Linux Mint и Galaxy S23 Ultra с выключенными USB-отладкой, Wi-Fi и мобильными данными. Окно и релей Windows проверены в Wine. Подключение телефона на компьютере с Windows ещё предстоит проверить. [Страница релиза][release] · [Контрольные суммы SHA-256][checksums]

### Установка и подключение

1. **Android.** Откройте скачанный APK. Если Android спросит разрешение на установку APK для приложения, которым вы открыли файл, подтвердите его и установите OpenReverseTether.
2. **Linux.** Откройте DEB в установщике пакетов, затем запустите **OpenReverseTether** из меню приложений. Если выбрали переносимую сборку, распакуйте архив и запустите `OpenReverseTether` из распакованной папки.
3. **Windows.** Распакуйте весь ZIP и запустите `OpenReverseTether.exe` из распакованной папки.
4. **Подключение.** Подключите разблокированный телефон. На компьютере выберите **USB Accessory**, укажите телефон и нажмите **Подключить**. Подтвердите смену режима USB. Если Android предложит выбрать приложение, откройте **OpenReverseTether AOA VPN** и подтвердите создание VPN.
5. **Проверка и отключение.** Откройте сайт или приложение на телефоне. Чтобы проверить доступ только по USB, можно выключить Wi-Fi и мобильные данные. Завершить подключение можно кнопкой **Отключить** на компьютере или через уведомление VPN на Android.

Для **ADB Reverse** включите USB-отладку в параметрах разработчика Android и подтвердите доступ для своего компьютера на телефоне. Затем выберите **ADB Reverse** в настольном окне и подключитесь. Если APK ещё не установлен, нажмите **Установить Android APK…**. Программа установит APK из пакета через ADB.

### Решение распространённых проблем

| Что происходит | Что проверить |
| --- | --- |
| Телефон не появляется в списке | Разблокируйте телефон, попробуйте кабель передачи данных и другой USB-порт без переходника. В режиме ADB Reverse проверьте, появился ли запрос доступа USB-отладки на телефоне. |
| USB Accessory не подключается в Linux | После установки DEB переподключите кабель, чтобы Linux применил правила доступа к USB. Если телефон по-прежнему не определяется через USB Accessory, попробуйте ADB Reverse при доступной USB-отладке. |
| Windows сообщает об ошибке драйвера | Проверьте драйвер WinUSB для интерфейса аксессуара. См. [руководство libusb для Windows][winusb]. Если Windows видит интерфейс USB-отладки, можно использовать ADB Reverse. |
| Android ждёт разрешения или VPN не подключается | Разблокируйте телефон и примите запросы аксессуара и VPN. Если на телефоне работает другой VPN, отключите его и повторите подключение. |
| VPN подключён, но сайты не открываются | Проверьте, открываются ли сайты на самом компьютере. Переподключите туннель и нажмите **Проверить подключение** в настольном окне. |
| Пропала передача файлов или Samsung DeX | USB Accessory переключает режим USB. Отключите туннель и переподключите кабель, чтобы вернуть обычный режим USB телефона. |
| Android не устанавливает APK | Проверьте версию Android и убедитесь, что скачали APK из этого релиза. Для обновления установленного приложения нужна совпадающая подпись. Этот APK можно установить рядом с OpenReverseTether 0.1.3. |

## Licenses / Лицензии

OpenReverseTether is provided free of charge under Apache-2.0. Third-party notices and licenses are included in the desktop packages.

OpenReverseTether распространяется бесплатно по лицензии Apache-2.0. Лицензии сторонних компонентов входят в настольные пакеты. [libusb 1.0.29][libusb]

[release]: https://github.com/wolflingEE/OpenReverseTether-releases/releases/tag/v2.0.0-beta.1
[apk]: https://github.com/wolflingEE/OpenReverseTether-releases/releases/download/v2.0.0-beta.1/OpenReverseTether-2.0.0-beta.1.apk
[deb]: https://github.com/wolflingEE/OpenReverseTether-releases/releases/download/v2.0.0-beta.1/OpenReverseTether-2.0.0-beta.1-linux-amd64.deb
[linux]: https://github.com/wolflingEE/OpenReverseTether-releases/releases/download/v2.0.0-beta.1/OpenReverseTether-2.0.0-beta.1-linux-x86_64.tar.gz
[windows]: https://github.com/wolflingEE/OpenReverseTether-releases/releases/download/v2.0.0-beta.1/OpenReverseTether-2.0.0-beta.1-windows-x64.zip
[checksums]: https://github.com/wolflingEE/OpenReverseTether-releases/releases/download/v2.0.0-beta.1/OpenReverseTether-2.0.0-beta.1-SHA256SUMS
[winusb]: https://github.com/libusb/libusb/wiki/Windows
[libusb]: https://github.com/libusb/libusb/releases/tag/v1.0.29
