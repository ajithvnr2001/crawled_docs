---
url: https://docs.comfy.org/ru/tutorials/image/hidream/hidream-o1/
title: HiDream-O1-Image \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0438 \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.771966+00:00
---

# HiDream-O1-Image в ComfyUI: текст в изображение и редактирование - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/hidream/hidream-o1/

## На этой странице

Наверх

  * Версии модели
  * Полный рабочий процесс HiDream-O1-Image
    * HiDream O1 Full: генерация изображений
    * 1\. Скачать рабочий процесс
    * 2\. Скачать модели
    * 3\. Использовать рабочий процесс
  * Рабочий процесс HiDream-O1-Image Dev
    * HiDream O1 Dev
    * 1\. Скачать рабочий процесс
    * 2\. Скачать модели
    * 3\. Использовать рабочий процесс
  * Дополнительные примечания



HiDream

# HiDream-O1-Image в ComfyUI: текст в изображение и редактирование

Копировать страницуКопировать страницу

Генерация изображений до 2048 x 2048 с HiDream-O1-Image в ComfyUI: текст в изображение, редактирование по инструкции и персонализация.

Копировать страницуКопировать страницу

  * Локальные пользователи

  * Пользователи Cloud




Убедитесь, что ваш ComfyUI обновлён.

  * [Скачать ComfyUI](https://www.comfy.org/download)
  * [Руководство по обновлению](https://docs.comfy.org/ru/installation/update_comfyui)

Рабочие процессы из этого руководства можно найти в [шаблонах рабочих процессов](https://docs.comfy.org/ru/interface/features/template). Если вы не можете найти их в шаблонах, возможно, ваш ComfyUI устарел.Если при загрузке рабочего процесса отсутствуют узлы, возможные причины:

  1. Вы используете не последнюю версию ComfyUI (ночную версию)
  2. Некоторые узлы не удалось импортировать при запуске



  * [Cloud](https://cloud.comfy.org) обновляется ПОСЛЕ выпуска стабильной версии ComfyUI.

Поэтому, если в этом документе отсутствует какой-либо встроенный узел, это может быть связано с тем, что новые встроенные узлы ещё не выпущены в последней стабильной версии. Пожалуйста, дождитесь следующего стабильного релиза.

![Демонстрация HiDream-O1-Image](https://raw.githubusercontent.com/HiDream-ai/HiDream-O1-Image/main/assets/general.webp) HiDream-O1-Image представляет собой унифицированную базовую модель генерации изображений, открытую HiDream-ai 8 мая 2026 года. Построенная на Pixel-level Unified Transformer (UiT), она работает без внешних VAE или отдельных текстовых энкодеров и поддерживает **текст в изображение** , **редактирование изображений по инструкции** , **персонализацию по субъекту** и **генерацию раскадровок** с разрешением до 2,048 × 2,048. HiDream-O1-Image выпущена под [лицензией MIT](https://github.com/HiDream-ai/HiDream-O1-Image?tab=MIT-1-ov-file) и нативно поддерживается в ComfyUI (PR [#13817](https://github.com/Comfy-Org/ComfyUI/pull/13817)). [HiDream-O1-Image на GitHub](https://github.com/HiDream-ai/HiDream-O1-Image)

### Версии модели

Модель| Шаги вывода| Репозиторий  
---|---|---  
HiDream-O1-Image (Full)| 50| [🤗 HiDream-O1-Image](https://huggingface.co/HiDream-ai/HiDream-O1-Image)  
HiDream-O1-Image-Dev| 28| [🤗 HiDream-O1-Image-Dev](https://huggingface.co/HiDream-ai/HiDream-O1-Image-Dev)  
  
## Полный рабочий процесс HiDream-O1-Image

### HiDream O1 Full: генерация изображений

Введите текстовый промпт и при необходимости загрузите референсные изображения. Генерируйте изображение высокого разрешения до 2048x2048 в режимах текст в изображение, редактирования или персонализации по субъекту. ![Предпросмотр рабочего процесса HiDream O1 Full](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_hidream_o1-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «HiDream O1 Full» в Библиотеке шаблонов

**Пример результата** ![Пример результата HiDream O1 Full](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_hidream_o1.png)

### 1\. Скачать рабочий процесс

### 2\. Скачать модели

**Чекпойнт** : перепакован и квантован. Во всех вариантах для наихудших выбросов используется bf16, неиспользуемые слои deepstack удалены:

  * [hidream_o1_image_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_fp8_scaled.safetensors): FP8, использует fp8/mxfp8 matmul на безопасных слоях MLP для ускорения на поддерживаемом оборудовании
  * [hidream_o1_image_mxfp8.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_mxfp8.safetensors): квантованный вариант MXFP8
  * [hidream_o1_image_bf16.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_bf16.safetensors): полная точность bf16 (самый большой)

**Текстовый энкодер** (улучшение промпта): общий для всех версий:

  * [gemma4_e4b_it_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/gemma-4/blob/main/text_encoders/gemma4_e4b_it_fp8_scaled.safetensors)

**LoRA (необязательно)** : дистилляцию Dev можно также применить к модели Full в виде LoRA, что позволяет регулировать силу дистилляции (от [Kijai](https://huggingface.co/Kijai/hidream-O1-image_comfy)):

  * [hidream_o1_dev_lora_rank_64_bf16.safetensors](https://huggingface.co/Kijai/hidream-O1-image_comfy/blob/main/loras/hidream_o1_dev_lora_rank_64_bf16.safetensors): полный ранг
  * [hidream_o1_dev_lora_rank_64_bf16_pruned_v1.safetensors](https://huggingface.co/Kijai/hidream-O1-image_comfy/blob/main/loras/hidream_o1_dev_lora_rank_64_bf16_pruned_v1.safetensors): прореженный вариант
  * [hidream_o1_image_dev_2604_lora_avg_rankg_224_bf16.safetensors](https://huggingface.co/Kijai/hidream-O1-image_comfy/blob/main/loras/hidream_o1_image_dev_2604_lora_avg_rankg_224_bf16.safetensors): альтернативная дистилляция на основе чекпойнта


    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   ├── hidream_o1_image_fp8_scaled.safetensors
    │   │   ├── hidream_o1_image_mxfp8.safetensors
    │   │   └── hidream_o1_image_bf16.safetensors
    │   ├── 📂 loras/
    │   │   └── hidream_o1_dev_lora_rank_64_bf16.safetensors
    │   └── 📂 text_encoders/
    │       └── gemma4_e4b_it_fp8_scaled.safetensors
    

### 3\. Использовать рабочий процесс

  * Убедитесь, что `CheckpointLoaderSimple` загружает выбранный чекпойнт
  * Введите промпт в узле `CLIPTextEncode`
  * **Режим текст в изображение:** установите переключатель **«Switch to Image Edit»** в положение **off** (по умолчанию). Сэмплер будет использовать ваш текстовый промпт напрямую.
  * **Режим редактирования изображения:** установите **«Switch to Image Edit»** в положение **on** , затем загрузите референсное изображение в узле `Load Image` и подключите его к `HiDreamO1ReferenceImages`.



> **Примечание:** сэмплер O1 выдаёт латентные сэмплы, которые нужно декодировать через узел `VAEDecode` с помощью VAE, загруженного через `CheckpointLoaderSimple`.

## Рабочий процесс HiDream-O1-Image Dev

### HiDream O1 Dev

Введите текстовый промпт и необязательные референсные изображения. Сгенерируйте изображение высокого разрешения (до 2048x2048) с поддержкой режима текст в изображение, редактирования изображений и персонализации на основе субъекта. ![Предпросмотр рабочего процесса HiDream O1 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_hidream_o1_dev-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «HiDream O1 Dev» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## noir_portrait.png

Узел `LoadImage` 213 · `noir_portrait.png`

![noir_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/noir_portrait.png)

**Пример результата**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/noir_portrait.png)![Пример результата HiDream O1 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_hidream_o1_dev.png)

### 1\. Скачать рабочий процесс

### 2\. Скачать модели

**Чекпойнт (Dev)** : переупакован и квантован. Во всех вариантах используется bf16 для наихудших выбросов, неиспользуемые слои deepstack удалены:

  * [hidream_o1_image_dev_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_dev_fp8_scaled.safetensors): FP8, использует матричные умножения fp8/mxfp8 на безопасных слоях MLP для ускорения на поддерживаемом оборудовании
  * [hidream_o1_image_dev_mxfp8.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_dev_mxfp8.safetensors): квантованный вариант MXFP8
  * [hidream_o1_image_dev_bf16.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_dev_bf16.safetensors): полная точность bf16 (самый большой)

**Текстовый энкодер** (улучшение промпта): общий для всех версий:

  * [gemma4_e4b_it_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/gemma-4/blob/main/text_encoders/gemma4_e4b_it_fp8_scaled.safetensors)


    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   ├── hidream_o1_image_dev_fp8_scaled.safetensors
    │   │   ├── hidream_o1_image_dev_mxfp8.safetensors
    │   │   └── hidream_o1_image_dev_bf16.safetensors
    │   └── 📂 text_encoders/
    │       └── gemma4_e4b_it_fp8_scaled.safetensors
    

### 3\. Использовать рабочий процесс

  * Убедитесь, что `CheckpointLoaderSimple` загружает `hidream_o1_image_dev_fp8_scaled.safetensors`
  * Версия Dev использует 28 шагов при CFG=1.0, негативный промпт не требуется
  * **Режим текст в изображение:** установите переключатель **«Switch to Image Edit»** в положение **off** (по умолчанию)
  * **Режим редактирования изображения:** установите **«Switch to Image Edit»** в положение **on** , загрузите референсное изображение в `Load Image` и подключите его к `HiDreamO1ReferenceImages`



## Дополнительные примечания

  * **Рендеринг длинного текста:** HiDream-O1-Image отлично справляется с отрисовкой текста внутри изображений. Для лучшего результата укажите в промпте содержимое текста, стиль шрифта, цвет и расположение. ![Рендеринг длинного текста и управление компоновкой](https://raw.githubusercontent.com/HiDream-ai/HiDream-O1-Image/main/assets/text-layout.webp)
  * **Масштабирование изображения:** если входное референсное изображение слишком большое, включите узел `ImageScaleToTotalPixels` (Ctrl+B), чтобы масштабировать его до 4MP.
  * **Сглаживание швов патча (экспериментальное):** узел `HiDreamO1PatchSeamSmoothing` уменьшает заметные артефакты швов во время выборки. В рабочем процессе Full он включён по умолчанию.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/hidream/hidream-o1.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/hidream/hidream-o1)

[HiDream-e1](https://docs.comfy.org/ru/tutorials/image/hidream/hidream-e1)[Ovis-Image](https://docs.comfy.org/ru/tutorials/image/ovis/ovis-image)
