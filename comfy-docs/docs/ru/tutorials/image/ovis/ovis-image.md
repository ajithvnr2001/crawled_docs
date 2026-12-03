---
url: https://docs.comfy.org/ru/tutorials/image/ovis/ovis-image/
title: Ovis-Image \u0432 ComfyUI: \u043c\u043e\u0434\u0435\u043b\u044c 7B \u0434\u043b\u044f \u0440\u0435\u043d\u0434\u0435\u0440\u0438\u043d\u0433\u0430 \u0442\u0435\u043a\u0441\u0442\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:28.298295+00:00
---

# Ovis-Image в ComfyUI: модель 7B для рендеринга текста - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/ovis/ovis-image/

## На этой странице

Наверх

  * Рабочий процесс Ovis-Image: текст в изображение
    * Ovis-Image: текст в изображение
  * Ссылки на модели



Ovis

# Ovis-Image в ComfyUI: модель 7B для рендеринга текста

Копировать страницуКопировать страницу

Запустите Ovis-Image в ComfyUI, чтобы получать чёткий текст на китайском и английском на постерах, баннерах, логотипах и макетах интерфейса.

Копировать страницуКопировать страницу

**Ovis-Image** — это модель генерации изображений по тексту на 7B параметров, построенная на [Ovis-U1](https://github.com/AIDC-AI/Ovis-U1) и специально оптимизированная для качественного рендеринга текста. Она обеспечивает качество отрисовки текста, сравнимое с системами класса 20B, оставаясь достаточно компактной для работы на распространённом оборудовании. **Ключевые особенности модели** :

  * **Качественный рендеринг текста при 7B параметров** : качество отрисовки текста сопоставимо с системами класса 20B, такими как Qwen-Image, и конкурентоспособно с ведущими закрытыми моделями вроде GPT4o в сценариях с преобладанием текста
  * **Высокая точность на промптах с большим объёмом текста** : модель хорошо справляется с запросами, где требуется точное соответствие между смыслом и отрисованной типографикой (постеры, баннеры, логотипы, макеты интерфейса, инфографика)
  * **Точный двуязычный текст** : выдаёт читаемый, правильно написанный и семантически согласованный текст на китайском и английском в разных шрифтах, размерах и соотношениях сторон
  * **Эффективность и простота развёртывания** : помещается на одну высококлассную видеокарту с умеренным объёмом памяти и поддерживает интерактивную работу с низкой задержкой

**Полезные ссылки** :

  * [GitHub](https://github.com/AIDC-AI/Ovis-Image)
  * [Hugging Face](https://huggingface.co/AIDC-AI/Ovis-Image-7B)



## Рабочий процесс Ovis-Image: текст в изображение

### Ovis-Image: текст в изображение

Ovis-Image — это модель генерации изображений по тексту на 7B параметров, специально оптимизированная для качественного рендеринга текста в готовых изображениях. Она рассчитана на эффективную работу в жёстких вычислительных ограничениях. ![Превью рабочего процесса Ovis-Image: текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ovis_text_to_image-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Ovis image” в Библиотеке шаблонов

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

## Ссылки на модели

**text_encoders**

  * [ovis_2.5.safetensors](https://huggingface.co/Comfy-Org/Ovis-Image/blob/main/split_files/text_encoders/ovis_2.5.safetensors)

**diffusion_models**

  * [ovis_image_bf16.safetensors](https://huggingface.co/Comfy-Org/Ovis-Image/blob/main/split_files/diffusion_models/ovis_image_bf16.safetensors)

**vae**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/vae/ae.safetensors)

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── ovis_2.5.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── ovis_image_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/ovis/ovis-image.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/ovis/ovis-image)

[HiDream-O1-Image](https://docs.comfy.org/ru/tutorials/image/hidream/hidream-o1)[NewBie-image-Exp0.1](https://docs.comfy.org/ru/tutorials/image/newbie-image/newbie-image-exp-0-1)
