---
url: https://docs.comfy.org/ru/tutorials/flux/flux-1-controlnet/
title: FLUX.1 ControlNet \u0432 ComfyUI: \u0443\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0441\u0442\u0440\u0443\u043a\u0442\u0443\u0440\u043e\u0439 \u043f\u043e Canny \u0438 Depth - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:26.551173+00:00
---

# FLUX.1 ControlNet в ComfyUI: управление структурой по Canny и Depth - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux-1-controlnet/

## На этой странице

Наверх

  * Введение в модели ControlNet для FLUX.1
  * Полная версия рабочего процесса FLUX.1-Canny-dev
    * Модель Flux.1 Canny
    * 1\. Рабочий процесс и ресурсы
    * 2\. Ручная установка моделей
    * 3\. Пошаговое выполнение рабочего процесса
    * 4\. Начните экспериментировать
  * Рабочий процесс FLUX.1-Depth-dev-lora
    * Flux.1 Depth LoRA
    * 1\. Рабочий процесс и ресурсы
    * 2\. Ручное скачивание моделей
    * 3\. Пошаговое выполнение рабочего процесса
    * 4\. Начните экспериментировать
  * Версии ControlNet для Flux от сообщества



FLUX

# FLUX.1 ControlNet в ComfyUI: управление структурой по Canny и Depth

Копировать страницуКопировать страницу

Структурное управление FLUX.1 в ComfyUI с моделями Canny и Depth dev на 12B, рабочим процессом Depth LoRA и ControlNet от сообщества.

Копировать страницуКопировать страницу

![ControlNet Canny для Flux.1](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux-1-canny-controlnet.png?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=9796a0a85863c068c836ff7351b21729) ![ControlNet глубины для Flux.1](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux-1-depth-controlnet.png?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=34c23b4e92011bb86fe97bc966441d80)

## Введение в модели ControlNet для FLUX.1

