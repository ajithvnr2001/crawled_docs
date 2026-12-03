---
url: https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-fun-controlnet/
title: MiniMax H3 Fun ControlNet Union: \u0443\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u043f\u043e\u0437\u043e\u0439, \u0433\u043b\u0443\u0431\u0438\u043d\u043e\u0439 \u0438 Canny - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.082339+00:00
---

# MiniMax H3 Fun ControlNet Union: управление позой, глубиной и Canny - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-fun-controlnet/

## На этой странице

Наверх

  * Загрузки моделей
  * Хранение моделей
  * Советы по составлению промптов



MiniMax H3

# MiniMax H3 Fun ControlNet Union: управление позой, глубиной и Canny

Копировать страницуКопировать страницу

Управляйте движением в видео MiniMax H3 в ComfyUI с помощью Canny, Depth, HED, MLSD или Pose, а также инпейтинга по маске с патчем Fun ControlNet Union.

Копировать страницуКопировать страницу

Управляйте движением видео MiniMax H3 с помощью контрольного видео, а не только текста. Патч Fun ControlNet Union ([alibaba-pai/MiniMax-H3-Fun-Controlnet-Union](https://huggingface.co/alibaba-pai/MiniMax-H3-Fun-Controlnet-Union), упакованный в [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)) представляет собой единый чекпойнт, который задаёт условие для H3 на основе контрольных видео Canny, Depth, HED, MLSD или Pose, а также выполняет инпейтинг видео с маской. Он работает с обоими файлами трансформера `fl2va` и `ref2va`. ![Предпросмотр рабочего процесса MiniMax H3 Fun ControlNet Union](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_minimax_h3_fun_controlnet_union-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «MiniMax H3 Fun ControlNet Union» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `Load Video`:

## dancer_field_pose.mp4

Контрольное видео позы, используемое в примере рабочего процесса, или ваше собственное видео.

Для этого шаблона требуется ComfyUI 0.35.0 или более поздняя версия. В примере используется контрольное видео позы: встроенный подграф SDPose извлекает скелет позы из входного видео, поэтому результат воспроизводит движения танцора. Вы также можете подключить любое предварительно обработанное контрольное видео напрямую ко входу `control_video` узла `Apply MiniMax H3 Fun ControlNet`.

## Загрузки моделей

## Модель диффузии: minimax_h3_ref2va_pruned_int8_convrot

Поместите в `ComfyUI/models/diffusion_models/`

## Патч ControlNet: minimax_h3_fun_controlnet_union_pruned_int8_convrot

Поместите в `ComfyUI/models/model_patches/`

## Текстовый энкодер: qwen3vl_32b_minimax_h3_nvfp4_awq

Поместите в `ComfyUI/models/text_encoders/`

## VAE: minimax_h3_video_vae_int8_convrot

Поместите в `ComfyUI/models/vae/`

## VAE: minimax_h3_audio_vae_fp32

Поместите в `ComfyUI/models/vae/`

## LoRA: minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16

Обеспечивает работу опционального турбо-режима Lightning LoRA. Поместите в `ComfyUI/models/loras/`

## Чекпойнт: sdpose_wholebody_fp16

Экстрактор позы, который использует встроенный подграф SDPose. Поместите в `ComfyUI/models/checkpoints/`

## Детектор: rt_detr_v4-x-hgnet_fp16

Детектор людей, который использует встроенный подграф SDPose. Поместите в `ComfyUI/models/diffusion_models/`

## Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── minimax_h3_ref2va_pruned_int8_convrot.safetensors
    │   │   └── rt_detr_v4-x-hgnet_fp16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    │   ├── 📂 vae/
    │   │   ├── minimax_h3_video_vae_int8_convrot.safetensors
    │   │   └── minimax_h3_audio_vae_fp32.safetensors
    │   ├── 📂 loras/
    │   │   └── minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors
    │   ├── 📂 model_patches/
    │   │   └── minimax_h3_fun_controlnet_union_pruned_int8_convrot.safetensors
    │   └── 📂 checkpoints/
    │       └── sdpose_wholebody_fp16.safetensors
    

## Советы по составлению промптов

  1. **Длина видео** : Целевое видео длится от 5 до 15 секунд на сетке кадров 17n+5 при 24 кадрах/с (124 кадра = 5 секунд). Управляющее видео длиннее целевого обрезается до первых кадров; более короткое удерживает последний кадр. Чтобы длина точно совпадала с длиной управляющего видео, подключите вычисленный в примере выход `batch_size` ко входу длины узла `MiniMax H3 Reference to Video`
  2. **Направление и сила** : Оставляйте `guidance_scale` равным 1.0. Повышайте `strength` патча выше 1, только если результат отклоняется от управляющего сигнала
  3. **Инпейтинг видео** : Подключите маску ко входу `mask`: области, отмеченные `1`, создаются заново под управлением необязательного входа `source_video`, а остальная часть кадра остаётся неизменной
  4. **Режим Turbo (необязательно)** : Установите флажок **Lightning LoRA** , чтобы использовать 4-шаговую turbo LoRA для гораздо более быстрой генерации с немного более низким качеством аудио и движения
  5. **Подготовка управляющих видео** : ComfyUI поставляется со встроенными узлами предварительной обработки для каждого типа управления. См. [узел Detect Edges (Canny)](https://docs.comfy.org/built-in-nodes/Canny) для рёбер и [учебник Depth Anything 3](https://docs.comfy.org/tutorials/utility/depth-anything-3) для карт глубины



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/minimax/minimax-h3-fun-controlnet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/minimax/minimax-h3-fun-controlnet)

[Опорные кадры](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-multiframe)[Руководство по промптам](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-prompt-guide)
