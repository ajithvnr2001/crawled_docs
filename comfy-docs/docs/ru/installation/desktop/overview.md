---
url: https://docs.comfy.org/ru/installation/desktop/overview/
title: Comfy Desktop: \u0443\u0441\u0442\u0430\u043d\u043e\u0432\u043a\u0430 ComfyUI \u0432 Windows, macOS \u0438 Linux - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:25.938587+00:00
---

# Comfy Desktop: установка ComfyUI в Windows, macOS и Linux - ComfyUI

> Source: https://docs.comfy.org/ru/installation/desktop/overview/

## На этой странице

Наверх

  * Выбрать, где работает ComfyUI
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
  * Посмотреть исходный код



Comfy Desktop

# Comfy Desktop: установка ComfyUI в Windows, macOS и Linux

Копировать страницуКопировать страницу

Рекомендуемый способ установить ComfyUI. Скачайте Comfy Desktop для Windows, macOS или Linux, затем запустите ComfyUI на своём компьютере или в Comfy Cloud.

Копировать страницуКопировать страницу

Comfy Desktop представляет собой приложение, с помощью которого вы запускаете ComfyUI: либо как копию, установленную на этом компьютере (локальная сборка), либо в Comfy Cloud, который работает на облачных GPU и доступен на любом компьютере. Он скачивает и настраивает всё необходимое для ComfyUI, поэтому Comfy Desktop остаётся единственным приложением, которое вы устанавливаете. На этой странице вы скачиваете Comfy Desktop, подтверждаете экран настройки, который открывается при первом запуске, и открываете ComfyUI. ![Главный экран Comfy Desktop с нумерацией: 1 - кнопка Open ComfyUI в правом верхнем углу, 2 - ряд приложений, 3 - See all apps, 4 - ряд BUILDS, 5 - карточка сборки ComfyUI, 6 - Настройки рабочего стола в нижней части боковой панели](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/comfy-desktop-landing-page.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=5d9ae9482c6239eb3096c674b4724c46)

  1. **Open ComfyUI** : открывает запущенную сборку. Стрелка рядом позволяет выбрать другую сборку.
  2. **Apps** : ряд приложений, которые дают результат без рабочего процесса.
  3. **See all apps** : открывает страницу приложений.
  4. **BUILDS** : ваши сборки в виде карточек. Нажмите на карточку, чтобы запустить или открыть эту сборку.
  5. **ComfyUI** : локальная сборка, установленная на этом компьютере.
  6. **Настройки рабочего стола** : настройки, которые применяются ко всему приложению.



В Comfy Desktop каждая копия ComfyUI называется сборкой. Если вы использовали более раннюю версию Comfy Desktop, ваши экземпляры отображаются как сборки с теми же моделями и настройками.

## Выбрать, где работает ComfyUI

