---
url: https://docs.comfy.org/ru/tutorials/video/ltxv/
title: LTX-Video 0.9.5 \u0432 ComfyUI: T2V, I2V \u0438 \u0443\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u043a\u0430\u0434\u0440\u0430\u043c\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.574861+00:00
---

# LTX-Video 0.9.5 в ComfyUI: T2V, I2V и управление кадрами - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/ltxv/

## На этой странице

Наверх

  * Многокадровое управление
  * Видео из изображения
    * LTXV Image to Video
  * Текст в видео
    * LTXV Text to Video
  * Требования



LTX

# LTX-Video 0.9.5 в ComfyUI: T2V, I2V и управление кадрами

Копировать страницуКопировать страницу

Запустите LTX-Video 0.9.5 в ComfyUI: видео из текста и изображения, управление кадрами по начальному и конечному изображениям, скачивание модели и настройка.

Копировать страницуКопировать страницу

[LTX-Video](https://huggingface.co/Lightricks/LTX-Video) представляет собой очень эффективную видеомодель от Lightricks. Главное при работе с ней: давать модели длинные подробные промпты.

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

## Многокадровое управление

Позволяет управлять видео с помощью серии изображений. Вы можете скачать входные изображения: [начальный кадр](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/ltxv/multi-frame/house1.png) и [конечный кадр](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/ltxv/multi-frame/house2.png). ![Многокадровое управление LTX-Video](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/ltxv/multi-frame/workflow.webp)

Перетащите видео прямо в ComfyUI, чтобы запустить рабочий процесс.

## Видео из изображения

### LTXV Image to Video

Генерируйте видео из статичных изображений. ![Предпросмотр рабочего процесса LTXV Image to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/ltxv_image_to_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «LTXV Image to Video» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## ltxv_image_to_video_input_image.jpg

Узел `LoadImage` 78 · `ltxv_image_to_video_input_image.jpg`

![ltxv_image_to_video_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/ltxv_image_to_video_input_image.jpg)

Перетащите видео прямо в ComfyUI, чтобы запустить рабочий процесс.

## Текст в видео

### LTXV Text to Video

Генерируйте видео по текстовым промптам. ![Предпросмотр рабочего процесса LTXV Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/ltxv_text_to_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «LTXV Text to Video» в Библиотеке шаблонов

Перетащите видео прямо в ComfyUI, чтобы запустить рабочий процесс.

## Требования

Скачайте следующие модели и поместите их в указанные ниже папки:

## ltx-video-2b-v0.9.5.safetensors

Скачайте и поместите в ComfyUI/models/checkpoints/

## t5xxl_fp16.safetensors

Скачайте и поместите в ComfyUI/models/text_encoders/
    
    
    ├── checkpoints/
    │   └── ltx-video-2b-v0.9.5.safetensors
    └── text_encoders/
        └── t5xxl_fp16.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/ltxv.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/ltxv)

[LTX-2.0](https://docs.comfy.org/ru/tutorials/video/ltx/ltx-2)[Wan Animate 2](https://docs.comfy.org/ru/tutorials/video/wan/wan-animate-2)
