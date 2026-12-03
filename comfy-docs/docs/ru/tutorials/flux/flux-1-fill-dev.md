---
url: https://docs.comfy.org/ru/tutorials/flux/flux-1-fill-dev/
title: \u041f\u0440\u0438\u043c\u0435\u0440 ComfyUI Flux.1 fill dev - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:26.476416+00:00
---

# Пример ComfyUI Flux.1 fill dev - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux-1-fill-dev/

## На этой странице

Наверх

  * Введение в модель Flux.1 fill dev
  * Установка моделей Flux.1 Fill dev
  * Рабочий процесс инпейтинга Flux.1 Fill dev
    * Инпейтинг Flux.1
    * 1\. Рабочий процесс инпейтинга и ресурсы
    * 2\. Шаги запуска рабочего процесса
  * Рабочий процесс outpainting с Flux.1 Fill dev
    * Аутпейнтинг Flux.1
    * 1\. Рабочий процесс outpainting и ресурсы
    * 2\. Шаги запуска рабочего процесса



FLUX

# Пример ComfyUI Flux.1 fill dev

Копировать страницуКопировать страницу

В этом руководстве показано, как использовать Flux.1 fill dev для создания рабочих процессов инпейтинга и аутпейтинга.

Копировать страницуКопировать страницу

![Flux.1 fill dev](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux-fill-dev-demo.jpeg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=e9b567aff5fbd43dce197d819f5f028e)

## Введение в модель Flux.1 fill dev

