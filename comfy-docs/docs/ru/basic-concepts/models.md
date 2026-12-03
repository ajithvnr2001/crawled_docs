---
url: https://docs.comfy.org/ru/basic-concepts/models/
title: \u041c\u043e\u0434\u0435\u043b\u0438 ComfyUI: \u0444\u0430\u0439\u043b\u044b, \u043f\u0430\u043f\u043a\u0438 \u0438 \u0443\u0437\u043b\u044b \u0437\u0430\u0433\u0440\u0443\u0437\u043a\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:22.652897+00:00
---

# Модели ComfyUI: файлы, папки и узлы загрузки - ComfyUI

> Source: https://docs.comfy.org/ru/basic-concepts/models/

## На этой странице

Наверх

  * Модели простыми словами
    * Поддерживаемые модели в ComfyUI
  * Использовать модели в ComfyUI
    * Учитывайте большие объёмы загрузки
  * Помимо основного чекпойнта
  * Удалить модели
  * Добавление дополнительных путей к моделям
    * Открыть файл конфигурации
    * Пример структуры
    * Добавление дополнительного пути к пользовательским узлам
  * Частые проблемы
  * Хотите немного больше контекста?



Базовые понятия

# Модели ComfyUI: файлы, папки и узлы загрузки

Копировать страницуКопировать страницу

Как файлы моделей используются в рабочих процессах ComfyUI: куда их класть, как загружать и что делать при ошибках.

Копировать страницуКопировать страницу

## Модели простыми словами

В ComfyUI **модели** представляют собой файлы весов, которые фактически выполняют ваш рабочий процесс. К ним относятся **чекпойнты** , **VAE** , **LoRA** , **ControlNet** и апскейлеры. Само приложение занимает мало места. Эти файлы **не** входят в комплект по умолчанию. Обычно вы **скачиваете их из интернета** , кладёте в `ComfyUI/models/` (или следуете подсказкам шаблона), а затем выбираете файл в нужном **узле-загрузчике** (на холсте они часто выглядят как узлы, имена которых начинаются с **Load**).

### Поддерживаемые модели в ComfyUI

  * **Встроенная поддержка от разработчиков намеренно ограничена** , но постепенно расширяется по мере развития ComfyUI и экосистемы открытого исходного кода. Когда модель получает полноценную поддержку, вы **обычно видите новую запись в[библиотеке шаблонов рабочих процессов](https://docs.comfy.org/ru/interface/features/template)**, где показаны ожидаемый граф и подходящая модель.
  * **Не каждый чекпойнт или файл весов работает сразу.** Для **моделей с нативной поддержкой и их типичных сопутствующих весов** держите ComfyUI **[обновлённым](https://docs.comfy.org/ru/installation/update_comfyui)** и убедитесь, что подходящий рабочий процесс есть в **[библиотеке шаблонов](https://docs.comfy.org/ru/interface/features/template)** , прежде чем решать, что ваши файлы лежат не в том месте.
  * **Многие другие модели подключаются через пользовательские узлы сообщества.** Пути, узлы-загрузчики и структура графа могут отличаться от общих указаний про `ComfyUI/models/` на этой странице. **Всегда следуйте README или документации проекта.** ComfyUI легко расширяется, поэтому реализации у разных авторов различаются. Об установке и решении проблем см. [Как установить пользовательские узлы](https://docs.comfy.org/ru/installation/install_custom_node).



## Использовать модели в ComfyUI

  1. **Поместите файлы в нужное место.** Скачайте их с сайтов сообщества, например с [Hugging Face](https://huggingface.co), [Civitai](https://civitai.green) или со страницы проекта на [GitHub](https://github.com), а затем положите в `ComfyUI/models/` в подпапку, соответствующую типу модели (например, `checkpoints`, `loras`, `vae`).
  2. **Добавьте соответствующий узел-загрузчик.** Выберите загрузчик для этого типа модели (checkpoint, LoRA, VAE и т. д.). В списке узлов их названия часто начинаются с **Load**.
  3. **Выберите файл** в выпадающем списке этого узла-загрузчика.
  4. **Подключите узел-загрузчик** к остальному графу. Если вы копировали файлы вручную, пока ComfyUI был открыт, **перезапустите** приложение (или обновите по необходимости), чтобы списки обновились.



### Учитывайте большие объёмы загрузки

Одна генеративная модель часто занимает **много гигабайт**. Заранее оцените место на диске и время, необходимое для загрузки или синхронизации.

## Помимо основного чекпойнта

Основной диффузионный чекпойнт делает многое, но многие рабочие процессы добавляют **более мелкие вспомогательные модели** , например:

  * **LoRA** : лёгкие дополнения, настроенные на стиль, персонажа или концепцию
  * **ControlNet** : дополнительное направление по рёбрам, глубине, позе и т. д.
  * **Инпейтинг** : заливка или замена областей внутри существующего изображения

![вспомогательные модели](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/concepts/core-concepts_auxiliary-model.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=0f49a29f61c23ccd32ec5a15207b8f9c)

## Удалить модели

В интерфейсе пока нет кнопки «удалить». Чтобы удалить модель, **удалите её файл** (или файлы) из папки внутри `ComfyUI/models/`, куда вы её поместили.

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
    

## Частые проблемы

Поддерживает ли ComfyUI модели в формате GGUF?

ComfyUI не поддерживает модели в формате GGUF нативно. Чтобы использовать модели GGUF, необходимо установить пользовательские узлы от сообщества, например [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF).

Почему я не вижу свою модель?

Если вы установили модель, но не можете найти её в ComfyUI, выполните следующие шаги:

  * Убедитесь, что модель находится в правильном месте:
    * Путь по умолчанию: `ComfyUI/models/` (например, `checkpoints`, `loras`, `vae`)
    * Для **Comfy Desktop** : нажмите на меню-капсулу в верхней части приложения, затем откройте вкладку **Storage** , чтобы проверить каталоги моделей. Капсула есть только в десктопном приложении, но не при запуске ComfyUI в браузере.
![Меню-капсула Comfy Desktop: вкладка Storage с настройками каталогов моделей](https://mintcdn.com/dripart/p_8CHAm1Eb5_A3Ke/images/concepts/models_desktop_storage_tab.png?fit=max&auto=format&n=p_8CHAm1Eb5_A3Ke&q=85&s=423692fae08989a704da0a4c2143ef3b)
  * Нажмите клавишу `r`, чтобы обновить определения узлов, и ComfyUI сможет обнаружить модель
  * Перезапустите ComfyUI
  * Убедитесь, что в узле загрузки выбрана правильная модель



## Хотите немного больше контекста?

Что здесь понимается под «моделью»?

Здесь **модель** это файл данных, в котором закодировано то, чему научилась сеть. В нём достаточно информации, чтобы превращать входы (например, текст и шум) в выходы (например, изображение). Типичные примеры в рабочих процессах с изображениями: диффузионные чекпойнты, текстовые и визуальные энкодеры, такие как **CLIP** , и **апскейлеры** вроде RealESRGAN.

Базовые модели и варианты от сообщества

Крупные **базовые** модели от лабораторий и open-source проектов являются универсальными. Сообщество часто **дообучает** их или объединяет в новые чекпойнты и LoRA, которые лучше выглядят в определённом стиле, работают немного легче или добавляют новое поведение. Это похоже на выбор любимого чекпойнта на Civitai или Hugging Face.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/basic-concepts/models.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/basic-concepts/models)

[Связи](https://docs.comfy.org/ru/basic-concepts/links)[Зависимости](https://docs.comfy.org/ru/basic-concepts/dependencies)
