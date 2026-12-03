---
url: https://docs.comfy.org/ru/installation/manual_install/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c ComfyUI \u0432\u0440\u0443\u0447\u043d\u0443\u044e (Windows, macOS, Linux) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:10.472757+00:00
---

# Установить ComfyUI вручную (Windows, macOS, Linux) - ComfyUI

> Source: https://docs.comfy.org/ru/installation/manual_install/

## На этой странице

Наверх

  * Создать виртуальное окружение
  * Клонирование репозитория с кодом ComfyUI
  * Установить зависимости GPU и ComfyUI
  * Как обновить ComfyUI
  * Добавление дополнительных путей к моделям
    * Открыть файл конфигурации
    * Пример структуры
    * Добавление дополнительного пути к пользовательским узлам
  * Часто задаваемые вопросы
    * Как остановить ComfyUI или выйти из него



Портативная версия (свой хостинг)

# Установить ComfyUI вручную (Windows, macOS, Linux)

Копировать страницуКопировать страницу

Ручная установка ComfyUI в Windows, macOS или Linux: виртуальное окружение, клонирование репозитория, зависимости для GPU и запуск.

Копировать страницуКопировать страницу

Установка ComfyUI в основном состоит из нескольких шагов:

  1. Создать виртуальное окружение (чтобы не загрязнять системное окружение Python)
  2. Клонировать репозиторий с кодом ComfyUI
  3. Установить зависимости
  4. Запустить ComfyUI

