---
url: https://docs.comfy.org/ru/tutorials/video/wan/fun-camera/
title: \u041e\u0444\u0438\u0446\u0438\u0430\u043b\u044c\u043d\u044b\u0435 \u043f\u0440\u0438\u043c\u0435\u0440\u044b Wan2.1 Fun Camera \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.777248+00:00
---

# Официальные примеры Wan2.1 Fun Camera в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/fun-camera/

## На этой странице

Наверх

  * О Wan2.1 Fun Camera
  * Установка моделей
    * Диффузионные модели
    * Текстовые энкодеры
    * VAE
    * CLIP Vision
  * Рабочий процесс ComfyUI Wan2.1 Fun Camera 1.3B
    * Wan 2.1 Fun Camera 1.3B
    * 3\. Выполнить рабочий процесс шаг за шагом
  * Рабочий процесс ComfyUI Wan2.1 Fun Camera 14B
    * Wan 2.1 Fun Camera 14B
  * Справочник по производительности



Wan2.1

# Официальные примеры Wan2.1 Fun Camera в ComfyUI

Копировать страницуКопировать страницу

Генерация видео с управляемым движением камеры на Wan2.1 Fun Camera в ComfyUI: версии 1.3B и 14B, от 512 до 1024 px, до 81 кадра.

Копировать страницуКопировать страницу

Wan2.1 Fun Camera представляет собой модель генерации видео с движением камеры из проекта VideoX-Fun от Alibaba, нативно поддерживаемую в ComfyUI. Она создаёт видео, в которых движение камеры следует заданным вами условиям управления, поэтому вы можете управлять тем, как камера движется в результате, вместо того чтобы описывать каждый кадр в промпте. Модель входит в семейство Wan2.1-Fun и выпускается в двух размерах: версия 1.3B (около 19 ГБ) для лёгких локальных запусков и версия 14B (около 47 ГБ) для более качественного результата. Обе версии поддерживают предсказание видео в нескольких разрешениях (512, 768 и 1024 пикселя), обучены с частотой 16 кадров в секунду с длиной до 81 кадра (около 5 секунд) и принимают мультиязычные промпты. Веса опубликованы под лицензией Apache-2.0.

## О Wan2.1 Fun Camera

**Wan2.1 Fun Camera** представляет собой проект генерации видео, запущенный командой Alibaba и посвящённый управлению результатами генерации видео с помощью движения камеры. **Скачать веса модели** :

  * [Версия 14B](https://huggingface.co/alibaba-pai/Wan2.1-Fun-V1.1-14B-Control-Camera)
  * [Версия 1.3B](https://huggingface.co/alibaba-pai/Wan2.1-Fun-V1.1-1.3B-Control-Camera)

**Репозиторий кода** : [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun) **ComfyUI теперь нативно поддерживает модель Wan2.1 Fun Camera**.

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

## Установка моделей

Эти модели нужно установить только один раз. Кроме того, информация для скачивания моделей включена в соответствующие изображения рабочих процессов, поэтому вы можете выбрать удобный для вас способ скачивания моделей. Все перечисленные ниже модели можно найти в [Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged)

### Диффузионные модели

Выберите один из вариантов: 1.3B или 14B:

## wan2.1_fun_camera_v1.1_1.3B_bf16.safetensors

Диффузионная модель Wan2.1 Fun Camera 1.3B

## wan2.1_fun_camera_v1.1_14B_bf16.safetensors

Диффузионная модель Wan2.1 Fun Camera 14B

Если вы раньше использовали модели, связанные с Wan2.1, то следующие модели у вас уже должны быть. Если их нет, скачайте их:

### Текстовые энкодеры

Выберите один из следующих вариантов:

## umt5_xxl_fp16.safetensors

Текстовый энкодер полной точности

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

Текстовый энкодер с квантованием FP8 (рекомендуется при небольшом объёме видеопамяти)

### VAE

## wan_2.1_vae.safetensors

Модель VAE Wan2.1

### CLIP Vision

## clip_vision_h.safetensors

Энкодер CLIP vision

Расположение файлов:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │ ├── 📂 diffusion_models/
    │ │   ├── wan2.1_fun_camera_v1.1_1.3B_bf16.safetensors # Версия 1.3B
    │ │   └── wan2.1_fun_camera_v1.1_14B_bf16.safetensors # Версия 14B
    │ ├── 📂 text_encoders/
    │ │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │ ├── 📂 vae/
    │ │   └── wan_2.1_vae.safetensors
    │ └── 📂 clip_vision/
    │     └── clip_vision_h.safetensors
    

## Рабочий процесс ComfyUI Wan2.1 Fun Camera 1.3B

### Wan 2.1 Fun Camera 1.3B

Генерируйте динамичные видео с кинематографичными движениями камеры с помощью модели Wan 2.1 Fun Camera 1.3B. ![Предпросмотр рабочего процесса Wan 2.1 Fun Camera 1.3B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2.1_fun_camera_v1.1_1.3B-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan 2.1 Fun Camera 1.3B» в Библиотеке шаблонов

Скачайте видео ниже и перетащите его в ComfyUI, чтобы загрузить соответствующий рабочий процесс:

Если вы хотите использовать версию 14B, просто замените файл модели на версию 14B, но учтите требования к VRAM.

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg

Узел `LoadImage` 52 · `video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg`

![video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg)

### 3\. Выполнить рабочий процесс шаг за шагом

![Шаги рабочего процесса Wan2.1 Fun Camera](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2-1-fun-camera-1-3b-step-guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=f6fb10f8a36cb9036a66e1e99986c641)

  1. Убедитесь, что загружена правильная версия файла модели: 
     * Версия 1.3B: `wan2.1_fun_camera_v1.1_1.3B_bf16.safetensors`
     * Версия 14B: `wan2.1_fun_camera_v1.1_14B_bf16.safetensors`
  2. Убедитесь, что узел `Load CLIP` загрузил `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что узел `Load VAE` загрузил `wan_2.1_vae.safetensors`
  4. Убедитесь, что узел `Load CLIP Vision` загрузил `clip_vision_h.safetensors`
  5. Загрузите начальный кадр в узел `Load Image`
  6. Измените промпт, если вы используете собственное входное изображение
  7. Задайте движение камеры в узле `WanCameraEmbedding`
  8. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию



## Рабочий процесс ComfyUI Wan2.1 Fun Camera 14B

### Wan 2.1 Fun Camera 14B

Генерируйте видео высокого качества с расширенным управлением камерой с помощью полной модели 14B. ![Предпросмотр рабочего процесса Wan 2.1 Fun Camera 14B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2.1_fun_camera_v1.1_14B-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan 2.1 Fun Camera 14B» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## video_wan2.1_fun_camera_v1.1_14B_start_image.jpg

Узел `LoadImage` 52 · `video_wan2.1_fun_camera_v1.1_14B_start_image.jpg`

![video_wan2.1_fun_camera_v1.1_14B_start_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2.1_fun_camera_v1.1_14B_start_image.jpg)

## Справочник по производительности

**Версия 1.3B** :

  * Генерация 81 кадра в разрешении 512x512 на RTX 4090 занимает около 72 секунд

**Версия 14B** :

  * На RTX4090 с 24 ГБ видеопамяти может возникнуть нехватка памяти при генерации в разрешении 512x512, а проблемы с памятью также наблюдались на A100 при использовании более крупных размеров



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/fun-camera.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/fun-camera)

[Wan2.1 Fun Control](https://docs.comfy.org/ru/tutorials/video/wan/fun-control)[Wan2.1 Fun InP](https://docs.comfy.org/ru/tutorials/video/wan/fun-inp)
