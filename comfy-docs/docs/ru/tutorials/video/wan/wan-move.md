---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan-move/
title: \u041f\u0440\u0438\u043c\u0435\u0440 \u0440\u0430\u0431\u043e\u0447\u0435\u0433\u043e \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u0430 Wan-Move \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.467877+00:00
---

# Пример рабочего процесса Wan-Move в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan-move/

## На этой странице

Наверх

  * Рабочий процесс Wan-Move: изображение в видео
  * Ссылки на модели



Wan2.1

# Пример рабочего процесса Wan-Move в ComfyUI

Копировать страницуКопировать страницу

Создавайте видео с управляемым движением в ComfyUI с Wan-Move: задавайте траектории точек для точной генерации из изображения в видео.

Копировать страницуКопировать страницу

**Wan-Move** представляет собой фреймворк генерации видео с управлением движением, разработанный Tongyi Lab (Alibaba). Он позволяет пользователям управлять движением объектов в сгенерированных видео, задавая точечные траектории на входном изображении, что делает генерацию «изображение в видео» более точной и управляемой. **Ключевые особенности** :

  * **Высококачественное управление движением в видео 480p длительностью 5 с** : генерирует 5-секундные видео 480p с детальным управлением движением
  * **Латентное направление по траекториям** : представляет условия движения путём распространения признаков первого кадра вдоль траекторий
  * **Детальное управление на уровне точек** : движение объектов представляется плотными точечными траекториями, что обеспечивает точное управление на уровне областей
  * **Без изменений архитектуры** : бесшовно встраивается в Wan-I2V-14B без дополнительных модулей движения

**Связанные ссылки** :

  * [GitHub](https://github.com/ali-vilab/Wan-Move)
  * [Hugging Face](https://huggingface.co/Ruihang/Wan-Move-14B-480P)
  * [Статья](https://arxiv.org/abs/2512.08765)



## Рабочий процесс Wan-Move: изображение в видео

Предпросмотр результата рабочего процесса: ![Предпросмотр Wan-Move](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wanmove_480p-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan-Move Motion-Control» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## snowboard_rush.png

узел `LoadImage` · `snowboard_rush.png`

![snowboard_rush.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/snowboard_rush.png)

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

## Чекпойнт: Wan21-WanMove

Поместите в `ComfyUI/models/diffusion_models/`

## LoRA: LightX2V Distilled

Поместите в `ComfyUI/models/loras/`

## Текстовый энкодер: umt5

Поместите в `ComfyUI/models/text_encoders/`

## CLIP Vision: clip_vision_h

Поместите в `ComfyUI/models/clip_vision/`

## VAE: wan_2.1_vae

Поместите в `ComfyUI/models/vae/`

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 clip_vision/
    │   │      └── clip_vision_h.safetensors
    │   ├── 📂 loras/
    │   │      └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── Wan21-WanMove_fp8_scaled_e4m3fn_KJ.safetensors
    │   └── 📂 vae/
    │          └── wan_2.1_vae.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan-move.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan-move)

[Wan2.1 VACE](https://docs.comfy.org/ru/tutorials/video/wan/vace)[Wan-Alpha](https://docs.comfy.org/ru/tutorials/video/wan/wan-alpha)
