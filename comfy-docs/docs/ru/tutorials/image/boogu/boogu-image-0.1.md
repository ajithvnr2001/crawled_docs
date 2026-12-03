---
url: https://docs.comfy.org/ru/tutorials/image/boogu/boogu-image-0.1
title: Boogu-Image-0.1 \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0438 \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 10B - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.283136+00:00
---

# Boogu-Image-0.1 в ComfyUI: генерация и редактирование изображений 10B - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/boogu/boogu-image-0.1

## На этой странице

Наверх

  * Boogu-Image-0.1-Turbo: рабочий процесс «текст в изображение»
    * Boogu Turbo: текст в изображение
    * Загрузка моделей Boogu-Image-0.1-Turbo
  * Boogu-Image-0.1-Edit: рабочий процесс редактирования изображений
    * Boogu image 0.1 Edit
    * Загрузка моделей Boogu-Image-0.1-Edit



Boogu

# Boogu-Image-0.1 в ComfyUI: генерация и редактирование изображений 10B

Копировать страницуКопировать страницу

Семейство Apache-2.0 Boogu-Image-0.1 в ComfyUI: четырёхшаговая Turbo-модель текст в изображение, Base для дообучения и Edit.

Копировать страницуКопировать страницу

**Boogu-Image-0.1** представляет собой семейство унифицированных моделей генерации и редактирования изображений с открытым исходным кодом под лицензией Apache-2.0. В его основе лежит система, объединяющая понимание и генерацию, что обеспечивает конкурентоспособные результаты в фотографии, рендеринге текста, стилизации и задачах редактирования изображений. **Варианты модели** :

  * **Boogu-Image-0.1-Turbo** : дистиллированный четырёхшаговый вариант «текст в изображение», ориентированный на высокое качество генерации и фотореализм, оснащённый модулем LoRA ранга 128. Требует всего 3-4 шагов выборки. РЕКОМЕНДУЕТСЯ как вариант по умолчанию для большинства случаев генерации по тексту.
  * **Boogu-Image-0.1-Base** : базовая модель с высокой вариативностью и управляемостью, идеально подходит для дообучения и сверхплотного рендеринга текста в разрешении 2K.
  * **Boogu-Image-0.1-Edit** : вариант, дообученный для задач редактирования и преобразования изображений с управлением через инструкции.

**Ключевые особенности модели** :

  * **10 млрд параметров** и эффективный вывод на потребительских GPU
  * **Лицензия Apache-2.0** для открытого использования и дальнейшей разработки
  * **Двуязычный рендеринг текста** (китайский и английский) с надёжной типографикой
  * **Универсальные возможности** : реалистичная фотография, стилизация, дизайн постеров и точный рендеринг текста

**Полезные ссылки** :

  * [Страница проекта](https://boogu.org/)
  * [GitHub](https://github.com/boogu-project/Boogu-Image)
  * [Hugging Face (ComfyUI)](https://huggingface.co/Comfy-Org/Boogu-Image)
  * [Hugging Face (Turbo)](https://huggingface.co/Boogu/Boogu-Image-0.1-Turbo-fp8)
  * [Hugging Face (Edit)](https://huggingface.co/Boogu/Boogu-Image-0.1-Edit-fp8)



## Boogu-Image-0.1-Turbo: рабочий процесс «текст в изображение»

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

### Boogu Turbo: текст в изображение

Генерируйте качественные изображения по текстовым промптам с моделью Boogu Turbo: это дистиллированный конвейер «текст в изображение» на 10 млрд параметров, который выдаёт фотореалистичный результат всего за 4 шага. ![Превью рабочего процесса Boogu Turbo «текст в изображение»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_boogu_image_0_1_turbo_t2i-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Boogu Turbo» в библиотеке шаблонов

Рабочий процесс Boogu-Image-0.1-Turbo использует подграф, который объединяет диффузию, кодирование текста и декодирование VAE. Вы задаёте текстовый промпт и разрешение, остальное делает подграф.

### Загрузка моделей Boogu-Image-0.1-Turbo

## boogu_image_turbo_fp8_scaled.safetensors

Модель диффузии для Boogu-Image-0.1-Turbo.

## qwen3vl_8b_fp8_scaled.safetensors

Текстовый энкодер для Boogu-Image-0.1-Turbo.

## ae.safetensors

VAE для Boogu-Image-0.1-Turbo.

## boogu_image_turbo_lora_rank_128_bf16.safetensors

Модуль LoRA (ранг 128) для Boogu-Image-0.1-Turbo.

**Куда сохранить модели**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── boogu_image_turbo_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_8b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── ae.safetensors
    │   └── 📂 loras/
    │       └── boogu_image_turbo_lora_rank_128_bf16.safetensors
    

## Boogu-Image-0.1-Edit: рабочий процесс редактирования изображений

### Boogu image 0.1 Edit

Редактируйте изображения с моделью Boogu, управляемой инструкциями: на входе одно изображение, на выходе отредактированный результат вместе с видом «до и после» рядом. ![Превью рабочего процесса Boogu image 0.1 Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_boogu_image_0_1_edit-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Boogu image 0.1 Edit» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## tech_cowboy.png

Узел `LoadImage` 32 · `tech_cowboy.png`

![tech_cowboy.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/tech_cowboy.png)

### Загрузка моделей Boogu-Image-0.1-Edit

## boogu_image_edit_fp8_scaled.safetensors

Модель диффузии для Boogu-Image-0.1-Edit.

## qwen3vl_8b_fp8_scaled.safetensors

Текстовый энкодер для Boogu-Image-0.1-Edit.

## ae.safetensors

VAE для Boogu-Image-0.1-Edit.

**Куда сохранить модели**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── boogu_image_edit_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_8b_fp8_scaled.safetensors
    │   └── 📂 vae/
    │       └── ae.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/boogu/boogu-image-0.1.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/boogu/boogu-image-0.1)

[Z-Image-Turbo](https://docs.comfy.org/ru/tutorials/image/z-image/z-image-turbo)[HiDream-I1](https://docs.comfy.org/ru/tutorials/image/hidream/hidream-i1)
