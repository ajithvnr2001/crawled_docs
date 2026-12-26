---
url: https://docs.comfy.org/ru/manager/install/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c ComfyUI-Manager - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:36.324807+00:00
---

# Установить ComfyUI-Manager - ComfyUI

> Source: https://docs.comfy.org/ru/manager/install/

## На этой странице

Наверх

  * Пользователи десктопной версии
  * Пользователи портативной версии
  * Пользователи ручной установки
    * Параметры командной строки
    * Переключение между новым и классическим интерфейсом
  * Обновить ComfyUI-Manager
  * Классические методы установки



ComfyUI-Manager

# Установить ComfyUI-Manager

Копировать страницуКопировать страницу

Установите ComfyUI-Manager в Desktop, Portable или ручной сборке ComfyUI, чтобы искать, устанавливать и обновлять пользовательские узлы прямо в приложении.

Копировать страницуКопировать страницу

## Пользователи десктопной версии

Comfy Desktop устанавливает ComfyUI-Manager вместе с каждой установкой ComfyUI и запускает его с флагом `--enable-manager`, поэтому устанавливать ничего не нужно. Менеджер настраивается отдельно для каждой установки прямо в приложении:

1

Открыть панель Manage для установки

В Comfy Desktop откройте установку, перейдите в **Manage panel** и переключитесь на вкладку **Startup Args**.

2

Задать параметры Менеджера

  * **Manager Security Level** определяет, какие пакеты узлов Менеджер может устанавливать: **Strict** , **Standard** (рекомендуется), **Relaxed** или **Permissive**. Более строгие уровни особенно важны, когда ComfyUI доступен в вашей сети через `--listen`
  * **Manager Network Mode** определяет, как Менеджер обращается к реестру узлов: **Public** (по умолчанию), **Private** , **Offline** или **Personal cloud** (только для машины, которую вы контролируете)

Оба параметра вступают в силу при следующем запуске установки.

3

Изменить флаги запуска Менеджера (необязательно)

**Startup Arguments** на той же вкладке управляет флагами, с которыми запускается установка. Удалите `--enable-manager`, чтобы запускать ComfyUI без Менеджера, или оставьте его и добавьте `--disable-manager-ui`, чтобы скрыть интерфейс Менеджера, пока его фоновые задачи продолжают выполняться.

