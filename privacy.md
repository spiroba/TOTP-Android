# Политика конфиденциальности

TOTP Аутентификатор для Android, версия 2.2. Пакет com.spiro.totp.

Коды создаются на устройстве. Имена сервисов, подписи аккаунтов, порядок и настройки хранятся локально. Ключи TOTP защищены с помощью Android Keystore. Для проверки владельца используется системное окно Android. Приложение не получает ваш PIN или биометрические данные.

Камера нужна только для сканирования QR. Можно выбрать отдельное изображение системным диалогом или ввести ключ вручную. Распознавание выполняется на устройстве. Кадры камеры не сохраняются приложением.

При копировании одноразовый код помещается в системный буфер обмена. Приложение помечает запись как конфиденциальную и пытается убрать свою запись через 30 секунд или при возврате. Системные ограничения, закрытие процесса и сторонние клавиатуры могут влиять на доступность записи.

Вы выбираете, где хранить зашифрованную копию и как её передавать. Если выбран облачный диск или мессенджер, данные обрабатываются этим сервисом по его правилам. Файлы для отправки временно хранятся в кеше. Приложение удаляет их примерно через час либо при следующем запуске после этого срока. Не передавайте пароль вместе с копией. Без него восстановить содержимое нельзя.

Сначала удалённые аккаунты попадают в корзину. Чтобы удалить запись с телефона окончательно, удалите её из корзины. При очистке данных приложения удаляется локальное хранилище. Отдельно сохранённые копии нужно удалить самостоятельно.

На телефоне можно вести счётчики добавлений аккаунтов, копирований кодов, сохранений и восстановлений. Сохраняются только общие числа и выбор для предложения оценки. Имена, ключи, сами коды и время действий в статистику не попадают. Счётчики можно сбросить или отключить в настройках. Приложение не передаёт их разработчику или другим сервисам.

В версии 2.2 нет рекламы и разрешения на доступ в интернет. Проверка обновлений открывает страницу приложения в RuStore. Внешние ссылки открываются в магазине или браузере по вашему выбору. Эти приложения обрабатывают данные по собственным правилам.

Для связи с разработчиком используйте spiro.boris@yandex.ru. Не отправляйте ключи, файлы копий, QR, пароли и одноразовые коды.

---

## Версия 2.1 / Version 2.1

# Privacy Policy

**Last updated: July 5, 2026**

## Introduction

TOTP Authenticator ("the App") is committed to protecting your privacy. This Privacy Policy explains how we handle your information when you use our application.

## Data Collection

### What We Do NOT Collect

- We do **not** collect any personal information ourselves
- We do **not** track your usage or behavior
- We do **not** use analytics services
- We do **not** have access to your accounts or secrets
- Your TOTP secrets and account list are **never** shared with anyone, including the advertising network

### What Stays On Your Device

All data is stored **locally on your device only**:

- **TOTP Secrets**: Encrypted using AES-256 and stored in Android Keystore
- **Account Metadata**: Service names, account names stored in local database
- **App Settings**: Theme preferences, biometric settings

## Data Security

Your security is our priority:

- All TOTP secrets are encrypted using AES-256-GCM encryption
- Encryption keys are stored in Android Keystore (hardware-backed when available)
- TOTP secrets, codes and account data are never transmitted over the internet
- No cloud sync or backup to external servers

## Permissions

The App requests the following permissions:

| Permission              | Purpose                               |
| ----------------------- | ------------------------------------- |
| Camera                  | Scanning QR codes to add accounts     |
| Biometric               | Optional app lock feature             |
| Vibrate                 | Haptic feedback when copying codes    |
| Internet, network state | Loading ads (see "Advertising" below) |

Camera, biometric and vibrate permissions are optional and the app functions without them.

## Data Backup

- Android system backup is **disabled** for security
- Your TOTP secrets are never included in device backups
- You are responsible for keeping backup codes provided by services

## Advertising

