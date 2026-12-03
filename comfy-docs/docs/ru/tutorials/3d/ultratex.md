---
url: https://docs.comfy.org/ru/tutorials/3d/ultratex/
title: UltraTex \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442\u0443\u0440\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 3D-\u043c\u043e\u0434\u0435\u043b\u0438 \u043f\u043e \u043e\u0434\u043d\u043e\u043c\u0443 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.129788+00:00
---

# UltraTex в ComfyUI: текстурирование 3D-модели по одному изображению - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/3d/ultratex/

## На этой странице

Наверх

  * Текстурировать 3D-модель
  * Что изменить
  * Перед запуском
  * Загрузки моделей



3D

# UltraTex в ComfyUI: текстурирование 3D-модели по одному изображению

Копировать страницуКопировать страницу

Нанесение текстур на 3D-сетку в ComfyUI с UltraTex на FLUX.2 Klein 9B: шесть видов нормалей, albedo и metallic/roughness, запекание PBR GLB.

Копировать страницуКопировать страницу

**UltraTex** текстурирует 3D-сетку по одному референсному изображению. Это фреймворк текстурирования в разрешении 2K с нескольких ракурсов, представленный на SIGGRAPH Asia 2026, а в ComfyUI он работает на базовой модели FLUX.2 Klein 9B: LoRA UltraTex превращают эту модель в генератор текстур, а VAE UltraTex сохраняет чистоту отрендеренных видов. На вход подаётся сетка без текстур и одно изображение того, как должен выглядеть объект. Рабочий процесс рендерит сетку с шести видов в мировых нормалях, закрашивает albedo за один проход, а metallic/roughness за другой, запекает обе карты в UV-развёртку сетки и сохраняет PBR GLB вместе с PNG-картами. Требуются ComfyUI **0.46.0+** и набор шаблонов **0.11.115+**.

## Текстурировать 3D-модель

Загрузите сетку в **Load 3D (Advanced)** , а референсное изображение в **Load Image** , затем запустите рабочий процесс. Шаблон поставляется с сеткой статуэтки лягушки и её раскрашенной версией, поэтому работает сразу после скачивания. ![UltraTex текстурирует сетку статуэтки лягушки по одному референсному изображению](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_ultratex_texture_3d_model-1.webp)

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

## Скачать рабочий процесс

Скачайте JSON или найдите «UltraTex: Texture a 3D Model» в библиотеке шаблонов

**Входные материалы**

## sir_frog.obj

Сетка для текстурирования, открываемая в Load 3D (Advanced)

## sir_frog.png

Референс: как должен выглядеть объект

## Что изменить

  * **Load 3D (Advanced)** : ваша сетка и камера, с которой снимается вид спереди. Запекание использует ту же камеру.
  * **Load Image** : референс, видимый со стороны передней камеры, поскольку он попадает на вид спереди. Оставьте один объект в одной ориентации.
  * **Rendered Mesh Resolution** (1024) задаёт размер рендеров и латента. **Texture Resolution** (4096) задаёт размер запечённых карт.
  * **Albedo pass** выполняет 4 шага при seed 1. **Metallic/roughness pass** выполняет 8 шагов при seed 4.
  * **Camera orbit** закреплена на четырёх боковых видах, а также верхнем и нижнем, всего шесть видов. UltraTex Conditioning принимает только этот набор из шести видов или только четыре боковых вида, поэтому для уменьшенной орбиты требуется соответствующий размер пакета латента, равный 4.



## Перед запуском

  * У сетки уже должны быть UV-координаты. Запекание и этап применения повторно используют их, а этапа развёртки нет.
  * Сид меняет только детали поверхности. Силуэт всегда определяется сеткой.
  * `fill_unseen` распространяет цвет на тексели, которые не видела ни одна проекция. Отключите его, чтобы оставить собственную текстуру сетки в этих областях.



## Загрузки моделей

Семь файлов размещаются в `ComfyUI/models`. Поставляемый граф требует 13.16 GB; замена чекпойнта на полноточную сборку увеличивает требуемый объём до 21.87 GB.

## Модель: flux-2-klein-base-9b_int8_convrot.safetensors

FLUX.2 Klein base 9B, INT8, 9.44 GB. Поместите в `ComfyUI/models/diffusion_models/`

## Дистилляционная LoRA: flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors

Загружается с силой 0.5, 1.96 GB. Поместите в `ComfyUI/models/loras/`

## LoRA альбедо: ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors

Проход по альбедо, 478 MB. Поместите в `ComfyUI/models/loras/`

## LoRA металличности/шероховатости: ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors

Проход по металличности/шероховатости, 478 MB. Поместите в `ComfyUI/models/loras/`

## Embedding: flux-2-klein-9b_empty_prompt.safetensors

Предварительно закодированный пустой промпт, 25 MB. Поместите в `ComfyUI/models/embeddings/`

## VAE: ultratex_flux2_vae_fp32.safetensors

UltraTex VAE, FP32, 336 MB. Поместите в `ComfyUI/models/vae/`

## Удаление фона: birefnet.safetensors

Маскирует референсное изображение, 444 MB. Поместите в `ComfyUI/models/background_removal/`

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── flux-2-klein-base-9b_int8_convrot.safetensors
    │   ├── 📂 loras/
    │   │   ├── flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors
    │   │   ├── ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors
    │   │   └── ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors
    │   ├── 📂 embeddings/
    │   │   └── flux-2-klein-9b_empty_prompt.safetensors
    │   ├── 📂 vae/
    │   │   └── ultratex_flux2_vae_fp32.safetensors
    │   └── 📂 background_removal/
    │       └── birefnet.safetensors
    

Граф не загружает текстовый энкодер: вместо этого `Load Conditioning` читает предварительно закодированный пустой промпт. Веса моделей распространяются по [лицензии FLUX Non-Commercial](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B/blob/main/LICENSE.md). Статья и код: [UltraTex на arXiv](https://arxiv.org/abs/2609.23169), [yiboz2001/UltraTex](https://github.com/yiboz2001/UltraTex).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/3d/ultratex.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/3d/ultratex)

[Idol](https://docs.comfy.org/ru/tutorials/3d/idol)[Pixal3D](https://docs.comfy.org/ru/tutorials/3d/pixal3d)
