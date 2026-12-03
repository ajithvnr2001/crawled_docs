---
url: https://docs.comfy.org/ru/installation/comfyui_portable_windows/
title: ComfyUI Portable \u0434\u043b\u044f Windows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:09.065418+00:00
---

# ComfyUI Portable для Windows - ComfyUI

> Source: https://docs.comfy.org/ru/installation/comfyui_portable_windows/

## На этой странице

Наверх

  * Скачать ComfyUI Portable
  * Добавление дополнительных путей к моделям
    * Открыть файл конфигурации
    * Пример структуры
    * Добавление дополнительного пути к пользовательским узлам
  * Первая генерация изображения
  * Дополнительные инструкции по ComfyUI Portable
    * 1\. Обновить ComfyUI Portable
    * 2\. Настроить доступ по локальной сети для ComfyUI Portable
    * 3\. Установить дополнительные пакеты Python



Портативная версия (свой хостинг)

# ComfyUI Portable для Windows

Копировать страницуКопировать страницу

ComfyUI Portable для Windows: автономный пакет со встроенным Python и сборками CUDA для видеокарт NVIDIA. Распакуйте архив и запустите.

Копировать страницуКопировать страницу

**ComfyUI Portable** представляет собой автономную упакованную полную версию ComfyUI для Windows, в которую включён отдельный **Python (python_embeded)** , необходимый для работы ComfyUI. Чтобы начать работу, достаточно распаковать архив. В этом разделе руководства описано, как установить ComfyUI Portable.

## Скачать ComfyUI Portable

Выберите пакет для скачивания, соответствующий типу вашей GPU. ComfyUI Portable предоставляет отдельные пакеты для разного оборудования GPU.

  * Nvidia GPU

  * AMD GPU

  * Intel GPU




### Стандартная портативная сборка для GPU Nvidia

## Nvidia GPU (CUDA 13.0, Python 3.13)

Для современных GPU Nvidia (серия RTX)

## Nvidia GPU (CUDA 12.6, Python 3.12)

Для GPU Nvidia серии 10 и старше

## Nvidia GPU on Windows ARM64 (Python 3.14)

Для устройств Windows on ARM с GPU Nvidia