FLUX.1 Canny и Depth представляют собой две мощные модели из набора [FLUX.1 Tools](https://blackforestlabs.ai/flux-1-tools/), выпущенного [Black Forest Labs](https://blackforestlabs.ai/). Этот набор инструментов призван добавить в FLUX.1 возможности управления и направления, позволяя пользователям изменять и пересоздавать реальные или сгенерированные изображения. **FLUX.1-Depth-dev** и **FLUX.1-Canny-dev** представляют собой модели Rectified Flow Transformer с 12B параметров, которые могут генерировать изображения по текстовому описанию, сохраняя структурные особенности входного изображения. Версия Depth сохраняет пространственную структуру исходного изображения с помощью методов извлечения карты глубины, а версия Canny использует методы детекции краёв, чтобы сохранить структурные особенности исходного изображения, что позволяет пользователям выбирать подходящий метод управления в зависимости от задач. Обе модели обладают следующими особенностями:

  * Высочайшее качество результата и передача деталей
  * Отличное следование промпту при сохранении согласованности с оригинальным изображением
  * Обучены с использованием методов направленной дистилляции для повышения эффективности
  * Открытые веса для сообщества исследователей
  * API-интерфейсы (версия pro) и открытые веса (версия dev)

Кроме того, Black Forest Labs предоставляет версии-адаптеры **FLUX.1-Depth-dev-lora** и **FLUX.1-Canny-dev-lora** , извлечённые из полных моделей. Их можно применить к базовой модели FLUX.1 [dev], чтобы получить аналогичную функциональность при меньшем размере файла, что особенно удобно в условиях ограниченных ресурсов. Чтобы выполнить примеры рабочих процессов, мы будем использовать полную версию **FLUX.1-Canny-dev** и **FLUX.1-Depth-dev-lora**.

Метаданные всех изображений рабочих процессов содержат информацию для скачивания соответствующих моделей. Загрузить рабочие процессы можно так:

  * Перетащите их прямо в ComfyUI
  * Или через меню `Workflows` -> `Open（ctrl+o）`

Если вы не используете десктопную версию или некоторые модели не скачиваются автоматически, обратитесь к разделам о ручной установке, чтобы сохранить файлы моделей в соответствующую папку.Для предобработчиков изображений можно использовать следующие пользовательские узлы, чтобы выполнить предобработку изображения. В этом примере мы подадим на вход уже обработанные изображения.

  * [ComfyUI-Advanced-ControlNet](https://github.com/Kosinkadink/ComfyUI-Advanced-ControlNet)
  * [ComfyUI ControlNet aux](https://github.com/Fannovel16/comfyui_controlnet_aux)



## Полная версия рабочего процесса FLUX.1-Canny-dev

### Модель Flux.1 Canny

Генерируйте изображения по результатам детекции границ с помощью Flux.1 Canny. ![Предпросмотр рабочего процесса Flux.1 Canny](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux_canny_model_example-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Flux.1 Canny” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flux_canny_model_example_input_image.png

Узел `LoadImage` 17 · `flux_canny_model_example_input_image.png`

![flux_canny_model_example_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_canny_model_example_input_image.png)

### 1\. Рабочий процесс и ресурсы

### 2\. Ручная установка моделей

Если вы ранее использовали [полную версию рабочих процессов, связанных с Flux](https://docs.comfy.org/ru/tutorials/flux/flux-1-text-to-image), вам достаточно скачать только файл модели **flux1-canny-dev.safetensors**. Поскольку сначала необходимо принять условия [black-forest-labs/FLUX.1-Canny-dev](https://huggingface.co/black-forest-labs/FLUX.1-Canny-dev), перейдите на страницу [black-forest-labs/FLUX.1-Canny-dev](https://huggingface.co/black-forest-labs/FLUX.1-Canny-dev) и убедитесь, что вы приняли соответствующие условия, как показано на изображении ниже.![Соглашение Flux](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux1_canny_dev_agreement.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=64b9b0d0d2b8dd332dc1184dde9689be)

Полный список моделей:

  * [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors?download=true)
  * [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors?download=true)
  * [ae.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors?download=true)
  * [flux1-canny-dev.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-Canny-dev/blob/main/flux1-canny-dev.safetensors?download=true) (Убедитесь, что вы приняли условия соответствующего репозитория)

Расположение файлов:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors
    │   │   └── t5xxl_fp16.safetensors
    │   ├── vae/
    │   │   └── ae.safetensors
    │   └── diffusion_models/
    │       └── flux1-canny-dev.safetensors
    

### 3\. Пошаговое выполнение рабочего процесса

![Пошаговый процесс Flux.1 Canny ControlNet в ComfyUI](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flow_diagram_flux_1_canny_dev.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=9dfe7fc30106a96d837a93cb27958e42)

  1. Убедитесь, что в узле `Load VAE` загружен `ae.safetensors`
  2. Убедитесь, что в узле `Load Diffusion Model` загружен `flux1-canny-dev.safetensors`
  3. Убедитесь, что в узле `DualCLIPLoader` загружены следующие модели: 
     * clip_name1: t5xxl_fp16.safetensors
     * clip_name2: clip_l.safetensors
  4. Загрузите предложенное входное изображение в узле `Load Image`
  5. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



### 4\. Начните экспериментировать

Попробуйте использовать модель [FLUX.1-Depth-dev](https://huggingface.co/black-forest-labs/FLUX.1-Depth-dev), чтобы выполнить версию рабочего процесса для Depth В качестве входных данных можно использовать изображение ниже ![Карта глубины помещения ComfyUI](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth-t2i-adapter_input.png) Или используйте следующие пользовательские узлы для предварительной обработки изображения:

  * [ComfyUI-Advanced-ControlNet](https://github.com/Kosinkadink/ComfyUI-Advanced-ControlNet)
  * [ComfyUI ControlNet aux](https://github.com/Fannovel16/comfyui_controlnet_aux)



## Рабочий процесс FLUX.1-Depth-dev-lora

### Flux.1 Depth LoRA

Генерируйте изображения на основе информации о глубине с помощью Flux.1 LoRA. ![Предпросмотр рабочего процесса Flux.1 Depth LoRA](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux_depth_lora_example-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Flux.1 Depth LoRA” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flux_depth_lora_example_input_image.png

Узел `LoadImage` 17 · `flux_depth_lora_example_input_image.png`

![flux_depth_lora_example_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_depth_lora_example_input_image.png)

### 1\. Рабочий процесс и ресурсы

### 2\. Ручное скачивание моделей

Если вы ранее использовали [полную версию рабочих процессов, связанных с Flux](https://docs.comfy.org/ru/tutorials/flux/flux-1-text-to-image), то вам достаточно скачать только файл модели **flux1-depth-dev-lora.safetensors**.

Полный список моделей:

  * [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors?download=true)
  * [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors?download=true)
  * [ae.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors?download=true)
  * [flux1-dev.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/flux1-dev.safetensors?download=true)
  * [flux1-depth-dev-lora.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-Depth-dev-lora/blob/main/flux1-depth-dev-lora.safetensors?download=true)

Расположение файлов:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors
    │   │   └── t5xxl_fp16.safetensors
    │   ├── vae/
    │   │   └── ae.safetensors
    │   ├── diffusion_models/
    │   │   └── flux1-dev.safetensors
    │   └── loras/
    │       └── flux1-depth-dev-lora.safetensors
    

### 3\. Пошаговое выполнение рабочего процесса

![Пошаговый процесс ComfyUI Flux.1 Depth ControlNet](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flow_diagram_flux_1_depth_dev_lora.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=ea682a93040eac4c930e05a66e08dd7f)

  1. Убедитесь, что в узле `Load Diffusion Model` загружен файл `flux1-dev.safetensors`
  2. Убедитесь, что в узле `LoraLoaderModelOnly` загружен файл `flux1-depth-dev-lora.safetensors`
  3. Убедитесь, что в узле `DualCLIPLoader` загружены следующие модели: 
     * clip_name1: t5xxl_fp16.safetensors
     * clip_name2: clip_l.safetensors
  4. Загрузите предоставленное входное изображение в узел `Load Image`
  5. Убедитесь, что в узле `Load VAE` загружен файл `ae.safetensors`
  6. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



### 4\. Начните экспериментировать

Попробуйте использовать модель [FLUX.1-Canny-dev-lora](https://huggingface.co/black-forest-labs/FLUX.1-Canny-dev-lora), чтобы реализовать версию рабочего процесса с Canny Используйте [ComfyUI-Advanced-ControlNet](https://github.com/Kosinkadink/ComfyUI-Advanced-ControlNet) или [ComfyUI ControlNet aux](https://github.com/Fannovel16/comfyui_controlnet_aux) для предварительной обработки изображений

## Версии ControlNet для Flux от сообщества

XLab, а также InstantX и Shakker Labs выпустили ControlNet для Flux. **InstantX:**

  * [FLUX.1-dev-Controlnet-Canny](https://huggingface.co/InstantX/FLUX.1-dev-Controlnet-Canny/blob/main/diffusion_pytorch_model.safetensors)
  * [FLUX.1-dev-ControlNet-Depth](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Depth/blob/main/diffusion_pytorch_model.safetensors)
  * [FLUX.1-dev-ControlNet-Union-Pro](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro/blob/main/diffusion_pytorch_model.safetensors)

**XLab** : [flux-controlnet-collections](https://huggingface.co/XLabs-AI/flux-controlnet-collections) Поместите эти файлы в каталог `ComfyUI/models/controlnet`. Вы можете открыть [пример ControlNet для Flux](https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/refs/heads/master/flux/flux_controlnet_example.png), чтобы получить соответствующее изображение рабочего процесса, а в качестве входного изображения использовать изображение [отсюда](https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/refs/heads/master/flux/girl_in_field.png).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux-1-controlnet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux-1-controlnet)

[Flux.1 fill dev](https://docs.comfy.org/ru/tutorials/flux/flux-1-fill-dev)[Qwen-Image-2.1](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-2-1)
