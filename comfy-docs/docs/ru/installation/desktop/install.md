---
url: https://docs.comfy.org/ru/installation/desktop/install/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c Comfy Desktop - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:03.991488+00:00
---

# Установить Comfy Desktop - ComfyUI

> Source: https://docs.comfy.org/ru/installation/desktop/install/

## На этой странице

Наверх

  * Скачать Comfy Desktop
  * Установить Comfy Desktop для вашей ОС
  * Подтвердить экран настройки
    * Оставить существующие сборки или мигрировать
  * Наблюдать за установкой на Home
  * Открыть Comfy Cloud в Comfy Desktop
    * Пропустить локальную установку и перейти на Home
    * Войти и открыть Comfy Cloud
  * Открыть ComfyUI
  * Удалить Comfy Desktop
  * Устранение неполадок



Comfy Desktop

# Установить Comfy Desktop

Копировать страницуКопировать страницу

Скачайте Comfy Desktop для macOS, Windows или Linux, подтвердите настройку при первом запуске, установите и при необходимости удалите приложение.

Копировать страницуКопировать страницу

Comfy Desktop: приложение, которое устанавливает и запускает ComfyUI за вас. На этой странице описано, как установить его на компьютер и как удалить.

## Скачать Comfy Desktop

На странице загрузки доступен установщик для Windows, macOS и Linux.

  1. Перейдите на [comfy.org/download](https://comfy.org/download).
  2. Нажмите **DOWNLOAD DESKTOP**. Кнопка скачивает установщик для операционной системы, которую определит страница. Имя установщика отображается под текстом кнопки.
  3. Чтобы выбрать другой установщик, нажмите стрелку (**All installers**) рядом с кнопкой, а затем выберите установщик. В списке доступны **Windows x64** , **Windows ARM64 (NVIDIA only)** , **macOS (Apple Silicon)** и **Linux x64 (AppImage)**. ![Кнопка DOWNLOAD DESKTOP, под текстом которой указано macOS \(Apple Silicon\), и открытый ниже список All installers с пунктами Windows x64, Windows ARM64 \(NVIDIA only\), macOS \(Apple Silicon\) и Linux x64 \(AppImage\)](https://mintcdn.com/dripart/wAHuujrGBCdG2NB1/images/desktop/installation/comfy-desktop-install.png?fit=max&auto=format&n=wAHuujrGBCdG2NB1&q=85&s=7ab11e63e89bf6a5055b9ad8f983d4e0)



## Установить Comfy Desktop для вашей ОС

Выберите вкладку своей операционной системы, проверьте требования и установите скачанный файл.

  * Windows

  * macOS

  * Linux




**Системные требования**

  * Windows 10 или более поздняя версия, x64 или ARM64.
  * Рекомендуется выделенный GPU NVIDIA или AMD, но это не обязательно. На ARM64 локальные сборки требуют GPU NVIDIA.
  * Не менее 4.85 ГБ свободного места на диске для каждой сборки.

**Установка**

  1. Запустите скачанный установщик `.exe` и следуйте его подсказкам.
  2. Откройте Comfy Desktop из меню **Пуск** или с ярлыка на рабочем столе. ![Установщик Comfy Desktop, запущенный в Windows](https://mintcdn.com/dripart/cAVuyhdaebQHS2CS/images/desktop/installation/windows_1_install.png?fit=max&auto=format&n=cAVuyhdaebQHS2CS&q=85&s=2f32d2b272b240371c7b2290343cf400)



**Системные требования**

  * macOS 13 (Ventura) или более поздняя версия.
  * Mac с процессором Apple silicon (M1 или новее).
  * Не менее 4.85 ГБ свободного места на диске для каждой сборки.

**Установка**

  1. Откройте скачанный файл `.dmg`.
  2. Перетащите **Comfy Desktop** в папку **Applications**.
  3. Откройте Comfy Desktop из Launchpad или Spotlight. ![Образ диска Comfy Desktop в macOS с номерами: 1 — приложение Comfy Desktop, 2 — папка Applications](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/mac_1_install.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=7bec1c23537b26dc4a14098db62c5a78)
  4. **Comfy Desktop** : приложение на образе диска.
  5. **Applications** : перетащите приложение на эту папку, чтобы установить его.

Если при первом открытии macOS показывает предупреждение о безопасности, откройте **System Settings** > **Privacy & Security** и нажмите **Open Anyway**.

**Системные требования**

  * Linux на x64. Рекомендуется Ubuntu 22.04 или более поздняя версия.
  * Рекомендуется выделенный GPU NVIDIA или AMD, но это не обязательно.
  * Не менее 4.85 ГБ свободного места на диске для каждой сборки.

На странице загрузки предлагается AppImage. Пакет `.deb` для Debian и Ubuntu также доступен по [универсальной ссылке для скачивания](https://dl.todesktop.com/241130tqe9q3y), которая определяет вашу платформу.**Установка пакета .deb**
    
    
     sudo apt install ./*.deb
    

Пакет устанавливает Comfy Desktop в `/opt/Comfy Desktop` и добавляет источник APT, поэтому новые выпуски приходят с обычными обновлениями системы (`sudo apt update` и `sudo apt upgrade`). В Ubuntu 24.04 и более поздних он также устанавливает профиль AppArmor, чтобы работала песочница Electron. Если вы установили пакет на Ubuntu 22.04, а затем обновились до 24.04, выполните `sudo apt reinstall comfyui-desktop-2`, чтобы добавить профиль.**Запуск AppImage**

  1. Установите FUSE 2, который нужен AppImage. В Ubuntu 24.04 и более поздних выполните `sudo apt install libfuse2t64`. В Ubuntu 22.04 выполните `sudo apt install libfuse2`.
  2. Сделайте файл исполняемым и запустите его:
         
         chmod +x ./*.AppImage
         ./*.AppImage
         


AppImage обновляется, заменяя файл, который вы запустили, поэтому храните его в папке, доступной для записи вашей учётной записи. Если он не запускается из-за того, что ваш дистрибутив блокирует песочницу Electron, запустите его с флагом `--no-sandbox`. Этот флаг отключает песочницу для всех процессов, поэтому используйте его только тогда, когда обычный запуск не удаётся.

Сборка и запуск из исходников

Для разработки запускайте Comfy Desktop из его [репозитория](https://github.com/Comfy-Org/Comfy-Desktop#development). Вам нужны Node.js 24, pnpm 10 через Corepack, `build-essential` и `git`.
    
    
    sudo apt install build-essential git
    nvm install 24 && nvm use 24
    corepack enable
    git clone https://github.com/Comfy-Org/Comfy-Desktop.git
    cd Comfy-Desktop
    pnpm run init
    ./linux-dev.sh
    

Копия из репозитория не обновляется сама. Чтобы обновить её, выполните `git pull` и `pnpm run init`, а затем снова запустите `./linux-dev.sh`.

Затем откройте Comfy Desktop. При первом запуске он открывает экран настройки.

Китайская страница загрузки, [comfy.org/zh-CN/download](https://comfy.org/zh-CN/download), предлагает те же установщики. На её кнопке написано **下载桌面版**. Чтобы скачать файлы ComfyUI с зеркал в Китае, см. Подтвердить экран настройки.

## Подтвердить экран настройки

При первом запуске Comfy Desktop открывает экран настройки. Его заголовок: **Install ComfyUI on this Mac** в macOS, **Install ComfyUI on this PC** в Windows и **Install ComfyUI on this computer** в Linux. Ничего не скачивается, пока вы не нажмёте **Install**. ![Экран настройки с заголовком Install ComfyUI on this Mac, пронумерованы: 1 карточка Detected для Apple M4 с кнопкой Change, 2 Hardware, 3 Version, 4 Location, 5 размер загрузки рядом с Install; три флажка не отмечены](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/comfy-desktop-first-time.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=45d62e8e69ae70bb867f1e78205bc3d8)

  1. **Detected**
  2. **Hardware**
  3. **Version**
  4. **Location**
  5. **Download size**

Comfy Desktop подбирает настройки для вашего компьютера. Проверьте их перед установкой:

  * **Detected** : панель вверху показывает GPU или процессор, которые нашёл Comfy Desktop, и объём их памяти.
  * **Hardware** : оборудование, под которое сделана сборка. **No GPU acceleration** означает, что ComfyUI работает на вашем процессоре.
  * **Version** : версия ComfyUI и её канал выпуска, например **Stable**.
  * **Location** : папка, в которую устанавливается сборка, и свободное место на этом диске.

Рядом с **Install** экран настройки показывает размер загрузки. Наведите указатель на иконку информации рядом с ним, чтобы увидеть, сколько места на диске нужно для установки. Чтобы выбрать другие настройки, нажмите **Change** , измените их на экране **Change setup** и нажмите **Save changes**.

При первой установке оставьте настройки, которые выбрал Comfy Desktop. В разделе [Сборки](https://docs.comfy.org/ru/installation/desktop/usage/instance-management) описаны все настройки, которые можно изменить.

Чтобы установить:

  1. Отметьте **I agree to the EULA and Terms of Service.** Нажмите **EULA** или **Terms of Service** , чтобы прочитать любой из них.
  2. Нажмите **Install**.

Два других флажка необязательны:

  * **Help improve Comfy by sharing anonymous usage data** : отправляет анонимные данные об использовании. **Learn more** открывает политику конфиденциальности.
  * **Opt-in to beta features and help test what ships next** : позволяет Comfy Desktop включать ранние функции ComfyUI в сборках на этом компьютере. Его можно включить только тогда, когда включён обмен данными.

Если вы нажмёте **Install** , не отметив флажок условий, рядом с ним появится **Agree to install.**

Если Comfy Desktop работает на китайском языке, после нажатия **Install** он спросит **Enable Chinese mirrors?**. **Enable mirrors** скачивает с `gitcode.com`, `mirrors.aliyun.com` и `mirrors.cloud.tencent.com`. **Not now** оставляет `github.com` и `pypi.org`.

### Оставить существующие сборки или мигрировать

  * **Use my builds** : появляется рядом с **Install** , если на этом компьютере уже есть локальная сборка, отличная от Legacy Desktop. Отметьте флажок условий и нажмите её, чтобы пропустить установку. **Home** открывается с вашими сборками.
  * **Migrate** : заменяет **Install** , когда Comfy Desktop находит установку Legacy Desktop. В разделе [Мигрировать из Legacy Desktop](https://docs.comfy.org/ru/installation/desktop/usage/migrate) перечислено, что переносится.



## Наблюдать за установкой на Home

Экран настройки закрывается, и открывается **Home**. Карточка вашей сборки в ряду Builds показывает ход выполнения, например **Установка ComfyUI · 60%** , а затем **Запуск ComfyUI**. ![Карточка сборки в ряду Builds на экране Home с надписью Установка ComfyUI · 60%, именем сборки ComfyUI и полосой прогресса в нижней части карточки](https://mintcdn.com/dripart/wAHuujrGBCdG2NB1/images/desktop/installation/comfy-desktop-installing-build.png?fit=max&auto=format&n=wAHuujrGBCdG2NB1&q=85&s=98803f813470756dd1effac55bc69c5b) Пока идёт установка, карточка может показывать более старую версию ComfyUI. На последнем шаге установки сборка обновляется до версии, которую показывал экран настройки. По умолчанию ComfyUI открывается в собственном окне, когда он готов, а карточка показывает **Running**. Если установка или запуск завершились ошибкой, см. Устранение неполадок.

## Открыть Comfy Cloud в Comfy Desktop

**Home** показывает карточку **Comfy Cloud** в строке **Builds** , рядом с любой локальной сборкой. ![Строка Builds на экране Home: карточка локальной сборки ComfyUI в состоянии Running и карточка Comfy Cloud](https://mintcdn.com/dripart/wAHuujrGBCdG2NB1/images/desktop/installation/comfy-desktop-cloud-build.png?fit=max&auto=format&n=wAHuujrGBCdG2NB1&q=85&s=17cb663995faa281ea055742b7fafb7b)

### Пропустить локальную установку и перейти на Home

На экране настройки нет кнопки пропуска, если у вас ещё нет сборок. Чтобы попасть на **Home** и использовать только Comfy Cloud:

  1. На экране настройки отметьте флажок принятия условий.
  2. В панели **Detected** нажмите **Change**.
  3. В **строке заголовка** нажмите **Menu** , а затем выберите **Skip onboarding**.

**Home** откроется с карточкой **Comfy Cloud** в строке **Builds**.

### Войти и открыть Comfy Cloud

Пока вы не войдёте в аккаунт, карточка **Comfy Cloud** показывает **Log in to use**.

Comfy Cloud расходует кредиты Comfy, пока работает его GPU. Проверьте баланс **Credits** , прежде чем открыть его.

  1. В **боковой панели** на карточке **Log in to Comfy** нажмите **Log in**. Карточка покажет **Continue in your browser**. ![Карточка Log in to Comfy в нижней части боковой панели Comfy Desktop, с номерами: 1 заголовок Log in to Comfy над строкой Start on Comfy Cloud for free, 2 кнопка Log in](https://mintcdn.com/dripart/mi41w2vL9wsVl4A1/images/desktop/installation/comfy-desktop-sign-in-sidebar.png?fit=max&auto=format&n=mi41w2vL9wsVl4A1&q=85&s=a6276a7420c9bd5c391b241a8c9ce1a9)
     1. **Log in to Comfy** : карточка внизу боковой панели.
     2. **Log in** : открывает страницу входа в вашем браузере.
  2. Завершите вход в браузере. В **боковой панели** отобразится баланс **Credits** , что подтвердит работоспособность вашего аккаунта. Сборки ComfyUI, которые выполняются на этом компьютере, используют этот вход, поэтому заново входить в них не нужно.
  3. На **Home** нажмите карточку **Comfy Cloud**.

Comfy Cloud откроется в отдельном окне.

Чтобы использовать Comfy Cloud в браузере, откройте [cloud.comfy.org](https://cloud.comfy.org/).

## Открыть ComfyUI

После первой установки вы запускаете сборку и открываете ComfyUI с главного экрана **Home** :

  * Нажмите **Create** в верхней части боковой панели. Откроется сборка, указанная во всплывающей подсказке, обычно та, которую вы использовали последней. Чтобы открыть другую сборку, нажмите стрелку справа от кнопки (**Choose the build to open**) и выберите сборку.
  * Или нажмите карточку сборки в ряду сборок.

Можно также нажать плитку сборки на странице **Builds** или **Start** на странице сборки. Нажатие на сборку в **боковой панели** открывает её страницу, но не запускает её. Пока ComfyUI запускается, у сборки отображается **Starting…**. Когда всё готово, ComfyUI открывается в отдельном окне, у сборки отображается **Running** , а в **боковой панели** появляется зелёная точка. Чтобы позже вернуть окно, нажмите на запущенную сборку ещё раз. Если ComfyUI не запускается, см. [Исправить сборку, которая не запускается](https://docs.comfy.org/ru/installation/desktop/usage/build-troubleshooting#fix-a-build-that-fails). Чтобы узнать об остальных возможностях **Home** и **боковой панели** , см. [Знакомство с Comfy Desktop](https://docs.comfy.org/ru/installation/desktop/usage/overview). Чтобы сгенерировать первое изображение, следуйте руководству [Ваше первое изображение в ComfyUI](https://docs.comfy.org/ru/get_started/first_generation).

## Удалить Comfy Desktop

При удалении Comfy Desktop удаляется только приложение. Ваши сборки, общие модели и выходы, настройки и логи остаются на компьютере, пока вы не удалите их сами. Чтобы вместо этого удалить отдельную сборку, см. [Удалить сборку](https://docs.comfy.org/ru/installation/desktop/usage/build-duplicate-and-remove#remove-a-build).

Папки ниже содержат ваши собственные данные: сборки, модели, выходы и настройки. Удаление этих папок нельзя отменить.

В macOS и Linux можно сначала очистить логи, кэши и временные файлы приложения с помощью **Remove Comfy Desktop data** в [Настройках рабочего стола](https://docs.comfy.org/ru/installation/desktop/usage/settings#storage).

  * Windows

  * macOS

  * Linux




  1. Откройте **Параметры** > **Приложения** > **Установленные приложения**.
  2. Найдите **Comfy Desktop** и нажмите **Удалить**. ![Comfy Desktop в списке установленных приложений Windows с пунктом «Удалить»](https://mintcdn.com/dripart/cAVuyhdaebQHS2CS/images/desktop/installation/windows_2_uninstall.png?fit=max&auto=format&n=cAVuyhdaebQHS2CS&q=85&s=53de7983e9318d6aecad6e76a25c5efe)



Данные| Расположение по умолчанию  
---|---  
Сборки| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Installs` (старые сборки: `%USERPROFILE%\ComfyUI-Installs`), а также любая выбранная вами папка  
Общие модели, входы и выходы| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Shared` (раньше: `%USERPROFILE%\ComfyUI-Shared`)  
Настройки и список сборок| `%APPDATA%\Comfy Desktop`  
Логи| `%APPDATA%\Comfy Desktop\logs`  
  
Чтобы удалить всё, удалите эти папки. Удаляйте общую папку, только если её модели и выходы больше не нужны.

  1. Откройте папку **Программы** в Finder.
  2. Щёлкните **Comfy Desktop** правой кнопкой мыши и выберите **Переместить в Корзину**. ![Comfy Desktop в папке «Программы» macOS с нумерацией: 1 — приложение Comfy Desktop, 2 — «Переместить в Корзину» в контекстном меню](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/mac_2_uninstall.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=6b624c885179b804de9626927d779630)
  3. **Comfy Desktop** : щёлкните приложение правой кнопкой мыши в папке «Программы».
  4. **Переместить в Корзину** : удаляет приложение-лаунчер.



Данные| Расположение по умолчанию  
---|---  
Сборки| `~/ComfyUI-Installs`, а также любая выбранная вами папка  
Общие модели, входы и выходы| `~/ComfyUI-Shared`  
Настройки и список сборок| `~/Library/Application Support/Comfy Desktop`  
Логи| `~/Library/Logs/Comfy Desktop`  
  
Чтобы удалить всё, удалите эти папки. Удаляйте общую папку, только если её модели и выходы больше не нужны.

  * **.deb** : выполните `sudo apt remove comfyui-desktop-2`. Эта команда также удаляет профиль AppArmor. Используйте `sudo apt purge comfyui-desktop-2`, чтобы удалить и источник APT.
  * **AppImage** : удалите файл `.AppImage`.



Данные| Расположение по умолчанию  
---|---  
Сборки| `~/ComfyUI-Installs`, а также любая выбранная вами папка  
Общие модели, входы и выходы| `~/ComfyUI-Shared`  
Настройки| `~/.config/comfyui-desktop-2`  
Данные приложения, включая список сборок| `~/.local/share/comfyui-desktop-2`  
Кэш| `~/.cache/comfyui-desktop-2`  
Состояние| `~/.local/state/comfyui-desktop-2`  
Логи| `~/.config/Comfy Desktop/logs`  
  
Чтобы удалить всё, удалите эти папки или запустите скрипт [reset-linux.sh](https://github.com/Comfy-Org/Comfy-Desktop/blob/main/scripts/reset-linux.sh) из репозитория: он очищает папки приложения и не трогает `~/ComfyUI-Installs` и `~/ComfyUI-Shared`. Удаляйте общую папку, только если её модели и выходы больше не нужны.

## Устранение неполадок

Обращайтесь к этим пунктам, если экран настройки или установка ведут себя не так, как ожидалось.

Исправить кнопку Install, которая ничего не делает

  * **Not supported** в строке **Hardware** : используйте Comfy Cloud. Пропустите локальную установку и перейдите на Home, а затем войдите и откройте Comfy Cloud.
  * **Couldn’t reach the ComfyUI download server** : проверьте подключение к интернету, а затем нажмите **Try again**.
  * **Agree to install.** рядом с блоком условий: см. Подтверждение экрана настройки.



Освободить место на диске

Когда диск переполнен, в строке **Location** отображается **Only … free, about … needed to install**. Измените расположение на диск с большим объёмом свободного места или освободите место на этом.

Исправить сборку, которая не установилась

Если установка не завершается, на карточке сборки на экране **Home** отображается **Install failed**.

  1. Нажмите на карточку сборки. Откроется экран с заголовком **ComfyUI didn’t install**. В одной строке указано, почему установка остановилась, перечислены шаги с отметкой на том, где произошёл сбой, а в разделе **View logs** показан конец журнала.
  2. Устраните то, что названо в причине: проверьте подключение, если оно прервалось, освободите место на этом диске, если оно закончилось, или закройте окна ComfyUI и Python, если какой-то файл в папке установки был занят.
  3. Нажмите **Try again**. Comfy Desktop откладывает неудавшуюся установку в сторону и устанавливает сборку заново. Если и эта установка не удастся, прежняя папка вернётся.
  4. Если у вас также есть сборка Comfy Cloud, **Use Cloud instead** откроет её, чтобы вы могли продолжить работу.

Причина, шаги и конец журнала сохраняются вместе со сборкой, поэтому тот же экран откроется после перезапуска Comfy Desktop. Нажмите **Copy** под журналом, чтобы вставить его в сообщение о проблеме.

Удаление безвозвратно удаляет сборку и все её файлы. Другие сборки не затрагиваются. Сначала скопируйте из папки сборки всё, что хотите сохранить.

Если в подробностях карточки вместо этого предлагается удалить сборку, значит Comfy Desktop не сохранил эту ошибку, поэтому **Try again** не предлагается. Нажмите **More** , выберите **Uninstall** , подтвердите с помощью **Uninstall** , а затем установите сборку заново с экрана **Home**. Comfy Desktop также не даёт нажать **Try again** , если он не создавал папку в этом расположении, поскольку не станет заменять папку, которая не принадлежит сборке.

Восстановить после закрытия настройки

Если вы закроете Comfy Desktop во время настройки, появится запрос **Quit setup?**. Нажмите **Quit setup** , и Comfy Desktop не сохранит ваш выбор. Экран настройки откроется снова при следующем запуске Comfy Desktop.

Исправить сборку, которая не запустилась

Если ComfyUI не запускается, на карточке сборки на экране **Home** отображается **Didn’t start**.

  1. Нажмите на карточку сборки. Откроется диалог с заголовком **ComfyUI didn’t start**.
  2. Нажмите **View logs** , чтобы прочитать, что пошло не так.
  3. Нажмите **Try again**.



Comfy Desktop некорректно запускается на macOS

После обновления вручную Comfy Desktop может открываться без оформления, с отсутствующим текстом или с кнопками, которые ничего не делают. Обычно причина в профиле или кэшированном обновлении от предыдущей версии.

  1. Скопируйте `app.log` из `~/Library/Logs/Comfy Desktop`, если планируете сообщать о проблеме, поскольку сброс удалит эту папку.
  2. Завершите работу Comfy Desktop.
  3. Запустите [скрипт сброса](https://github.com/Comfy-Org/Comfy-Desktop/blob/main/scripts/reset-mac.sh). Он перечисляет все пути, которые удалит, и спрашивает подтверждение перед удалением:
         
         curl -fsSLO https://raw.githubusercontent.com/Comfy-Org/Comfy-Desktop/main/scripts/reset-mac.sh && bash reset-mac.sh
         


Ваши сборки в `~/ComfyUI-Installs` и модели в `~/ComfyUI-Shared` останутся, но список сборок будет удалён. Добавьте их обратно с помощью [Add existing build](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#add-a-comfyui-you-already-have). Чтобы сообщить о проблеме, приложите `app.log` в [трекер проблем Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop/issues).

Если сборка даёт сбой уже после установки, см. [Исправить сборку, которая даёт сбой](https://docs.comfy.org/ru/installation/desktop/usage/build-troubleshooting#fix-a-build-that-fails).

Последнее изменение 17 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/desktop/install.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/desktop/install)

[Обзор](https://docs.comfy.org/ru/installation/desktop/overview)[Обзор](https://docs.comfy.org/ru/installation/desktop/usage/overview)
