# SEDA Browser

**SEDA Browser** — браузер для Android и Windows x64. На Android можно группировать вкладки и узнавать страницы по миниатюрам. На Windows можно искать открытые вкладки по названию или адресу и переключаться между ними с клавиатуры. Собственный **SEDA Engine** на Rust доступен для тестирования на обеих платформах.

[Официальный сайт проекта](https://sedainnovations.ru/browser.html) · [Скачать последнюю бета-версию](https://github.com/Salt2221/Seda-Browser/releases/latest) · [Сообщить об ошибке](https://github.com/Salt2221/Seda-Browser/issues/new)

Здесь публикуются готовые сборки и списки изменений. Исходный код браузера закрыт.

## Установка

### Android

1. Откройте [последний релиз](https://github.com/Salt2221/Seda-Browser/releases/latest) и скачайте файл с расширением `.apk`. Нужен Android 7.0 или новее и устройство на arm64-v8a либо x86_64.
2. Откройте скачанный файл и подтвердите установку в Android. При обновлении устанавливайте новый APK поверх предыдущей версии.
3. Для повседневного просмотра в этой сборке используется Android System WebView. Чтобы попробовать SEDA Engine, откройте сайт и выберите **«Открыть в SEDA Engine · эксперимент»** в меню браузера.

### Windows x64

1. Установите [.NET 8 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
2. Скачайте ZIP для Windows x64 из [последнего релиза](https://github.com/Salt2221/Seda-Browser/releases/latest) и полностью распакуйте архив.
3. Откройте `Start SEDA Browser.cmd`. Для запуска экспериментального SEDA Engine в версии 1.27 передайте `--owned-engine`, как указано в описании релиза.

## Интерфейс

| Android | Windows |
| --- | --- |
| <img src="docs/screenshots/android-tabs-v1.16.png" alt="Карточки вкладок и групп на Android" width="270"> | <img src="docs/screenshots/windows-tab-search-v1.16.png" alt="Диалог поиска по открытым вкладкам на Windows" width="280"> |
| Обзор вкладок с миниатюрами страниц и групп. | Поиск по открытым вкладкам. Стрелки выбирают результат, Enter открывает его. |

Снимки сделаны в бета-версии 1.16.

## Движок и совместимость

SEDA Engine использует Rust для обработки HTML, стилей и расчёта макета страницы, QuickJS-NG для выполнения JavaScript и нативную отрисовку интерфейса. Android-приложение написано на Kotlin, Windows-интерфейс использует WPF.

Экспериментальный движок поддерживает часть современных веб-возможностей. Полноценная работа сложных веб-приложений и видеосервисов ещё проверяется. Если нашли проблему, укажите версию браузера, платформу, адрес сайта и шаги, по которым её можно повторить.

## Проверка скачанного файла

Откройте страницу своей версии в [GitHub Releases](https://github.com/Salt2221/Seda-Browser/releases) и сравните SHA-256 скачанного файла со значением в описании релиза или в разделе **Assets**.

- Windows PowerShell: `Get-FileHash -Algorithm SHA256 "путь-к-файлу"`
- Linux: `sha256sum "путь-к-файлу"`
- macOS: `shasum -a 256 "путь-к-файлу"`

## English

SEDA Browser is a beta web browser for Android and Windows x64. Android includes tab groups and page previews. Windows includes a keyboard-driven tab switcher. Android uses the system WebView by default. For Windows release 1.27, pass `--owned-engine` to launch the experimental Rust-based SEDA Engine; on Android, try it from the page menu. Use the public release page to download signed Android APKs or the Windows ZIP and verify the file with SHA-256. [Project website](https://sedainnovations.ru/browser.html) · [Latest release](https://github.com/Salt2221/Seda-Browser/releases/latest)