Остальные настройки для отдельной установки описаны на [вкладке Startup Args](https://docs.comfy.org/ru/installation/desktop/usage/build-startup-arguments#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D1%82%D1%8C-%D0%B0%D1%80%D0%B3%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0), а флаги Менеджера перечислены в [справочнике по флагам запуска](https://docs.comfy.org/ru/development/comfyui-server/startup-flags).

## Пользователи портативной версии

Если вы используете версию [Windows Portable](https://docs.comfy.org/ru/installation/comfyui_portable_windows), новый ComfyUI-Manager встроен в ядро ComfyUI, но его нужно включить. Выполните эти команды в папке `ComfyUI_windows_portable`, где находятся `python_embeded` и `ComfyUI`.

  1. Установите зависимости менеджера:
         
         .\python_embeded\python.exe -m pip install -r ComfyUI\manager_requirements.txt
         

  2. Запустите ComfyUI с включённым менеджером:
         
         .\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-manager
         pause
         


Чтобы менеджер оставался включённым, добавьте `--enable-manager` в файл `run_*.bat`, который вы обычно открываете двойным щелчком. Стандартный лаунчер запускает ComfyUI без этого флага.

## Пользователи ручной установки

Для пользователей с [ручной установкой](https://docs.comfy.org/ru/installation/manual_install) новый ComfyUI-Manager встроен в ядро ComfyUI, но его нужно включить.

  1. Активируйте ваше виртуальное окружение:
         
         # Windows
         venv\Scripts\activate
         
         # Linux/macOS
         source venv/bin/activate
         

  2. Установите зависимости менеджера:
         
         pip install -r manager_requirements.txt
         

  3. Включите менеджер флагом `--enable-manager` при запуске ComfyUI:
         
         python main.py --enable-manager
         




### Параметры командной строки

Флаг| Описание  
---|---  
`--enable-manager`| Включить ComfyUI-Manager  
`--enable-manager-legacy-ui`| Использовать классический интерфейс менеджера вместо нового (требует `--enable-manager`)  
`--disable-manager-ui`| Отключить интерфейс и эндпоинты менеджера, сохранив фоновые функции (требует `--enable-manager`)  
  
### Переключение между новым и классическим интерфейсом

Указанные ниже обновления версий поддерживаются только для установок через pip. Версии, установленные как пользовательские узлы, не поддерживают переключение на новый интерфейс.

  * Пользователи без Desktop

  * Пользователи Desktop




Чтобы использовать новый интерфейс:
    
    
    python main.py --enable-manager
    

Чтобы использовать классический интерфейс:
    
    
    python main.py --enable-manager --enable-manager-legacy-ui
    

Пользователи Desktop могут переключиться на классический интерфейс в **Server Settings → UI Settings → Use legacy manager interface**![Переключение на классический интерфейс](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_use_legacy_manager_ui.png?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=5a47648f9d602868c022a17b01c4d2df)

## Обновить ComfyUI-Manager

ComfyUI-Manager поставляется как отдельный Python-пакет, а ядро ComfyUI фиксирует совместимую версию в `manager_requirements.txt`. Способ обновления Менеджера зависит от того, как установлен ComfyUI:

  * Desktop

  * Portable и ручная установка

  * Git clone




Desktop включает Менеджер и обновляет его вместе с Comfy Desktop. Обновите движок ComfyUI на [панели управления](https://docs.comfy.org/ru/installation/desktop/usage/build-management#update-comfyui).

Обновление ComfyUI может не затронуть установленный пакет Менеджера. Установите требования Менеджера в окружении, из которого вы запускаете ComfyUI, затем перезапустите ComfyUI с `--enable-manager`:
    
    
    # Портативная установка (Windows)
    .\python_embeded\python.exe -m pip install -r ComfyUI\manager_requirements.txt
    .\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-manager
    
    # Ручная установка
    pip install -r manager_requirements.txt
    python main.py --enable-manager
    

Если вы сами клонировали Менеджер в `custom_nodes`:
    
    
    cd ComfyUI/custom_nodes/comfyui-manager
    git pull
    

Затем перезапустите ComfyUI.

## Классические методы установки

Метод 1: клонирование Git (общая установка)

Чтобы установить ComfyUI-Manager в дополнение к уже установленному ComfyUI:

  1. Перейдите в каталог `ComfyUI/custom_nodes` в терминале
  2. Клонируйте репозиторий: 
         
         git clone https://github.com/Comfy-Org/ComfyUI-Manager comfyui-manager
         

  3. Установите зависимости менеджера: 
         
         cd comfyui-manager
         pip install -r requirements.txt
         

  4. Перезапустите ComfyUI



Метод 2: портативная версия (Windows)

  1. Установите [Git for Windows](https://git-scm.com/download/win) (автономная версия, выберите «use windows default console window»)
  2. Скачайте [install-manager-for-portable-version.bat](https://github.com/Comfy-Org/ComfyUI-Manager/raw/main/scripts/install-manager-for-portable-version.bat) в каталог `ComfyUI_windows_portable`
  3. Дважды щёлкните по пакетному файлу, чтобы установить



Метод 3: comfy-cli (рекомендуется для новых установок)

comfy-cli предоставляет различные возможности для управления ComfyUI из CLI.**Требования** : Python 3, Git**Windows:**
    
    
     python -m venv venv
    venv\Scripts\activate
    pip install comfy-cli
    comfy install
    

**Linux/macOS:**
    
    
     python -m venv venv
    . venv/bin/activate
    pip install comfy-cli
    comfy install
    

См. также: [документация comfy-cli](https://docs.comfy.org/ru/comfy-cli/getting-started)

Метод 4: Linux + venv

**Требования** : python-is-python3, python3-venv, git

  1. Скачайте [install-comfyui-venv-linux.sh](https://github.com/comfy-org/ComfyUI-Manager/raw/main/scripts/install-comfyui-venv-linux.sh) в пустой каталог установки
  2. Выполните: 
         
         chmod +x install-comfyui-venv-linux.sh
         ./install-comfyui-venv-linux.sh
         

  3. Запустите ComfyUI с помощью `./run_gpu.sh` или `./run_cpu.sh`



**Меры предосторожности при установке:**

  * Файлы ComfyUI-Manager должны находиться строго по пути `ComfyUI/custom_nodes/comfyui-manager`
  * Не распаковывайте архив напрямую в `ComfyUI/custom_nodes` (такие файлы, как `__init__.py`, не должны находиться в этом каталоге)
  * Не устанавливайте в пути вида `ComfyUI/custom_nodes/ComfyUI-Manager/ComfyUI-Manager` или `ComfyUI/custom_nodes/ComfyUI-Manager-main`



Последнее изменение 25 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/manager/install.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/manager/install)

[Обзор](https://docs.comfy.org/ru/manager/overview)[Новый интерфейс](https://docs.comfy.org/ru/manager/pack-management)