Comfy Desktop запускает ComfyUI в двух местах: на этом компьютере как локальную сборку или в [Comfy Cloud](https://comfy.org/cloud). Выберите нужный вариант до начала работы, поскольку экран настройки при первом запуске устанавливает локальную сборку.

| Локальная сборка| Comfy Cloud  
---|---|---  
Где работает| На этом компьютере| На GPU в облаке, поэтому подходит для любого компьютера  
Установка| Экран настройки устанавливает её при первом запуске| Не требуется. На вкладке **Home** отображается карточка **Comfy Cloud**  
Стоимость| Бесплатно| Кредиты Comfy, которые списываются только во время работы GPU  
Требуется| Свободное место на диске для установки (экран настройки показывает количество)| Аккаунт Comfy  
  
Чтобы использовать только Comfy Cloud, пропустите установку, когда откроется экран настройки. Как это сделать, описано в разделе Открыть Comfy Cloud в Comfy Desktop.

## Скачать Comfy Desktop

На странице загрузки предлагаются установщики для Windows, macOS и Linux.

  1. Перейдите на [comfy.org/download](https://comfy.org/download).
  2. Нажмите **DOWNLOAD DESKTOP**. Кнопка скачивает установщик для операционной системы, которую определяет страница. Имя установщика отображается под текстом кнопки.
  3. Чтобы выбрать другой установщик, нажмите стрелку (**All installers**) рядом с кнопкой, а затем выберите установщик. В списке доступны **Windows x64** , **Windows ARM64 (NVIDIA only)** , **macOS (Apple Silicon)** и **Linux x64 (AppImage)**. ![Кнопка DOWNLOAD DESKTOP с macOS \(Apple Silicon\) под текстом кнопки и открытым ниже списком All installers, где указаны Windows x64, Windows ARM64 \(NVIDIA only\), macOS \(Apple Silicon\) и Linux x64 \(AppImage\)](https://mintcdn.com/dripart/wAHuujrGBCdG2NB1/images/desktop/installation/comfy-desktop-install.png?fit=max&auto=format&n=wAHuujrGBCdG2NB1&q=85&s=7ab11e63e89bf6a5055b9ad8f983d4e0)



## Установить Comfy Desktop для вашей ОС

Выберите вкладку вашей операционной системы, проверьте её требования и установите скачанный файл.

  * Windows

  * macOS

  * Linux




**Системные требования**

  * Windows 10 или новее, x64 или ARM64.
  * Рекомендуется дискретная GPU NVIDIA или AMD, но она не обязательна. На ARM64 для локальных сборок нужна GPU NVIDIA.
  * Не менее 4.85 GB свободного места на диске для каждой сборки.

**Установить**

  1. Запустите скачанный установщик `.exe` и следуйте его подсказкам.
  2. Откройте Comfy Desktop из меню **Start** или с ярлыка на рабочем столе. ![Установщик Comfy Desktop в процессе работы на Windows](https://mintcdn.com/dripart/cAVuyhdaebQHS2CS/images/desktop/installation/windows_1_install.png?fit=max&auto=format&n=cAVuyhdaebQHS2CS&q=85&s=2f32d2b272b240371c7b2290343cf400)



**Системные требования**

  * macOS 13 (Ventura) или новее.
  * Mac с Apple silicon (M1 или новее).
  * Не менее 4.85 GB свободного места на диске для каждой сборки.

**Установить**

  1. Откройте скачанный файл `.dmg`.
  2. Перетащите **Comfy Desktop** в папку **Applications**.
  3. Откройте Comfy Desktop из Launchpad или Spotlight. ![Образ диска Comfy Desktop на macOS с обозначениями: 1\) приложение Comfy Desktop, 2\) папка Applications](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/mac_1_install.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=7bec1c23537b26dc4a14098db62c5a78)
  4. **Comfy Desktop** : приложение в образе диска.
  5. **Applications** : перетащите приложение на эту папку, чтобы установить его.

Если при первом открытии macOS показывает предупреждение безопасности, перейдите в **System Settings** > **Privacy & Security** и нажмите **Open Anyway**.

**Системные требования**

  * Linux на x64. Рекомендуется Ubuntu 22.04 или новее.
  * Рекомендуется дискретная GPU NVIDIA или AMD, но она не обязательна.
  * Не менее 4.85 GB свободного места на диске для каждой сборки.

На странице загрузки предлагается AppImage. Пакет `.deb` для Debian и Ubuntu также доступен по [универсальной ссылке для скачивания](https://dl.todesktop.com/241130tqe9q3y), которая определяет вашу платформу.**Установить пакет .deb**
    
    
     sudo apt install ./*.deb
    

Пакет устанавливает Comfy Desktop в `/opt/Comfy Desktop` и добавляет источник APT, поэтому новые выпуски приходят с обычными обновлениями системы (`sudo apt update` и `sudo apt upgrade`). В Ubuntu 24.04 и новее он также устанавливает профиль AppArmor, чтобы работала песочница Electron. Если вы установили пакет в Ubuntu 22.04, а затем обновились до 24.04, выполните `sudo apt reinstall comfyui-desktop-2`, чтобы добавить профиль.**Запустить AppImage**

  1. Установите FUSE 2, который нужен AppImage. В Ubuntu 24.04 и новее выполните `sudo apt install libfuse2t64`. В Ubuntu 22.04 выполните `sudo apt install libfuse2`.
  2. Сделайте файл исполняемым и запустите его:
         
         chmod +x ./*.AppImage
         ./*.AppImage
         


AppImage обновляется, заменяя файл, который вы запустили, поэтому храните его в папке, в которую ваша учётная запись может записывать. Если он не запускается, потому что дистрибутив блокирует песочницу Electron, запустите его с `--no-sandbox`. Этот флаг отключает песочницу для всех процессов, поэтому используйте его только тогда, когда обычный запуск не удаётся.

Собрать и запустить из исходников

Для разработки запускайте Comfy Desktop из его [репозитория](https://github.com/Comfy-Org/Comfy-Desktop#development). Вам нужны Node.js 24, pnpm 10 через Corepack, `build-essential` и `git`.
    
    
    sudo apt install build-essential git
    nvm install 24 && nvm use 24
    corepack enable
    git clone https://github.com/Comfy-Org/Comfy-Desktop.git
    cd Comfy-Desktop
    pnpm run init
    ./linux-dev.sh
    

Копия из репозитория не обновляется сама. Чтобы обновить её, выполните `git pull` и `pnpm run init`, а затем снова запустите `./linux-dev.sh`.

Затем откройте Comfy Desktop. При первом запуске открывается экран настройки.

Китайская страница загрузки [comfy.org/zh-CN/download](https://comfy.org/zh-CN/download) предлагает те же установщики. На её кнопке написано **下载桌面版**. Чтобы скачать файлы ComfyUI с зеркал в Китае, см. Подтвердить экран настройки.

## Подтвердить экран настройки

При первом запуске Comfy Desktop открывает экран настройки. Его заголовок: **Install ComfyUI on this Mac** в macOS, **Install ComfyUI on this PC** в Windows и **Install ComfyUI on this computer** в Linux. Ничего не скачивается, пока вы не нажмете **Install**. ![Экран настройки с заголовком Install ComfyUI on this Mac, пронумерованный: 1 карточка Detected для Apple M4 с её кнопкой Change, 2 Hardware, 3 Version, 4 Location, 5 размер загрузки рядом с Install; три флажка не отмечены](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/comfy-desktop-first-time.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=45d62e8e69ae70bb867f1e78205bc3d8)

  1. **Detected**
  2. **Hardware**
  3. **Version**
  4. **Location**
  5. **Размер загрузки**

Comfy Desktop подбирает настройки для вашего компьютера. Проверьте их перед установкой:

  * **Detected** : панель вверху показывает GPU или процессор, которые нашёл Comfy Desktop, и их память.
  * **Hardware** : аппаратное обеспечение, для которого собрана сборка. **No GPU acceleration** означает, что ComfyUI работает на вашем процессоре.
  * **Version** : версия ComfyUI и её канал выпуска, например **Stable**.
  * **Location** : папка, в которую устанавливается сборка, и свободное место на этом диске.

Рядом с **Install** экран настройки показывает размер загрузки. Наведите указатель на иконку информации рядом с ним, чтобы узнать, сколько места на диске потребуется для установки. Чтобы выбрать другие настройки, нажмите **Change** , измените их на экране **Change setup** и нажмите **Save changes**.

Для первой установки оставьте настройки, которые выбрал Comfy Desktop. В разделе [Сборки](https://docs.comfy.org/ru/installation/desktop/usage/instance-management) описана каждая настройка, которую можно изменить.

Чтобы установить:

  1. Установите флажок **I agree to the EULA and Terms of Service.** Нажмите **EULA** или **Terms of Service** , чтобы прочитать любой из них.
  2. Нажмите **Install**.

Два других флажка необязательны:

  * **Help improve Comfy by sharing anonymous usage data** : отправляет анонимные данные об использовании. **Узнать больше** открывает политику конфиденциальности.
  * **Opt-in to beta features and help test what ships next** : позволяет Comfy Desktop включать ранние функции ComfyUI в сборках на этом компьютере. Его можно включить только при включённом обмене данными.

Если вы нажмете **Install** , не установив флажок условий, рядом с ним появится **Agree to install.**

Если Comfy Desktop работает на китайском языке, после нажатия **Install** он спросит **Enable Chinese mirrors?**. **Enable mirrors** скачивает с `gitcode.com`, `mirrors.aliyun.com` и `mirrors.cloud.tencent.com`. **Not now** оставляет `github.com` и `pypi.org`.

### Оставить существующие сборки или мигрировать

  * **Use my builds** : появляется рядом с **Install** , если на этом компьютере уже есть локальная сборка, отличная от Классического десктопа. Установите флажок условий и нажмите эту кнопку, чтобы пропустить установку. **Home** открывается с вашими сборками.
  * **Migrate** : заменяет **Install** , если Comfy Desktop обнаружил установку Классического десктопа. В разделе [Мигрировать из Классического десктопа](https://docs.comfy.org/ru/installation/desktop/usage/migrate) перечислено, что переносится.



## Наблюдать за установкой на Home

Экран настройки закрывается, и открывается **Home**. Карточка вашей сборки в строке Builds показывает прогресс, например **Установка ComfyUI · 60%** , затем **Запуск ComfyUI**. ![Карточка сборки в строке Builds на Home показывает Установка ComfyUI · 60%, имя сборки ComfyUI и индикатор выполнения в нижней части карточки](https://mintcdn.com/dripart/wAHuujrGBCdG2NB1/images/desktop/installation/comfy-desktop-installing-build.png?fit=max&auto=format&n=wAHuujrGBCdG2NB1&q=85&s=98803f813470756dd1effac55bc69c5b) Пока идёт установка, карточка может показывать более старую версию ComfyUI. На последнем шаге установки сборка обновляется до версии, которая была указана на экране настройки. По умолчанию ComfyUI открывается в собственном окне, когда готов, и на карточке отображается **Running**. Если установка или запуск завершатся ошибкой, см. раздел Устранение неполадок.

## Открыть Comfy Cloud в Comfy Desktop

На странице **Home** в строке **Builds** отображается карточка **Comfy Cloud** , рядом с любой локальной сборкой. ![Строка Builds на странице Home: карточка локальной сборки ComfyUI со статусом Running и карточка Comfy Cloud](https://mintcdn.com/dripart/wAHuujrGBCdG2NB1/images/desktop/installation/comfy-desktop-cloud-build.png?fit=max&auto=format&n=wAHuujrGBCdG2NB1&q=85&s=17cb663995faa281ea055742b7fafb7b)

### Пропустить локальную установку и перейти на Home

На экране настройки нет кнопки пропуска, если у вас ещё нет сборок. Чтобы попасть на **Home** и использовать только Comfy Cloud:

  1. На экране настройки отметьте флажок условий.
  2. На панели **Detected** нажмите **Change**.
  3. В **заголовке окна** нажмите **Menu** , а затем выберите **Skip onboarding**.

Откроется **Home** с карточкой **Comfy Cloud** в строке **Builds**.

### Войти и открыть Comfy Cloud

Пока вы не вошли в аккаунт, карточка **Comfy Cloud** показывает **Log in to use**.

Comfy Cloud расходует кредиты Comfy, пока работает её GPU. Проверьте баланс **Credits** , прежде чем открывать её.

  1. В **боковой панели** на карточке **Log in to Comfy** нажмите **Log in**. Карточка покажет **Continue in your browser**. ![Карточка Log in to Comfy внизу боковой панели Comfy Desktop: изображение карточки, заголовок Log in to Comfy, строка Start on Comfy Cloud for free и кнопка Log in](https://mintcdn.com/dripart/Nawn4GfWUByWcWZU/images/desktop/installation/comfy-desktop-sign-in-sidebar.png?fit=max&auto=format&n=Nawn4GfWUByWcWZU&q=85&s=2e92e08576c527914fe9fb103df553d8)
  2. Завершите вход в браузере. В **боковой панели** отобразится ваш баланс **Credits** , что подтвердит работоспособность аккаунта.
  3. На **Home** нажмите карточку **Comfy Cloud**.

Comfy Cloud откроется в отдельном окне.

Чтобы использовать Comfy Cloud в браузере, откройте [cloud.comfy.org](https://cloud.comfy.org/).

## Открыть ComfyUI

После первой установки вы запускаете сборку и открываете ComfyUI со страницы **Home** :

  * Нажмите **Open ComfyUI** в правом верхнем углу. Откроется ваша самая новая сборка. Чтобы открыть другую сборку, нажмите стрелку в правой части кнопки (**Choose the build to open**), а затем выберите сборку.
  * Или нажмите на карточку сборки в ряду Builds.

Также можно нажать на плитку сборки на странице **Builds** или на **Start** на странице сборки. Нажатие на сборку в **боковой панели** открывает её страницу, но не запускает её. Пока ComfyUI запускается, сборка отображает **Starting…**. Когда она готова, ComfyUI открывается в собственном окне, сборка отображает **Running** , а в **боковой панели** появляется зелёная точка. Чтобы позже вернуть окно, снова нажмите на запущенную сборку. Если ComfyUI не запускается, см. [Исправить сборку, которая не запускается](https://docs.comfy.org/ru/installation/desktop/usage/build-troubleshooting#%D0%B8%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D1%83-%D0%BF%D1%80%D0%B8-%D1%81%D0%B1%D0%BE%D0%B5). Чтобы узнать об остальных возможностях **Home** и **боковой панели** , см. [Навигация по Comfy Desktop](https://docs.comfy.org/ru/installation/desktop/usage/overview). Чтобы сгенерировать первое изображение, перейдите к разделу [Ваше первое изображение в ComfyUI](https://docs.comfy.org/ru/get_started/first_generation).

## Удалить Comfy Desktop

При удалении Comfy Desktop удаляется только приложение. Ваши сборки, общие модели и выходы, настройки и логи остаются на компьютере, пока вы их не удалите. Чтобы удалить только одну сборку, см. [Удалить сборку](https://docs.comfy.org/ru/installation/desktop/usage/build-duplicate-and-remove#%D1%83%D0%B4%D0%B0%D0%BB%D0%B8%D1%82%D1%8C-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D1%83).

Папки ниже содержат ваши собственные данные: сборки, модели, выходы и настройки. Их удаление нельзя отменить.

На macOS и Linux можно сначала очистить логи, кэш и временные файлы приложения с помощью **Remove Comfy Desktop data** в [Настройках рабочего стола](https://docs.comfy.org/ru/installation/desktop/usage/settings#storage).

  * Windows

  * macOS

  * Linux




  1. Откройте **Настройки** > **Приложения** > **Установленные приложения**.
  2. Найдите **Comfy Desktop** и нажмите **Удалить**. ![Comfy Desktop в списке установленных приложений Windows с параметром «Удалить»](https://mintcdn.com/dripart/cAVuyhdaebQHS2CS/images/desktop/installation/windows_2_uninstall.png?fit=max&auto=format&n=cAVuyhdaebQHS2CS&q=85&s=53de7983e9318d6aecad6e76a25c5efe)



Данные| Расположение по умолчанию  
---|---  
Сборки| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Installs` (старые сборки: `%USERPROFILE%\ComfyUI-Installs`), а также любая выбранная вами папка  
Общие модели, входы и выходы| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Shared` (старые: `%USERPROFILE%\ComfyUI-Shared`)  
Настройки и список сборок| `%APPDATA%\Comfy Desktop`  
Логи| `%APPDATA%\Comfy Desktop\logs`  
  
Чтобы удалить всё, удалите эти папки. Удаляйте общую папку, только если модели и выходы в ней больше не нужны.

  1. Откройте папку **Программы** в Finder.
  2. Кликните правой кнопкой мыши по **Comfy Desktop** и выберите **Переместить в Корзину**. ![Comfy Desktop в папке «Программы» macOS с нумерацией: 1 — приложение Comfy Desktop, 2 — «Переместить в Корзину» в контекстном меню](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/installation/mac_2_uninstall.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=6b624c885179b804de9626927d779630)
  3. **Comfy Desktop** : кликните приложение правой кнопкой мыши в папке «Программы».
  4. **Move to Trash** : удаляет приложение-лаунчер.



Данные| Расположение по умолчанию  
---|---  
Сборки| `~/ComfyUI-Installs`, а также любая выбранная вами папка  
Общие модели, входы и выходы| `~/ComfyUI-Shared`  
Настройки и список сборок| `~/Library/Application Support/Comfy Desktop`  
Логи| `~/Library/Logs/Comfy Desktop`  
  
Чтобы удалить всё, удалите эти папки. Удаляйте общую папку, только если модели и выходы в ней больше не нужны.

  * **.deb** : выполните `sudo apt remove comfyui-desktop-2`. При этом также удаляется профиль AppArmor. Используйте `sudo apt purge comfyui-desktop-2`, чтобы удалить и источник APT.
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
  
Чтобы удалить всё, удалите эти папки или запустите скрипт [reset-linux.sh](https://github.com/Comfy-Org/Comfy-Desktop/blob/main/scripts/reset-linux.sh) из репозитория: он очищает папки приложения и не трогает `~/ComfyUI-Installs` и `~/ComfyUI-Shared`. Удаляйте общую папку, только если модели и выходы в ней больше не нужны.

## Устранение неполадок

Используйте эти пункты, если экран настройки или установка работают не так, как ожидалось.

Исправить кнопку Install, которая ничего не делает

  * **Not supported** в строке **Hardware** : используйте Comfy Cloud. Пропустите локальную установку и перейдите на Home, а затем войдите и откройте Comfy Cloud.
  * **Couldn’t reach the ComfyUI download server** : проверьте подключение к интернету, а затем нажмите **Try again**.
  * **Agree to install.** рядом с блоком условий: см. Подтвердить экран настройки.



Освободить место на диске

В строке **Location** отображается **Only … free, about … needed to install** , если диск переполнен. Измените расположение на диск с большим объёмом свободного места или освободите место на этом диске.

Исправить сборку, которая не установилась

Если установка не завершилась, карточка сборки на **Home** показывает **Install failed**.

  1. Нажмите на карточку сборки. Откроется экран с заголовком **ComfyUI didn’t install**. В одной строке объясняется, почему установка остановилась, перечислены шаги, и неудачный отмечен, а под **View logs** показан конец журнала.
  2. Устраните то, что указано в причине: проверьте подключение, если оно прервалось, освободите место на этом диске, если оно закончилось, или закройте окна ComfyUI и Python, если файл в папке установки был занят.
  3. Нажмите **Try again**. Comfy Desktop убирает неудачную установку в сторону и устанавливает сборку заново. Если и эта установка не удастся, предыдущая папка возвращается.
  4. Если у вас также есть сборка Comfy Cloud, **Use Cloud instead** откроет её, чтобы вы могли продолжить работу.

Причина, шаги и конец журнала сохраняются вместе со сборкой, поэтому тот же экран откроется после перезапуска Comfy Desktop. Нажмите **Copy** под журналом, чтобы вставить его в отчёт.

При удалении сборка и все её файлы удаляются безвозвратно. Другие сборки не затрагиваются. Сначала скопируйте из папки сборки всё, что хотите сохранить.

Если в сведениях на карточке вместо этого предлагается удалить сборку, значит, Comfy Desktop не сохранил сведения об этом сбое, поэтому **Try again** не предлагается. Нажмите **More** , выберите **Uninstall** , подтвердите кнопкой **Uninstall** , а затем снова установите сборку с **Home**. Comfy Desktop также не даёт нажать **Try again** , если он не создавал папку в этом расположении, поскольку не станет заменять папку, которая не принадлежит сборке.

Восстановить работу после закрытия настройки

Если вы закроете Comfy Desktop во время настройки, появится запрос **Quit setup?**. Нажмите **Quit setup** , и Comfy Desktop не сохранит ваш выбор. Экран настройки снова откроется при следующем запуске Comfy Desktop.

Исправить сборку, которая не запустилась

Если ComfyUI не запускается, карточка сборки на **Home** показывает **Didn’t start**.

  1. Нажмите на карточку сборки. Откроется диалоговое окно с заголовком **ComfyUI didn’t start**.
  2. Нажмите **View logs** , чтобы прочитать, что пошло не так.
  3. Нажмите **Try again**.



Исправить запуск Comfy Desktop с ошибками на macOS

После обновления вручную Comfy Desktop может открыться без оформления, с отсутствующим текстом или с кнопками, которые ничего не делают. Обычно причина в профиле или кэшированном обновлении от предыдущей версии.

  1. Скопируйте `app.log` из `~/Library/Logs/Comfy Desktop`, если вы, возможно, будете сообщать о проблеме: сброс удаляет эту папку.
  2. Выйдите из Comfy Desktop.
  3. Запустите [скрипт сброса](https://github.com/Comfy-Org/Comfy-Desktop/blob/main/scripts/reset-mac.sh). Он перечисляет все пути, которые собирается удалить, и спрашивает подтверждение перед удалением:
         
         curl -fsSLO https://raw.githubusercontent.com/Comfy-Org/Comfy-Desktop/main/scripts/reset-mac.sh && bash reset-mac.sh
         


Ваши сборки в `~/ComfyUI-Installs` и модели в `~/ComfyUI-Shared` сохранятся, но список сборок будет удалён. Добавьте их обратно с помощью [Add existing build](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#add-a-comfyui-you-already-have). Чтобы сообщить о проблеме, приложите `app.log` в [трекере проблем Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop/issues).

## Посмотреть исходный код

Исходный код Comfy Desktop доступен на [GitHub](https://github.com/Comfy-Org/Comfy-Desktop). Проект распространяется по двойной лицензии: AGPL-3.0-or-later или коммерческая лицензия от Comfy Org.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/desktop/overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/desktop/overview)

[Что нового в Comfy](https://docs.comfy.org/ru/whats-new/index)[Обзор](https://docs.comfy.org/ru/installation/desktop/overview)