Также можно обратиться к [ComfyUI CLI](https://docs.comfy.org/ru/comfy-cli/getting-started), чтобы установить ComfyUI. Это инструмент командной строки, который позволяет легко установить ComfyUI и управлять его зависимостями.

## Создать виртуальное окружение

Независимые виртуальные окружения необходимы, поскольку зависимости ComfyUI могут конфликтовать с другими зависимостями в системе, а также это позволяет не засорять системное окружение Python.

[Установите Miniconda](https://docs.anaconda.com/free/miniconda/index.html#latest-miniconda-installer-links). Это поможет установить правильные версии Python и других библиотек, необходимых ComfyUI. Создайте окружение с помощью Conda.
    
    
    conda create -n comfyenv
    conda activate comfyenv
    

## Клонирование репозитория с кодом ComfyUI

Убедитесь, что в вашей системе установлен [Git](https://git-scm.com/downloads). Сначала откройте терминал (командную строку), затем склонируйте репозиторий с кодом.

  * Windows

  * Linux

  * MacOS




Если вы не установили Microsoft Visual C++ Redistributable, установите его [здесь.](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

Откройте приложение Terminal.

Откройте [приложение Terminal](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac).
    
    
    git clone https://github.com/Comfy-Org/ComfyUI.git
    

## Установить зависимости GPU и ComfyUI

1

Установить зависимости GPU

Установить зависимости GPU

Nvidia
    
    
    pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
    

Кроме того, можно установить ночную версию PyTorch.

Установить ночную версию

Установка ночной версии (может быть рискованнее)
    
    
    pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu132
    

AMD

Для Linux установите версию PyTorch для ROCm 7.2:
    
    
    pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm7.2
    

Кроме того, можно установить ночную версию PyTorch (ROCm 7.2).

Установить ночную версию

Установка ночной версии (может быть рискованнее)
    
    
    pip3 install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/rocm7.2
    

Для Windows используйте [пакеты PyTorch для нескольких архитектур](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html) от AMD с ROCm 10.0. Дополнительные компоненты `device-*` автоматически устанавливают ядра вашей GPU и соответствующую среду выполнения ROCm; отдельная установка HIP SDK не требуется. Используйте Windows 11, актуальный [драйвер AMD](https://www.amd.com/en/support/download/drivers.html) и 64-битный Python 3.13.В команде установки ниже используется `device-all`, чтобы установить ядра для всех поддерживаемых GPU. Чтобы уменьшить размер загрузки и занимаемое место, можно заменить **оба** вхождения `device-all` на компонент для вашей GPU:

GPU| Дополнительный компонент  
---|---  
RX 9070 / XT, Radeon AI PRO R9700| `device-gfx1201`  
RX 9060 / XT| `device-gfx1200`  
RX 7900 XT / XTX| `device-gfx1100`  
RX 7700 XT / 7800 XT| `device-gfx1101`  
RX 7600 / XT| `device-gfx1102`  
Ryzen AI Max / Max+ (Strix Halo)| `device-gfx1151`  
  
В таблице приведены только примеры. GPU, которой нет в таблице, всё равно может поддерживаться: поддерживаются архитектуры RDNA 2, RDNA 3, RDNA 3.5 и RDNA 4. Оставьте `device-all`, чтобы установить ядра для всех поддерживаемых целей. Для других моделей см. [таблицу целей GPU](https://github.com/ROCm/TheRock/blob/main/RELEASES.md#gfx-target-lookup-table) и [матрицу совместимости ROCm](https://rocm.docs.amd.com/en/docs-10.0.0/compatibility/compatibility-matrix.html).
    
    
    pip install --index-url https://stable.repo.amd.com/rocm/whl-next/ "torch[device-all]==2.13.0+rocm10.0.0" "torchvision[device-all]==0.28.0+rocm10.0.0" "torchaudio==2.11.0.2+rocm10.0.0"
    

Mac ARM Silicon
    
    
    conda install pytorch-nightly::pytorch torchvision torchaudio -c pytorch-nightly
    

Intel

Графические процессоры Intel Arc (Arc A-Series, Arc B-Series и процессоры Core Ultra с графикой Arc) поддерживаются через нативный XPU-бэкенд PyTorch. В графических процессорах Intel используется XPU, а не CUDA.
    
    
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/xpu
    

Убедитесь, что ваш [драйвер Intel GPU](https://www.intel.com/content/www/us/en/developer/articles/tool/pytorch-prerequisites-for-intel-gpu.html) установлен и обновлён. Не устанавливайте wheel-пакеты для CUDA. Если ComfyUI по-прежнему не обнаруживает GPU, см. [Устранение проблем с Intel GPU](https://docs.comfy.org/ru/troubleshooting/overview#%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D1%8B-%D1%81-gpu-intel).

2

Установить зависимости ComfyUI
    
    
    cd ComfyUI
    pip install -r requirements.txt
    

3

Запустить ComfyUI

Запустить приложение
    
    
    cd ComfyUI
    python main.py
    

Выполните `python main.py --help`, чтобы получить встроенную справку, или обратитесь к [ссылке по флагам запуска](https://docs.comfy.org/ru/development/comfyui-server/startup-flags), где приведён полный список параметров командной строки.

Для расширенной настройки сервера (пользовательский порт, доступ по локальной сети, режимы VRAM и другое) см. [справочник по флагам запуска](https://docs.comfy.org/ru/development/comfyui-server/startup-flags).

## Как обновить ComfyUI

1

Получить последнюю версию кода

С помощью командной строки перейдите в каталог установки ComfyUI, затем получите последнюю версию кода.
    
    
    cd <installation path>/ComfyUI
    git pull
    

2

Установить зависимости

С помощью командной строки перейдите в каталог установки ComfyUI, затем установите зависимости.

Необходимо убедиться, что текущая среда Python является виртуальной средой ComfyUI, иначе зависимости будут установлены в системную среду Python, что приведёт к её загрязнению.
    
    
        pip install -r requirements.txt
    

## Добавление дополнительных путей к моделям

Если вы хотите хранить файлы моделей вне `ComfyUI/models`, причины могут быть следующими:

  * У вас несколько экземпляров ComfyUI, и вы хотите, чтобы они использовали общие файлы моделей и экономили место на диске
  * Вы используете разные GUI-программы (например, WebUI) и хотите, чтобы они работали с одними и теми же файлами моделей
  * Файлы моделей не распознаются или не находятся

Мы предоставляем способ добавлять дополнительные пути поиска моделей через файл конфигурации `extra_model_paths.yaml`.

### Открыть файл конфигурации

  * Portable/Ручная установка

  * Comfy Desktop




Для версии ComfyUI, установленной как [portable](https://docs.comfy.org/ru/installation/comfyui_portable_windows) или [вручную](https://docs.comfy.org/ru/installation/manual_install), в корневом каталоге ComfyUI есть пример файла `extra_model_paths.yaml.example`:
    
    
    ComfyUI/extra_model_paths.yaml.example
    

Скопируйте его и переименуйте в `extra_model_paths.yaml`. Оставьте файл в корневом каталоге ComfyUI: `ComfyUI/extra_model_paths.yaml`. Пример конфигурации также доступен [здесь](https://github.com/Comfy-Org/ComfyUI/blob/master/extra_model_paths.yaml.example)

Если вы используете приложение [Comfy Desktop](https://docs.comfy.org/ru/installation/desktop/overview#install-comfy-desktop-for-your-os), нажмите меню-капсулу в верхней части приложения, откройте вкладку **Storage** и добавьте там каталоги моделей. Меню-капсула есть только в настольном приложении, а не при работе ComfyUI в браузере.![Меню-капсула Comfy Desktop: вкладка «Storage» с настройками каталогов моделей](https://mintcdn.com/dripart/p_8CHAm1Eb5_A3Ke/images/concepts/models_desktop_storage_tab.png?fit=max&auto=format&n=p_8CHAm1Eb5_A3Ke&q=85&s=423692fae08989a704da0a4c2143ef3b)Или откройте файл напрямую:

  * Windows

  * macOS



    
    
    C:\Users\YourUsername\AppData\Roaming\ComfyUI\extra_models_config.yaml
    
    
    
    ~/Library/Application Support/ComfyUI/extra_models_config.yaml
    

Файл должен оставаться в том же каталоге; не переносите его в другое место.

Если файла нет, создайте его в любом текстовом редакторе.

### Пример структуры

Предположим, вы хотите добавить в ComfyUI следующие пути к моделям:
    
    
    📁 YOUR_PATH/
      ├── 📁models/
      |   ├── 📁 loras/
      |   │   └── xxxxx.safetensors
      |   ├── 📁 checkpoints/
      |   │   └── xxxxx.safetensors
      |   ├── 📁 vae/
      |   │   └── xxxxx.safetensors
      |   └── 📁 controlnet/
      |       └── xxxxx.safetensors
    

Тогда файл `extra_model_paths.yaml` можно настроить так, чтобы ComfyUI распознавал пути к моделям на вашем устройстве:
    
    
    my_custom_config:
        base_path: YOUR_PATH
        loras: models/loras/
        checkpoints: models/checkpoints/
        vae: models/vae/
        controlnet: models/controlnet/
    

или
    
    
    my_custom_config:
        base_path: YOUR_PATH/models/
        loras: loras
        checkpoints: checkpoints
        vae: vae
        controlnet: controlnet
    

В настольной версии добавляйте конфигурацию к существующему пути, не перезаписывая конфигурацию путей, созданную при установке. Перед изменением сделайте резервную копию файла, чтобы восстановить его в случае ошибки.

Другие параметры конфигурации см. в стандартном файле [extra_model_paths.yaml.example](https://github.com/Comfy-Org/ComfyUI/blob/master/extra_model_paths.yaml.example). После сохранения **перезапустите ComfyUI** , чтобы изменения вступили в силу. Ниже приведён исходный пример конфигурации:
    
    
    #Переименуйте этот файл в extra_model_paths.yaml, и ComfyUI загрузит его
    
    
    #конфигурация для a1111 ui
    #достаточно изменить base_path на путь, по которому установлен ваш интерфейс
    a111:
        base_path: path/to/stable-diffusion-webui/
    
        checkpoints: models/Stable-diffusion
        configs: models/Stable-diffusion
        vae: models/VAE
        loras: |
             models/Lora
             models/LyCORIS
        upscale_models: |
                      models/ESRGAN
                      models/RealESRGAN
                      models/SwinIR
        embeddings: embeddings
        hypernetworks: models/hypernetworks
        controlnet: models/ControlNet
    
    #конфигурация для comfyui
    #base_path должен указывать либо на существующую установку Comfy, либо на общий каталог, где хранятся все ваши модели, LoRA и т. д.
    
    #comfyui:
    #     base_path: path/to/comfyui/
    #     # is_default помечает эти каталоги как первые в списке и используемые по умолчанию, например для загрузок
    #     #is_default: true
    #     checkpoints: models/checkpoints/
    #     clip: models/clip/
    #     clip_vision: models/clip_vision/
    #     configs: models/configs/
    #     controlnet: models/controlnet/
    #     diffusion_models: |
    #                  models/diffusion_models
    #                  models/unet
    #     embeddings: models/embeddings/
    #     loras: models/loras/
    #     upscale_models: models/upscale_models/
    #     vae: models/vae/
    
    #other_ui:
    #    base_path: path/to/ui
    #    checkpoints: models/checkpoints
    #    gligen: models/gligen
    #    custom_nodes: path/custom_nodes
    
    

Например, если ваш WebUI находится в `D:\stable-diffusion-webui\`, измените конфигурацию так:
    
    
    a111:
        base_path: D:\stable-diffusion-webui\
        checkpoints: models/Stable-diffusion
        configs: models/Stable-diffusion
        vae: models/VAE
        loras: |
             models/Lora
             models/LyCORIS
        upscale_models: |
                      models/ESRGAN
                      models/RealESRGAN
                      models/SwinIR
        embeddings: embeddings
        hypernetworks: models/hypernetworks
        controlnet: models/ControlNet
    

### Добавление дополнительного пути к пользовательским узлам

Помимо внешних моделей, можно добавить пути к пользовательским узлам, которые находятся вне стандартного каталога ComfyUI.

Учтите, что это не меняет стандартный путь установки пользовательских узлов, а добавляет дополнительный путь поиска при запуске ComfyUI. Зависимости пользовательских узлов всё равно нужно установить в соответствующем окружении, чтобы среда выполнения была полной.

Ниже приведён простой пример конфигурации (macOS). Измените его под вашу ситуацию, добавьте в соответствующий файл конфигурации, сохраните и перезапустите ComfyUI, чтобы изменения вступили в силу:
    
    
    my_custom_nodes:
      custom_nodes: /Users/your_username/Documents/extra_custom_nodes
    

## Часто задаваемые вопросы

**Docker:** ComfyUI не предоставляет официальный Docker-образ. Если вы хотите запустить ComfyUI в контейнере, можно использовать образы, поддерживаемые сообществом, с [Docker Hub](https://hub.docker.com/search?q=comfyui). Эти образы **не поддерживаются официально Comfy-Org** , и команда ComfyUI их не поддерживает. Используйте их на свой страх и риск.

### Как остановить ComfyUI или выйти из него

Нажмите **Ctrl+C** в окне терминала, где запущен ComfyUI, или просто закройте окно терминала.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/manual_install.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/manual_install)

[Системные требования](https://docs.comfy.org/ru/installation/system_requirements)[Обновить ComfyUI](https://docs.comfy.org/ru/installation/update_comfyui)
