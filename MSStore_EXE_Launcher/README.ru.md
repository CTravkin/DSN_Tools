# MSStore EXE Launcher

[English](README.md) · **Русский** · [DSN Tools](../README.ru.md)

Утилита создает автономный EXE для запуска пакетного приложения Windows. Такой файл можно выбрать в программе, которая принимает путь к EXE и не умеет открывать записи `shell:AppsFolder`.

## Функции

| Лаунчер | Что происходит при запуске |
|---|---|
| Пакетное приложение | Windows Shell открывает приложение по зарегистрированному идентификатору AUMID |
| Окно | Лаунчер активирует первое подходящее окно или запускает программу |
| Область уведомлений | Если окна нет, лаунчер вызывает команду из меню иконки. Если нет и иконки, он запускает программу |

## Системные требования

Windows 10 или 11. Для сборки нужны Windows PowerShell 5.1 и компилятор C# из .NET Framework в `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319` или `Framework\v4.0.30319`. Для собственной иконки нужен файл `.ico`.

## Использование

Каждая команда сборки создает один EXE. Параметры запуска встраиваются в файл и доступны для чтения, поэтому передавать в них секреты нельзя. Замена существующего файла требует `-Force`.

### Пакетное приложение

В каталоге `MSStore_EXE_Launcher` выполнить `Get-StartApps`. Скопировать точный AUMID в `-AppId` и указать путь для результата. Для стандартной иконки достаточно убрать `-IconPath`.

```powershell
Get-StartApps
.\Build-Launcher.ps1 `
  -AppId 'Example.Package_123!App' `
  -OutputPath "$env:USERPROFILE\Desktop\Example.exe" `
  -IconPath 'C:\Path\Example.ico'
```

Если зарегистрированное имя уникально, подойдет и `-AppName`. Для проверки без запуска приложения созданный EXE принимает `--print-aumid`.

```powershell
.\Build-Launcher.ps1 -AppName 'Exact registered name' -OutputPath '.\Example.exe'
```

### Окно и область уведомлений

В [Extras](Extras/) находятся два дополнительных сборщика для обычных приложений. Оба лаунчера выводят настройки по `--print-config`.

<details>
<summary>Активация существующего окна</summary>

Фильтры `WindowClass` и `WindowTitle` необязательны. Для поиска среди скрытых окон предусмотрен `-IncludeHiddenWindow`.

```powershell
.\Extras\Desktop_EXE_Launcher\Build-DesktopLauncher.ps1 `
  -TargetPath '%LOCALAPPDATA%\Example\Example.exe' `
  -ProcessName 'Example' `
  -WindowClass 'ExampleWindowClass' `
  -WindowTitle 'Example' `
  -Arguments '--profile default' `
  -OutputPath '.\Example Desktop.exe'
```

</details>

<details>
<summary>Вызов команды из меню иконки</summary>

Нужны точные имена иконки и команды в UI Automation на языке интерфейса. Лаунчер ищет иконку только в областях уведомлений Windows, выбирает ближайший подходящий пункт меню и возвращает указатель на место.

```powershell
.\Extras\Tray_EXE_Launcher\Build-TrayLauncher.ps1 `
  -TargetPath '%LOCALAPPDATA%\Example\Example.exe' `
  -ProcessName 'Example' `
  -TrayIconName 'Example' `
  -TrayMenuItemName 'Open' `
  -OutputPath '.\Example Tray.exe'
```

</details>

### Обновление и удаление

Для изменения настроек нужно пересобрать EXE. Для удаления достаточно удалить файл. Лаунчер не хранит отдельного состояния.

### Устранение неполадок

Если имя неоднозначно, нужно указать `-AppId`. Сборщик проверяет формат AUMID.

| Код EXE | Значение |
|---|---|
| `0` | Команда выполнена. Для пакетного приложения подтверждается передача запроса Windows Shell |
| `1` | Ошибка запуска |
| `2` | Целевая программа не найдена (окно и область уведомлений) |
| `3` | Windows отклонила перевод окна на передний план |
| `4` | Сбой команды в области уведомлений или последующей активации. Стоит проверить имена UI Automation |

## Разработка

### Проверка

Тесты собирают все три варианта и проверяют настройки и выбор действия. Запуск установленного приложения и взаимодействие с реальной иконкой проверяются отдельно.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tests\Test-LauncherBuilders.ps1
```
