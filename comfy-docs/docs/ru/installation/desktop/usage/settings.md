---
url: https://docs.comfy.org/ru/installation/desktop/usage/settings/
title: \u041d\u0430\u0441\u0442\u0440\u043e\u0439\u043a\u0438 Comfy Desktop - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:12.679959+00:00
---

# Настройки Comfy Desktop - ComfyUI

> Source: https://docs.comfy.org/ru/installation/desktop/usage/settings/

## На этой странице

Наверх

  * Открыть настройки рабочего стола
  * Настроить параметры
    * Включить бета-функции
  * Обновить Comfy Desktop
    * Разрешить обновлениям устанавливаться самостоятельно
    * Обновление из боковой панели
    * Проверить обновления самостоятельно
  * Выбрать общие папки и место установки
  * Настроить зеркала и аппаратное ускорение
    * Оставить кэш загрузок
  * Найти журнал приложения



Руководство по использованию

# Настройки Comfy Desktop

Копировать страницуКопировать страницу

Измените настройки Comfy Desktop: обновите приложение, выберите общие папки и расположение установки, настройте зеркала и кэш загрузок, а также найдите журнал приложения.

Копировать страницуКопировать страницу

Comfy Desktop запускает ваши сборки ComfyUI, а **Настройки рабочего стола** содержат параметры, которые применяются ко всем сборкам сразу: например, общие для всех сборок папки моделей или зеркало, которое используется при загрузке пакетов. Настройки отдельной сборки, такие как её собственные папки или аргументы запуска, находятся на странице этой сборки. Используйте **Настройки рабочего стола** , чтобы обновить Comfy Desktop, выбрать общие папки и место установки по умолчанию, настроить зеркала и кэш загрузок, включить функции БЕТА и найти журнал приложения.

