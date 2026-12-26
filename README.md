# OpenReverseTether

[English](#english) · [Русский](#русский)

## English

OpenReverseTether shares a computer’s Internet connection with an Android phone over a USB cable. USB Accessory mode uses Android Open Accessory and does not require USB debugging. ADB Reverse is available as an alternative. The app forwards IPv4 traffic locally without Android root, an account, or an external relay service.

### Downloads

Open [Release v2.0.0-beta.1](https://github.com/wolflingEE/OpenReverseTether-releases/releases/tag/v2.0.0-beta.1) and download the asset for your platform.

| Platform | Asset |
| --- | --- |
| Android 8 or later | `OpenReverseTether-2.0.0-beta.1.apk` |
| Debian, Ubuntu or Linux Mint, x86-64 | `OpenReverseTether-2.0.0-beta.1-linux-amd64.deb` |
| Linux x86-64, portable | `OpenReverseTether-2.0.0-beta.1-linux-x86_64.tar.gz` |
| Windows 10 or 11, x64, portable | `OpenReverseTether-2.0.0-beta.1-windows-x64.zip` |

Install the APK on the phone. On Linux launch **OpenReverseTether** from the app menu or from the extracted portable folder. On Windows extract the whole ZIP and start `OpenReverseTether.exe`. Select **USB Accessory**, connect the phone with a data cable, and approve the accessory and VPN prompts on Android. Windows AOA may require [a compatible WinUSB driver on the accessory interface](https://github.com/libusb/libusb/wiki/Windows).

USB Accessory and HTTPS were tested on Linux Mint with a Galaxy S23 Ultra, with USB debugging, Wi-Fi and mobile data disabled. The Linux portable build uses CPython 3.11–3.14, Tk, and libusb. The Windows window, AOA executable and relay were smoke-tested in Wine. USB connectivity with a phone on native Windows remains unverified. The APK upgrades the previously signed AOA VPN test app and can be installed alongside OpenReverseTether 0.1.3.

## Русский

OpenReverseTether передаёт интернет с компьютера на Android по USB. Режим **USB Accessory** использует Android Open Accessory и работает без USB-отладки. Также доступен **ADB Reverse**. Приложение передаёт трафик IPv4 локально, без root, регистрации и внешних серверов-посредников.

### Загрузка

Откройте [релиз v2.0.0-beta.1](https://github.com/wolflingEE/OpenReverseTether-releases/releases/tag/v2.0.0-beta.1) и скачайте файл для своей платформы.

| Платформа | Файл |
| --- | --- |
| Android 8 и новее | `OpenReverseTether-2.0.0-beta.1.apk` |
| Debian, Ubuntu или Linux Mint, x86-64 | `OpenReverseTether-2.0.0-beta.1-linux-amd64.deb` |
| Linux x86-64, переносимая версия | `OpenReverseTether-2.0.0-beta.1-linux-x86_64.tar.gz` |
| Windows 10 или 11, x64, переносимая версия | `OpenReverseTether-2.0.0-beta.1-windows-x64.zip` |

Установите APK на телефон. В Linux запустите **OpenReverseTether** из меню приложений или из распакованного архива. В Windows распакуйте весь ZIP и запустите `OpenReverseTether.exe`. Выберите **USB Accessory**, подключите телефон кабелем передачи данных, затем подтвердите доступ к аксессуару и VPN на Android. Для AOA в Windows может понадобиться [совместимый драйвер WinUSB для интерфейса аксессуара](https://github.com/libusb/libusb/wiki/Windows).

Режим USB Accessory и HTTPS проверены на Galaxy S23 Ultra под Linux Mint с выключенными USB-отладкой, Wi-Fi и мобильными данными. Для переносимой Linux-сборки нужны CPython 3.11–3.14, Tk и libusb. Окно Windows, утилита AOA и релей запускались в Wine. Подключение телефона на физической Windows ещё не проверялось. APK обновляет ранее подписанный тестовый клиент AOA VPN и устанавливается рядом с OpenReverseTether 0.1.3.

## Licenses / Лицензии

OpenReverseTether and the modified Gnirehtet relay use Apache-2.0. Third-party notices and license texts ship inside the desktop packages. The Windows archive includes the unmodified libusb 1.0.29 DLL. Its corresponding source and license are available on the [official libusb GitHub release page](https://github.com/libusb/libusb/releases/tag/v1.0.29).