Flux.1 fill dev — один из ключевых инструментов [набора FLUX.1 Tools](https://blackforestlabs.ai/flux-1-tools/), выпущенного [Black Forest Labs](https://blackforestlabs.ai/). Он специально предназначен для инпейтинга и аутпейнтинга изображений. Ключевые возможности Flux.1 fill dev:

  * Мощные возможности инпейтинга и аутпейнтинга изображений: результаты уступают только коммерческой версии FLUX.1 Fill [pro].
  * Отличное понимание и соблюдение промпта: модель точно улавливает замысел пользователя и при этом сохраняет высокую согласованность с оригинальным изображением.
  * Продвинутая технология обучения с управляемой дистилляцией, которая делает модель эффективнее при сохранении высокого качества результатов.
  * Дружественные условия лицензирования: сгенерированные результаты можно использовать в личных, научных и коммерческих целях. Подробности см. в [некоммерческой лицензии FLUX.1 [dev]](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md).

Репозиторий с открытым исходным кодом: [FLUX.1 [dev]](https://huggingface.co/black-forest-labs/FLUX.1-dev) В этом руководстве показаны рабочие процессы инпейтинга и аутпейнтинга на основе модели Flux.1 fill dev. Если вы ещё не знакомы с рабочими процессами инпейтинга и аутпейнтинга, обратитесь к разделам [ComfyUI Layout Inpainting Example](https://docs.comfy.org/ru/tutorials/basic/inpaint) и [ComfyUI Image Extension Example](https://docs.comfy.org/ru/tutorials/basic/outpaint), где приведены соответствующие пояснения.

## Установка моделей Flux.1 Fill dev

Сначала установим файлы модели Flux.1 Fill dev. Рабочие процессы дорисовки (inpainting) и расширения (outpainting) используют ровно те же файлы моделей. Если вы уже пользовались полной версией [рабочего процесса Flux.1 «Текст в изображение»](https://docs.comfy.org/ru/tutorials/flux/flux-1-text-to-image), то из этого раздела достаточно скачать только файл **flux1-fill-dev.safetensors**. Скачивание этой модели требует принятия пользовательского соглашения, поэтому откройте страницу [black-forest-labs/FLUX.1-Fill-dev](https://huggingface.co/black-forest-labs/FLUX.1-Fill-dev) и убедитесь, что соглашение принято, как на рисунке ниже. ![Соглашение Flux](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux1_fill_dev_agreement.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=388a26b32b5841dbf6ef32f31537e43d) Полный список моделей: |- [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors) |- [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors) |- [ae.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors) |- [flux1-fill-dev.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-Fill-dev/blob/main/flux1-fill-dev.safetensors) Куда сохранить файлы:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │    ├── clip_l.safetensors
    │   │    └── t5xxl_fp16.safetensors
    │   ├── vae/
    │   │    └── ae.safetensors
    │   └── diffusion_models/
    │        └── flux1-fill-dev.safetensors
    

## Рабочий процесс инпейтинга Flux.1 Fill dev

### Инпейтинг Flux.1

Заполняйте отсутствующие части изображений с помощью инпейтинга Flux.1 Fill. ![Предпросмотр рабочего процесса инпейтинга Flux.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux_fill_inpaint_example-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Flux.1 Inpaint» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flux_fill_inpaint_example_input_image.png

узел `LoadImage` 17 · `flux_fill_inpaint_example_input_image.png`

![flux_fill_inpaint_example_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_fill_inpaint_example_input_image.png)

**Пример вывода**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_fill_inpaint_example_input_image.png)![Пример вывода инпейтинга Flux.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux_fill_inpaint_example.png)

### 1\. Рабочий процесс инпейтинга и ресурсы

Соответствующее изображение уже содержит альфа-канал, поэтому маску не нужно рисовать отдельно. Если вы хотите нарисовать собственную маску, [нажмите здесь](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/flux/inpaint/flux_fill_inpaint_input_original.png), чтобы получить изображение без маски, и обратитесь к разделу об использовании редактора масок в [примере инпейтинга компоновки ComfyUI](https://docs.comfy.org/ru/tutorials/basic/inpaint#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%BE%D1%80%D0%B0-%D0%BC%D0%B0%D1%81%D0%BE%D0%BA), чтобы узнать, как нарисовать маску в узле `Load Image`.

### 2\. Шаги запуска рабочего процесса

![Рабочий процесс инпейтинга ComfyUI Flux.1 Fill dev](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flow_diagram_inpaint.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=8d4238c0487b7ddf527ec044aa02d578)

  1. Убедитесь, что в узле `Load Diffusion Model` загружен `flux1-fill-dev.safetensors`.
  2. Убедитесь, что в узле `DualCLIPLoader` загружены следующие модели: 
     * clip_name1: `t5xxl_fp16.safetensors`
     * clip_name2: `clip_l.safetensors`
  3. Убедитесь, что в узле `Load VAE` загружен `ae.safetensors`.
  4. Загрузите входное изображение, приведённое в документе, в узел `Load Image`; если вы используете версию без маски, не забудьте дорисовать маску с помощью редактора масок.
  5. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс.



## Рабочий процесс outpainting с Flux.1 Fill dev

### Аутпейнтинг Flux.1

Расширяйте изображения за пределы границ с помощью outpainting в Flux.1. ![Предпросмотр рабочего процесса outpainting Flux.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux_fill_outpaint_example-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите “Flux.1 Outpaint” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flux_fill_outpaint_example_input_image.png

узел `LoadImage` 17 · `flux_fill_outpaint_example_input_image.png`

![flux_fill_outpaint_example_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_fill_outpaint_example_input_image.png)

### 1\. Рабочий процесс outpainting и ресурсы

### 2\. Шаги запуска рабочего процесса

![Рабочий процесс outpainting с ComfyUI Flux.1 Fill dev](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flow_diagram_outpaint.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=5f152f459be5f120b3895636685cb3d3)

  1. Убедитесь, что в узле `Load Diffusion Model` загружен `flux1-fill-dev.safetensors`.
  2. Убедитесь, что в узле `DualCLIPLoader` загружены следующие модели: 
     * clip_name1: `t5xxl_fp16.safetensors`
     * clip_name2: `clip_l.safetensors`
  3. Убедитесь, что в узле `Load VAE` загружен `ae.safetensors`.
  4. Загрузите входное изображение, приведённое в документе, в узел `Load Image`.
  5. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux-1-fill-dev.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux-1-fill-dev)

[ByteDance USO](https://docs.comfy.org/ru/tutorials/flux/flux-1-uso)[Flux.1 ControlNet](https://docs.comfy.org/ru/tutorials/flux/flux-1-controlnet)