## Открыть настройки рабочего стола

  * В нижней части **боковой панели** нажмите **Настройки рабочего стола**. В окне с запущенным ComfyUI можно также открыть **Меню** на **панели заголовка** и выбрать **Настройки рабочего стола**. См. [Как перемещаться по Comfy Desktop](https://docs.comfy.org/ru/installation/desktop/usage/overview#%D0%BD%D0%B0%D0%B9%D1%82%D0%B8-%D0%BD%D1%83%D0%B6%D0%BD%D1%8B%D0%B9-%D1%80%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB-%D0%B2-%D0%B1%D0%BE%D0%BA%D0%BE%D0%B2%D0%BE%D0%B9-%D0%BF%D0%B0%D0%BD%D0%B5%D0%BB%D0%B8), чтобы узнать о **боковой панели** и **панели заголовка**.

![Страница Builds с нумерацией: 1. Строка «Настройки рабочего стола» внизу боковой панели](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_00_menu.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=c97240c1f20f3c0debf36bdb40fcde7f)

  1. **Настройки рабочего стола** : открывает окно настроек для всего приложения.

В окне **Настройки рабочего стола** слева есть пять вкладок: **Preferences** , **Updates** , **Folders** , **Advanced** и **Logs**. Нажмите на вкладку, чтобы переключиться на неё.

## Настроить параметры

Вкладка **Preferences** задаёт язык приложения, страницу, которая открывается в новом окне, и поведение Comfy Desktop при закрытии окон или запуске сборок. ![Окно настроек рабочего стола с пронумерованными вкладками: 1 Preferences, 2 Updates, 3 Folders, 4 Advanced, 5 Logs; открыта вкладка Preferences с разделами Language, переключателями App behavior, Privacy и Community](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_01_preferences.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=09b8afb7b1bcaed10987864e58ed0e48)

  1. **Preferences**
  2. **Updates**
  3. **Folders**
  4. **Advanced**
  5. **Logs**


  * **Language** : язык Comfy Desktop. Выберите **English** или **简体中文**.

В разделе **App behavior** :

Параметр| По умолчанию| Что делает  
---|---|---  
**Start page**| **Home**|  Страница, которая открывается в новом окне Comfy Desktop: **Home** , **Builds** , **Apps** или **Assets**.  
**Open ComfyUI in a new window**|  Вкл.| Открывает ComfyUI в отдельном окне при запуске сборки. Если переключатель выключен, ComfyUI открывается в этом окне.  
**Confirm before closing a window**|  Выкл.| Запрашивает подтверждение перед закрытием окна, если это останавливает ComfyUI или завершает работу Comfy Desktop.  
**Warn before running multiple builds**|  Вкл.| Показывает предупреждение перед запуском ещё одной локальной сборки ComfyUI, пока другая выполняется или запускается.  
**Hide Cloud from the build picker**|  Выкл.| Скрывает строку Comfy Cloud из списка сборок на **Home**. Comfy Cloud продолжает работать, и вы можете снова выключить переключатель в любой момент.  
**Comfy Agent**|  On| Starts ComfyUI with Comfy Agent when it is available to you. Takes effect the next time you start ComfyUI. See [Get started with Comfy Agent](https://docs.comfy.org/ru/agent-tools/in-app-agent-installation).  
  
В разделе **Privacy** :

  * **Share anonymous usage telemetry** : отправляет анонимные данные об использовании. Переключатель остаётся включённым, пока вы его не выключите.
  * **Opt-in to beta features** : позволяет Comfy Desktop включать ранние функции ComfyUI в ваших сборках. См. Включить бета-функции.

В разделе **Community** карточка **Comfy Desktop** открывает [репозиторий Comfy Desktop на GitHub](https://github.com/Comfy-Org/Comfy-Desktop).

### Включить бета-функции

Когда **Opt-in to beta features** включён, вы помогаете тестировать функции ComfyUI до их выпуска. Пока переключатель включён, Comfy Desktop может добавлять один из этих аргументов запуска, когда запускает сборку на этом компьютере: `--enable-asset-hashing`, `--disable-assets` или `--enable-agent`. Аргумент добавляется только тогда, когда версия ComfyUI в сборке его поддерживает. Если вы уже задали этот аргумент или противоположный ему в аргументах запуска сборки, Comfy Desktop оставляет ваш вариант без изменений. Если вы никогда не меняли этот переключатель, он соответствует вашему ответу на **Help improve Comfy by sharing anonymous usage data.** при первоначальной настройке. Чтобы включить его:

  1. На вкладке **Preferences** включите **Opt-in to beta features**.
  2. Если переключатель не включается, сначала подтвердите согласие на обмен данными: выключите **Share anonymous usage telemetry** , затем включите его снова. После этого включите **Opt-in to beta features**.

Когда сборка запускается с бета-функцией, в её **строке заголовка** появляется уведомление **A beta feature is on** или **The beta is on**. Нажмите **Got it** , чтобы закрыть его, или **Settings** , чтобы открыть эту вкладку на переключателе бета-функций. Когда бета-функция отключена для сборки, уведомление сообщает **A beta feature is off** или **The beta is off**. Чтобы увидеть, какие аргументы добавила бета-функция, откройте [вкладку **Startup arguments**](https://docs.comfy.org/ru/installation/desktop/usage/build-startup-arguments#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D1%82%D1%8C-%D0%B0%D1%80%D0%B3%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0) сборки и нажмите плашку **+N beta**. В ней перечислены аргументы в разделах **Added for this session** или **Eligible for next launch** , а **Manage beta features** открывает эту вкладку на переключателе бета-функций.

## Обновить Comfy Desktop

Comfy Desktop проверяет обновления для себя через 2 секунды после запуска, а затем каждые 10 минут. В Comfy Desktop нельзя выбрать канал обновлений. Канал обновлений на странице сборки относится к ComfyUI в этой сборке: см. [Обновить ComfyUI](https://docs.comfy.org/ru/installation/desktop/usage/build-management#%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D1%8C-comfyui).

В Linux способ обновления Comfy Desktop зависит от того, что вы установили: пакет `.deb`, AppImage или сборку из исходного кода. См. [Обновление в Linux](https://docs.comfy.org/ru/installation/desktop/overview#install-comfy-desktop-for-your-os).

### Разрешить обновлениям устанавливаться самостоятельно

Параметр **Автоматически устанавливать обновления рабочего стола** на вкладке **Обновления** включён по умолчанию. Когда проверка находит обновление, Comfy Desktop скачивает и устанавливает его:

  * В macOS и Linux, когда вы выходите из Comfy Desktop.
  * В Windows, при следующем запуске Comfy Desktop.

Когда переключатель выключен, обновление устанавливается только после нажатия **Перезапустить и обновить**.

### Обновление из боковой панели

Когда для обновления требуется ваше действие, кнопка в нижней части **боковой панели** сообщает, какое действие выполнит, а рядом указана версия:

Кнопка| Когда отображается| Нажмите, чтобы  
---|---|---  
**Обновить рабочий стол**|  Доступно обновление, а параметр **Автоматически устанавливать обновления рабочего стола** выключен.| Открыть диалог **Доступно обновление рабочего стола**. Нажать **Скачать**.  
**Перезапустить для обновления**|  Обновление скачано и ожидает перезапуска.| Открыть диалог **Обновление рабочего стола готово**. Нажать **Перезапустить и обновить** , чтобы перезапустить приложение с обновлением.  
  
Кнопка скрыта, пока ничего не требуется. Если параметр **Автоматически устанавливать обновления рабочего стола** включён, обновление скачивается без кнопки в боковой панели, а его прогресс отображается на вкладке **Обновления**.

### Проверить обновления самостоятельно

  1. Откройте **Настройки рабочего стола** и нажмите вкладку **Обновления**.
  2. Нажмите **Проверить обновления**.
  3. Если на вкладке отображается **Доступно обновление** , нажмите **Скачать**.
  4. Когда на вкладке отображается **Обновление готово к установке** , нажмите **Перезапустить и обновить**.

Comfy Desktop перезапускается с обновлением. Обновление выполнено, когда на вкладке **Обновления** отображается **Comfy Desktop обновлён до последней версии** , а в поле **Установлено** указана скачанная версия. ![Вкладка «Обновления» с сообщением, что Comfy Desktop обновлён до последней версии, и установленной версией v1.2.1; пронумеровано: 1 строка состояния и установленная версия, 2 Проверить обновления, 3 Автоматически устанавливать обновления рабочего стола](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_02_updates.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=683ac1cf9950d014f737fd459160ab0f)

  1. **Comfy Desktop обновлён до последней версии** и **Установлено** : строка состояния и версия приложения, которая теперь запущена. Когда проверка находит обновление, вместо неё отображается **Доступно обновление**.
  2. **Проверить обновления** : запускает проверку сразу. Comfy Desktop также проверяет обновления самостоятельно: через 2 секунды после запуска, а затем каждые 10 минут.
  3. **Автоматически устанавливать обновления рабочего стола** : включён по умолчанию. См. Разрешить обновлениям устанавливаться самостоятельно.



## Выбрать общие папки и место установки

Общие папки позволяют каждой сборке использовать одни и те же модели, входы и выходы, поэтому вы скачиваете модель один раз, а не по одному разу для каждой сборки. Вкладка **Folders** задаёт эти папки и папку, в которую Comfy Desktop предлагает помещать создаваемые сборки. ![Вкладка Folders с нумерацией: 1 Default install location, 2 Shared folders, 3 строка папки с её путём, 4 Use for downloads и метка Downloads, 5 Add models folder, 6 Remove Comfy Desktop data](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_03_storage.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=b433115ca7a82577d3431ce5dccdff46)

  1. **Default install location** : родительская папка, которую Comfy Desktop предлагает при создании сборки. Её изменение не перемещает существующие сборки.
  2. **Shared folders** : единый список папок **Models** , **Input** и **Output**. Все сборки используют их по умолчанию. Чтобы изменить это для одной сборки, см. [Выбрать, какие папки использует сборка](https://docs.comfy.org/ru/installation/desktop/usage/build-folders#%D0%B2%D1%8B%D0%B1%D0%B5%D1%80%D0%B8%D1%82%D0%B5-%D0%BA%D0%B0%D0%BA%D0%B8%D0%B5-%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D1%82-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0).
  3. **Строка папки** : нажмите на путь, чтобы открыть папку, или нажмите на иконку папки, чтобы выбрать другую папку.
  4. **Use for downloads** и метка **Downloads** : строка моделей, в которую попадают загрузки. См. [Куда сохраняются загрузки](https://docs.comfy.org/ru/installation/desktop/usage/downloads#%D0%B3%D0%B4%D0%B5-%D1%81%D0%BE%D1%85%D1%80%D0%B0%D0%BD%D1%8F%D1%8E%D1%82%D1%81%D1%8F-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B8).
  5. **Add models folder** : добавляет ещё одну папку моделей, которую все сборки используют по умолчанию.
  6. **Remove Comfy Desktop data** : в macOS и Linux удаляет логи, кэши и временные файлы приложения перед его удалением. См. [удаление Comfy Desktop в macOS](https://docs.comfy.org/ru/installation/desktop/overview#uninstall-comfy-desktop) или [удаление оставшихся данных в Linux](https://docs.comfy.org/ru/installation/desktop/overview#uninstall-comfy-desktop).

Чтобы управлять общими папками моделей:

  * **Добавить папку моделей** : нажмите **Add models folder** и выберите папку.
  * **Выбрать, куда скачиваются модели** : в строке **Models** нажмите **Use for downloads**. После этого строка получит метку **Downloads**. Сборка может вместо этого выбрать собственную папку загрузки. См. [Куда сохраняются загрузки](https://docs.comfy.org/ru/installation/desktop/usage/downloads#%D0%B3%D0%B4%D0%B5-%D1%81%D0%BE%D1%85%D1%80%D0%B0%D0%BD%D1%8F%D1%8E%D1%82%D1%81%D1%8F-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B8).
  * **Удалить папку моделей** : нажмите меню **⋯** в строке, выберите **Remove** и подтвердите. Файлы остаются на диске. У папки с меткой **Downloads** нет меню **⋯** , поэтому сначала выберите другую папку загрузки. Строки **Input** и **Output** удалить нельзя.

По умолчанию папки такие:

Папка| macOS и Linux| Windows  
---|---|---  
**Default install location**| `~/ComfyUI-Installs`| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Installs`  
Общие **Models** , **Input** , **Output**| `~/ComfyUI-Shared/models`, `input`, `output`| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Shared\models`, `input`, `output`  
  
В Windows, если в вашей папке пользователя уже были `ComfyUI-Installs` или `ComfyUI-Shared`, Comfy Desktop продолжает использовать их. Если вы установили Comfy Desktop на диск, отличный от системного, папки находятся в `<drive>:\Comfy-Desktop`.

## Настроить зеркала и аппаратное ускорение

Если в вашем регионе загрузки с pypi.org или github.com идут медленно, укажите зеркало для Comfy Desktop на вкладке **Advanced**. ![Вкладка Advanced с нумерацией: 1 URL зеркала PyPI, 2 Use Chinese mirrors \(Git & PyPI\), 3 Use hardware acceleration, 4 Cache](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_04_advanced.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=a7c7c0f6eb763ae5322388de52e25e2f)

  1. **PyPI mirror URL** : индекс пакетов Python, например `https://mirrors.aliyun.com/pypi/simple/`. Comfy Desktop устанавливает пакеты Python из этого индекса, а pypi.org использует как дополнительный. По умолчанию поле пустое.
  2. **Use Chinese mirrors (Git & PyPI)**: по умолчанию выключено. Когда параметр включён, репозитории Git клонируются с gitcode.com вместо github.com, а пакеты Python берутся с mirrors.aliyun.com и mirrors.cloud.tencent.com вместо pypi.org. Если язык приложения китайский, этот переключатель находится на вкладке **Preferences** в разделе **App behavior**. Если язык системы китайский, при установке также появляется запрос **Enable Chinese mirrors?**.
  3. **Use hardware acceleration** : включено по умолчанию. Использует GPU для отрисовки Comfy Desktop. Чтобы изменение вступило в силу, перезапустите Comfy Desktop.
  4. **Cache** : папка, в которую Comfy Desktop скачивает пакет ComfyUI при установке сборки Standalone. См. Оставить кэш загрузок.



### Оставить кэш загрузок

При установке сборки Standalone Comfy Desktop скачивает пакет ComfyUI в папку кэша, указанную в разделе **Cache** на вкладке **Advanced**. По умолчанию эта папка называется `download-cache`. Если установить тот же пакет повторно, установка показывает **Using cached download** и пропускает загрузку. В этой папке Comfy Desktop хранит только самый новый пакет. Когда загрузка завершается, приложение удаляет остальные подпапки внутри папки кэша, поэтому не храните там ничего другого. Нажмите на иконку папки, чтобы выбрать другую папку.

## Найти журнал приложения

Журнал приложения фиксирует действия Comfy Desktop, включая вывод при установке или запуске сборки. Приложите его, когда сообщаете о проблеме в [трекере проблем Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop/issues). ![Вкладка Logs с нумерацией: 1 Diagnostics, 2 Open logs folder](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_05_logs.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=c913924ad2c73e1f2ec9d8e590832589)

  1. **Diagnostics** : раздел с инструментами для сообщения о проблеме с Comfy Desktop.
  2. **Open logs folder** : открывает папку, в которой хранится журнал приложения.

В папке хранится `app.log` текущего сеанса. При каждом запуске, а также когда размер `app.log` превышает 5 МБ, Comfy Desktop переименовывает старый файл в `app.log_<timestamp>.log` и хранит до 50 таких файлов. Выберите файл из сеанса, в котором произошла проблема.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/desktop/usage/settings.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/desktop/usage/settings)

[Загрузки](https://docs.comfy.org/ru/installation/desktop/usage/downloads)[Тесты производительности](https://docs.comfy.org/ru/installation/desktop/usage/performance-tests)
