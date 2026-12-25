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

1. Для Windows-сборки 1.27 требуется [.NET 8 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/8.0). Это устаревшая зависимость данной бета-версии; используйте её для тестирования, а не для повседневной работы.
2. Скачайте ZIP для Windows x64 из [последнего релиза](https://github.com/Salt2221/Seda-Browser/releases/latest) и полностью распакуйте архив.
3. Откройте `Start SEDA Browser.cmd`. В Windows-сборке 1.27 штатный запуск уже включает экспериментальный SEDA Engine: файл запуска содержит `--owned-engine`. Отдельно передавать этот параметр не требуется.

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

SEDA Browser is a beta web browser for Android and Windows x64. Android includes tab groups and page previews. Windows includes a keyboard-driven tab switcher. Android uses the system WebView by default. In the Windows 1.27 beta, the bundled `Start SEDA Browser.cmd` launcher already enables the experimental Rust-based SEDA Engine. The Windows ZIP requires .NET 8 Desktop Runtime x64 as a legacy beta prerequisite. On Android, try SEDA Engine from the page menu. Use the public release page to download signed Android APKs or the Windows ZIP and verify the file with SHA-256. [Project website](https://sedainnovations.ru/browser-en.html) · [Latest release](https://github.com/Salt2221/Seda-Browser/releases/latest)
