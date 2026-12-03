---
url: https://docs.comfy.org/ru/tutorials/flux/flux1-krea-dev/
title: FLUX.1 Krea Dev \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043f\u043e \u0442\u0435\u043a\u0441\u0442\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.041594+00:00
---

# FLUX.1 Krea Dev в ComfyUI: генерация изображений по тексту - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux1-krea-dev/

## На этой странице

Наверх

  * Рабочий процесс FLUX.1 Krea Dev в ComfyUI
    * FLUX.1 Krea Dev
    * 1\. Файлы рабочего процесса
    * 2\. Ручная установка моделей
    * 3\. Пошаговая проверка правильной работы рабочего процесса



FLUX

# FLUX.1 Krea Dev в ComfyUI: генерация изображений по тексту

Копировать страницуКопировать страницу

Генерируйте изображения открытой моделью FLUX.1 Krea Dev в ComfyUI от Black Forest Labs и Krea: естественные детали и особый стиль.

Копировать страницуКопировать страницу

![FLUX.1 Krea Dev Poster](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux_1_krea_dev_poster.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=79640b1911971da78cf2bedb7b3b75ca) [FLUX.1 Krea Dev](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev) это продвинутая модель генерации изображений по тексту, созданная в сотрудничестве Black Forest Labs (BFL) и Krea. На данный момент это лучшая открытая модель FLUX, специально предназначенная для генерации изображений по тексту. **Особенности модели**

  * **Уникальный эстетический стиль** : ориентирована на создание изображений с уникальной эстетикой, избегая типичного «вида ИИ»
  * **Естественные детали** : не создаёт пересвеченных участков и сохраняет естественную передачу деталей
  * **Исключительный реализм** : обеспечивает выдающийся реализм и качество изображения
  * **Полностью совместимая архитектура** : архитектура полностью совместима с FLUX.1 [dev]

**Лицензия модели** Эта модель выпущена под лицензией [flux-1-dev-non-commercial-license](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/blob/main/LICENSE.md)

## Рабочий процесс FLUX.1 Krea Dev в ComfyUI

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

### FLUX.1 Krea Dev

Дообученная модель FLUX, доводящая фотореализм до максимума. ![Предпросмотр рабочего процесса FLUX.1 Krea Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux1_krea_dev-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «FLUX.1 Krea Dev» в библиотеке шаблонов

**Пример результата** ![Пример результата FLUX.1 Krea Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux1_krea_dev.png)

#### 1\. Файлы рабочего процесса

#### 2\. Ручная установка моделей

Скачайте следующие файлы моделей: **Модель диффузии**

  * [flux1-krea-dev_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/FLUX.1-Krea-dev_ComfyUI/blob/main/split_files/diffusion_models/flux1-krea-dev_fp8_scaled.safetensors)

Если вы хотите получить более высокое качество и у вас достаточно VRAM, можно попробовать оригинальные веса модели

  * [flux1-krea-dev.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/blob/main/flux1-krea-dev.safetensors)



Для загрузки файла `flux1-dev.safetensors` через браузер необходимо сначала принять соглашение [black-forest-labs/FLUX.1-Krea-dev](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/).

Если вы уже работали с рабочими процессами FLUX, следующие модели те же самые и их не нужно скачивать повторно **Текстовые энкодеры**

  * [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors?download=true)
  * [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors?download=true) Рекомендуется, если объём вашей VRAM больше 32 ГБ.
  * [t5xxl_fp8_e4m3fn.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn.safetensors) Для малого объёма VRAM

**VAE**

  * [ae.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors?download=true)

Куда сохранять файлы:
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └── flux1-krea-dev_fp8_scaled.safetensors or flux1-krea-dev.safetensors
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors
    │   │   └── t5xxl_fp16.safetensors or t5xxl_fp8_e4m3fn.safetensors
    │   ├── vae/
    │   │   └── ae.safetensors
    
    

#### 3\. Пошаговая проверка правильной работы рабочего процесса

Если у вас мало VRAM, эта модель может работать на вашем устройстве нестабильно. Можно дождаться, пока сообщество выпустит версию FP8 или GGUF.

Сверьтесь с изображением ниже, чтобы убедиться, что все файлы моделей загружены правильно ![Рабочий процесс ComfyUI FLUX Krea Dev](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux_1_krea_dev_guide.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=8475817d518de939bb6c5aabf8c1770e)

  1. Убедитесь, что в узле `Load Diffusion Model` загружен `flux1-krea-dev_fp8_scaled.safetensors` или `flux1-krea-dev.safetensors`
     * `flux1-krea-dev_fp8_scaled.safetensors` рекомендуется пользователям с небольшим объёмом VRAM
     * `flux1-krea-dev.safetensors` это оригинальные веса. Если у вас достаточно VRAM, например 24 ГБ, их можно использовать для лучшего качества
  2. Убедитесь, что в узле `DualCLIPLoader` загружены следующие модели: 
     * clip_name1: t5xxl_fp16.safetensors или t5xxl_fp8_e4m3fn.safetensors
     * clip_name2: clip_l.safetensors
  3. Убедитесь, что в узле `Load VAE` загружен `ae.safetensors`
  4. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux1-krea-dev.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux1-krea-dev)

[FLUX.2 Klein](https://docs.comfy.org/ru/tutorials/flux/flux-2-klein)[FLUX.1 Kontext Dev](https://docs.comfy.org/ru/tutorials/flux/flux-1-kontext-dev)