The App shows ads served by the **VK Advertising Network (VK Ad SDK / myTarget)** operated by VK (LLC "VK", Russia). To serve and measure ads, the SDK may process:

- Advertising identifier (Google Advertising ID)
- IP address and approximate (coarse) location derived from it
- Device information (model, OS version, screen size, language)
- Basic app information (package name, app version)

**Personalized ads are shown only with your consent.** On first launch the App asks whether you allow personalized ads. If you decline, ads are still shown, but the SDK is instructed not to collect or transmit personal data (`user consent = false`). You can change your choice at any time in **Settings → Personalized ads**.

Your TOTP secrets, one-time codes and account list are never available to the advertising SDK.

For details, see the myTarget privacy policy: https://target.my.com/policy/privacy

## Third-Party Services

Apart from the advertising network described above, the App does not use any third-party services or analytics.

## Children's Privacy

The App does not knowingly collect information from children under 13.

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be reflected in the "Last updated" date.

## Contact

If you have questions about this Privacy Policy, please contact us at:

**Email**: spiro.boris@yandex.ru

---

# Политика конфиденциальности

**Последнее обновление: 5 июля 2026**

## Введение

TOTP Аутентификатор ("Приложение") заботится о защите вашей конфиденциальности. Эта политика объясняет, как мы обращаемся с вашей информацией.

## Сбор данных

### Что мы НЕ собираем

- Мы сами **не** собираем личную информацию
- Мы **не** отслеживаем использование приложения
- Мы **не** используем сервисы аналитики
- Мы **не** имеем доступа к вашим аккаунтам или секретам
- Ваши TOTP-секреты и список аккаунтов **никогда** не передаются никому, включая рекламную сеть

### Что остаётся на вашем устройстве

Все данные хранятся **только локально на вашем устройстве**:

- **TOTP секреты**: Зашифрованы AES-256 и хранятся в Android Keystore
- **Метаданные аккаунтов**: Названия сервисов и аккаунтов в локальной базе
- **Настройки**: Тема оформления, настройки биометрии

## Безопасность данных

- Все TOTP секреты зашифрованы с помощью AES-256-GCM
- Ключи шифрования хранятся в Android Keystore
- TOTP-секреты, коды и данные аккаунтов не передаются через интернет
- Нет синхронизации с облаком

## Разрешения

| Разрешение               | Назначение                              |
| ------------------------ | --------------------------------------- |
| Камера                   | Сканирование QR-кодов                   |
| Биометрия                | Опциональная блокировка приложения      |
| Вибрация                 | Обратная связь при копировании кодов    |
| Интернет, состояние сети | Загрузка рекламы (см. раздел «Реклама») |

## Реклама

Приложение показывает рекламу **Рекламной сети VK (VK Ad SDK / myTarget)**, оператор — ООО «ВК» (Россия). Для показа и учёта рекламы SDK может обрабатывать:

- Рекламный идентификатор (Google Advertising ID)
- IP-адрес и определяемое по нему примерное местоположение
- Сведения об устройстве (модель, версия ОС, размер экрана, язык)
- Базовые сведения о приложении (имя пакета, версия)

**Персонализированная реклама показывается только с вашего согласия.** При первом запуске приложение спрашивает, разрешаете ли вы персонализированную рекламу. При отказе реклама показывается, но SDK получает указание не собирать и не передавать персональные данные. Изменить выбор можно в любой момент: **Настройки → Персонализированная реклама**.

Ваши TOTP-секреты, одноразовые коды и список аккаунтов рекламному SDK недоступны.

Подробнее — в политике конфиденциальности myTarget: https://target.my.com/policy/privacy

## Резервное копирование

- Системное резервное копирование Android **отключено**
- Ваши TOTP секреты не включаются в резервные копии устройства
- Сохраняйте резервные коды, предоставляемые сервисами

## Контакты

По вопросам конфиденциальности: **spiro.boris@yandex.ru**