Скачайте файл и распакуйте его с помощью [7-ZIP](https://7-zip.org/). Структура распакованной папки:
    
    
    ComfyUI_windows_portable
    ├── 📂ComfyUI                   // Основная программа ComfyUI
    ├── 📂python_embeded            // Независимое окружение Python
    ├── 📂update                    // Пакетные скрипты для обновления портативной версии
    ├── 📂advanced                  // Дополнительные средства запуска: run_cpu.bat (только CPU), run_nvidia_gpu_fast_fp16_accumulation.bat, run_nvidia_gpu_disable_api_nodes.bat
    ├── README_VERY_IMPORTANT.txt   // Инструкции по использованию ComfyUI Portable на английском
    └── run_nvidia_gpu.bat          // Дважды щёлкните, чтобы запустить ComfyUI (Nvidia GPU)
    

Дважды щёлкните `run_nvidia_gpu.bat`, чтобы запустить ComfyUI.

### Портативная сборка для GPU AMD

## AMD GPU

Скачать для GPU AMD (ROCm)

Скачайте файл и распакуйте его с помощью [7-ZIP](https://7-zip.org/). Структура распакованной папки:
    
    
    ComfyUI_windows_portable_amd
    ├── 📂ComfyUI                   // Основная программа ComfyUI
    ├── 📂python_embeded            // Независимое окружение Python
    ├── 📂update                    // Пакетные скрипты для обновления портативной версии
    ├── README_VERY_IMPORTANT.txt   // Инструкции по использованию ComfyUI Portable на английском
    ├── run_amd_gpu_enable_dynamic_vram.bat // Запуск с включённой динамической VRAM
    └── run_amd_gpu.bat             // Дважды щёлкните, чтобы запустить ComfyUI (AMD GPU)
    

Дважды щёлкните `run_amd_gpu.bat`, чтобы запустить ComfyUI.

### Портативная сборка для GPU Intel

## Intel GPU

Скачать для GPU Intel

Скачайте файл и распакуйте его с помощью [7-ZIP](https://7-zip.org/). Структура распакованной папки:
    
    
    ComfyUI_windows_portable_intel
    ├── 📂ComfyUI                   // Основная программа ComfyUI
    ├── 📂python_embeded            // Независимое окружение Python
    ├── 📂update                    // Пакетные скрипты для обновления портативной версии
    └── run_intel_gpu.bat           // Дважды щёлкните, чтобы запустить ComfyUI (Intel GPU)
    

Дважды щёлкните `run_intel_gpu.bat`, чтобы запустить ComfyUI.

После загрузки и распаковки вы увидите, как выполняется команда, как показано на изображении ниже ![Командная строка ComfyUI Portable](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfyui-portable-cmd.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=27ead27f4bf5f09cabffc238e5a5890a) Когда вы увидите примерно то же, что на изображении
    
    
    To see the GUI go to: http://127.0.0.1:8188
    

это означает, что служба ComfyUI уже запущена. Обычно ComfyUI автоматически открывает ваш браузер по умолчанию и переходит на `http://127.0.0.1:8188`. Если браузер не открылся автоматически, откройте его вручную и перейдите по этому адресу.

Во время работы не закрывайте соответствующее окно командной строки, иначе ComfyUI остановит выполнение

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
    

## Первая генерация изображения

После успешной установки вы можете обратиться к разделу ниже, чтобы начать своё путешествие с ComfyUI~

## Первая генерация изображения

Это руководство поможет вам установить первую модель и выполнить генерацию «текст в изображение»

## Дополнительные инструкции по ComfyUI Portable

### 1\. Обновить ComfyUI Portable

Вы можете использовать пакетные команды в папке update, чтобы обновить версию ComfyUI Portable.
    
    
    ComfyUI_windows_portable
    └─ 📂update
       ├── update.py
       ├── update_comfyui.bat                          // Обновить ComfyUI до последнего коммита
       ├── update_comfyui_and_python_dependencies.bat  // Использовать только при проблемах со средой выполнения
       └── update_comfyui_stable.bat                   // Обновить ComfyUI до последней стабильной версии
    

### 2\. Настроить доступ по локальной сети для ComfyUI Portable

Если ComfyUI работает в локальной сети и вы хотите, чтобы другие устройства могли получить доступ к ComfyUI, можно изменить соответствующий файл `.bat` (например, `run_nvidia_gpu.bat`, `run_amd_gpu.bat` или `run_cpu.bat`, который находится в `advanced\` в новых пакетах NVIDIA и в корне пакета в старых) с помощью Блокнота, чтобы завершить настройку. В основном это делается добавлением `--listen`, чтобы указать адрес прослушивания. Ниже приведён пример команды в файле `run_nvidia_gpu.bat` с добавленным параметром `--listen`.
    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --listen --windows-standalone-build
    pause
    

После запуска ComfyUI вы заметите, что итоговый адрес запуска станет таким:
    
    
    Starting server
    
    To see the GUI go to: http://0.0.0.0:8188
    To see the GUI go to: http://[::]:8188
    

Вы можете нажать `WIN + R`, ввести `cmd`, чтобы открыть командную строку, затем ввести `ipconfig`, чтобы просмотреть локальный IP-адрес. После этого другие устройства смогут получить доступ к ComfyUI, введя `http://your-local-IP:8188` в браузере.

### 3\. Установить дополнительные пакеты Python

Портативная версия поставляется со встроенной средой Python (`python_embeded`). Чтобы установить дополнительные пакеты Python (например, оптимизации внимания, зависимости пользовательских узлов или другие инструменты), используйте pip встроенного Python из командной строки:
    
    
    # Сначала перейдите в папку портативной версии ComfyUI
    cd ComfyUI_windows_portable
    
    # Установите пакет с помощью встроенного Python
    .\python_embeded\python.exe -m pip install <package-name>
    

После установки пакета, который требует флага запуска, добавьте соответствующий флаг в ваш файл `.bat` (например, `run_nvidia_gpu.bat`):
    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --<startup-flag> --windows-standalone-build
    

Подробные указания по установке зависимостей пользовательских узлов см. в [руководстве по зависимостям пользовательских узлов](https://docs.comfy.org/ru/basic-concepts/custom-nodes).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/comfyui_portable_windows.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/comfyui_portable_windows)

[Comfy Cloud](https://docs.comfy.org/ru/get_started/cloud)[Portable (Local)](https://docs.comfy.org/ru/installation/comfyui_portable_windows)
