---
url: https://docs.comfy.org/ru/tutorials/image/lens/lens/
title: Lens \u0432 ComfyUI: \u043e\u0442\u043a\u0440\u044b\u0442\u0430\u044f \u043c\u043e\u0434\u0435\u043b\u044c \u0442\u0435\u043a\u0441\u0442-\u0432-\u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u043d\u0430 3.8 \u043c\u043b\u0440\u0434 \u043f\u0430\u0440\u0430\u043c\u0435\u0442\u0440\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.461397+00:00
---

# Lens в ComfyUI: открытая модель текст-в-изображение на 3.8 млрд параметров - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/lens/lens/

## На этой странице

Наверх

  * Рабочий процесс текст в изображение Lens
    * Lens: текст в изображение
    * Начать
    * Lens Turbo: текст в изображение
    * Начать
  * Загрузка моделей Lens
  * Доступные модели



Lens

# Lens в ComfyUI: открытая модель текст-в-изображение на 3.8 млрд параметров

Копировать страницуКопировать страницу

Запустите открытую модель Lens от Microsoft (3.8 млрд параметров) в ComfyUI: стандартный и Turbo рабочие процессы на MMDiT и семантическом VAE FLUX.2.

Копировать страницуКопировать страницу

**Lens** представляет собой открытую модель текст в изображение от **Microsoft** с лицензией MIT. При **3.8 млрд** параметров она использует **двухпоточную архитектуру MMDiT** с текстовыми признаками энкодера **GPT-OSS-20B** и **семантическим VAE FLUX.2** , что обеспечивает конкурентоспособное качество изображений при существенно меньших затратах на обучение, чем у более крупных T2I-моделей. **Ключевые особенности модели** :

  * **Двухпоточная архитектура MMDiT** : совместная обработка изображения и текста для согласованной генерации
  * **Многослойные текстовые признаки GPT-OSS-20B** : глубокое понимание текста для точного следования промпту
  * **Семантический VAE FLUX.2** : латентное представление высокой точности
  * **Обучение со смешанным разрешением** : поддерживает различные соотношения сторон без кадрирования
  * **Компактный размер 3.8B** : работает на потребительских GPU с 24 GB видеопамяти

**Связанные ссылки** :

  * [Статья (arXiv)](https://arxiv.org/abs/2605.21573)
  * [GitHub](https://github.com/microsoft/Lens)
  * [Hugging Face (Microsoft)](https://huggingface.co/microsoft/Lens)
  * [Hugging Face (Comfy-Org)](https://huggingface.co/Comfy-Org/Lens)



## Рабочий процесс текст в изображение Lens

Оба варианта, стандартный и Turbo, используют узел **Subgraph** для управления конвейером генерации по тексту. Вы можете открыть подграф, чтобы просмотреть или настроить внутренние узлы.

## Подробнее о Subgraph

В этом рабочем процессе узлы Subgraph используются для модульной обработки. Ознакомьтесь с документацией по Subgraph, чтобы узнать, как настроить и расширить рабочий процесс.

### Lens: текст в изображение

Введите текстовый промпт и выберите разрешение и соотношение сторон. Сгенерируйте изображение высокого качества с помощью эффективной модели Lens для преобразования текста в изображение. ![Предпросмотр рабочего процесса текст в изображение Lens](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_lens_t2i-1.webp)

## Скачать рабочий процесс

Скачайте JSON или найдите «Lens» в библиотеке шаблонов

**Пример вывода** ![Пример вывода Lens текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_lens_t2i.png)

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

#### Начать

  1. Обновите ComfyUI до последней версии
  2. Перейдите в **Template** и найдите **Lens**
  3. Выберите рабочий процесс **Lens**
  4. Скачайте отсутствующие модели (см. загрузки моделей), введите промпт и нажмите **Queue**



### Lens Turbo: текст в изображение

Введите текстовый промпт и выберите разрешение, соотношение сторон и шаги вывода. Сгенерируйте изображение высокого качества с помощью модели Lens для преобразования текста в изображение. ![Предпросмотр рабочего процесса текст в изображение Lens Turbo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_lens_turbo_t2i-1.webp)

## Скачать рабочий процесс

Скачайте JSON или найдите «Lens Turbo» в библиотеке шаблонов

**Пример вывода** ![Пример вывода Lens Turbo текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_lens_turbo_t2i.png)

#### Начать

  1. Обновите ComfyUI до последней версии
  2. Перейдите в **Template** и найдите **Lens Turbo**
  3. Выберите рабочий процесс **Lens Turbo**
  4. Скачайте отсутствующие модели (см. загрузки моделей), введите промпт и нажмите **Queue**



## Загрузка моделей Lens

Все файлы моделей лежат в репозитории [Comfy-Org/Lens](https://huggingface.co/Comfy-Org/Lens) на Hugging Face.

## lens_bf16.safetensors

Диффузионная модель для Lens (BF16).

## lens_turbo_bf16.safetensors

Диффузионная модель для Lens Turbo (BF16).

## gpt_oss_20b_nvfp4.safetensors

Текстовый энкодер (GPT-OSS-20B), общий для Lens и Lens Turbo.

## flux2-vae.safetensors

VAE (FLUX.2), общий для Lens и Lens Turbo.

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── lens_bf16.safetensors (or lens_mxfp8.safetensors)
    │   │   └── lens_turbo_bf16.safetensors (or lens_turbo_mxfp8.safetensors)
    │   ├── 📂 text_encoders/
    │   │   └── gpt_oss_20b_nvfp4.safetensors
    │   └── 📂 vae/
    │       └── flux2-vae.safetensors
    

## Доступные модели

Модель| Описание| Шаги вывода| Ссылка  
---|---|---|---  
Lens| Стандартная модель 3.8B: более высокое качество, больше шагов| ~50| [Hugging Face](https://huggingface.co/microsoft/Lens)  
Lens Turbo| Дистиллированный вариант: более быстрая генерация с меньшим числом шагов| ~8| [Hugging Face](https://huggingface.co/microsoft/Lens)  
  
Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/lens/lens.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/lens/lens)

[Anima Base v1](https://docs.comfy.org/ru/tutorials/image/anima/anima)[PixelDiT](https://docs.comfy.org/ru/tutorials/image/pixeldit/pixeldit)
