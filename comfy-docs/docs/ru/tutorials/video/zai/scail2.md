---
url: https://docs.comfy.org/ru/tutorials/video/zai/scail2/
title: SCAIL-2 \u0432 ComfyUI: \u0430\u043d\u0438\u043c\u0430\u0446\u0438\u044f \u0438 \u0437\u0430\u043c\u0435\u043d\u0430 \u043f\u0435\u0440\u0441\u043e\u043d\u0430\u0436\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.882002+00:00
---

# SCAIL-2 в ComfyUI: анимация и замена персонажа - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/zai/scail2/

## На этой странице

Наверх

  * Рабочий процесс замены персонажа SCAIL-2
    * Замена персонажа SCAIL-2
  * Как работает рабочий процесс
    * Длинные видео
  * Два режима
  * Входы и параметры
    * Общие параметры (Base и Extend)
    * Трекинг SAM3 (два входа)
  * Установка моделей
    * Обязательные модели
    * Расположение файлов



ZAI

# SCAIL-2 в ComfyUI: анимация и замена персонажа

Копировать страницуКопировать страницу

Анимируйте персонажа с изображения по управляющему видео или заменяйте его в видео с помощью SCAIL-2.

Копировать страницуКопировать страницу

**SCAIL-2** представляет собой сквозную модель анимации персонажей, построенную на Wan2.1. Она управляет референсным изображением персонажа с помощью управляющего видео, что позволяет как анимировать персонажа (персонаж выполняет движение), так и заменять персонажа в видео (подменять отслеживаемого человека в видео референсным персонажем). **Ключевые возможности** :

  * **Сквозная анимация персонажа** : статичным изображением персонажа управляет движение из управляющего видео
  * **Два режима** : режим анимации (персонаж выполняет движение) и режим замены (подмена отслеживаемого человека референсным персонажем)
  * **Поддержка длинных видео** : расширенная генерация по чанкам с перекрытием кадров между сегментами
  * **Встроенные узлы ComfyUI** : используются нативные `WanSCAILToVideo`, `SCAIL2ColoredMask` и трекинг `SAM3`. Пользовательские узлы не нужны, достаточно стандартной загрузки моделей.

**Связанные ссылки** :

  * [Hugging Face: SCAIL-2](https://huggingface.co/zai-org/SCAIL-2)
  * [SCAIL-2 Diffusion Model](https://huggingface.co/Comfy-Org/SCAIL-2)



## Рабочий процесс замены персонажа SCAIL-2

### Замена персонажа SCAIL-2

Замените персонажа в видео, сохраняя движение и контекст сцены. ![Предварительный просмотр рабочего процесса замены персонажа SCAIL-2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan21_scail2_character_replacement-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «SCAIL-2 Character Replacement» в библиотеке шаблонов

**Входные материалы**

## Референсное изображение

Скачайте стандартное референсное изображение персонажа или используйте своё.

## Управляющее видео

Скачайте стандартное управляющее видео или используйте своё.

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

## Как работает рабочий процесс

В этом рабочем процессе используются два узла подграфа: подграф **Base** (первый сегмент) и подграф **Extend** (последующие сегменты). Это обеспечивает анимацию персонажа как для коротких, так и для длинных видео.

  1. **Загрузите** управляющее видео (`pose_video`) и референсное изображение персонажа
  2. **Подграф Base** обрабатывает первый сегмент (по умолчанию 81 кадр)
  3. **Подграф Extend** обрабатывает дополнительные сегменты со 2-го и далее, связывая `previous_frames` из предыдущего сегмента
  4. Просмотрите результат и сохраните его



## О подграфе

В этом рабочем процессе используются узлы подграфа для модульной обработки. Ознакомьтесь с документацией по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

### Длинные видео

Для более длинных видео рассчитайте количество сегментов: `ceil(total_frames / 76)`. Каждый сегмент, кроме первого, использует подграф Extend. Дублируйте узел Extend для дополнительных сегментов, свяжите выход `previous_frames` и увеличьте значение `segment_index`.

> **Примечание:** `WanSCAILToVideo` не может автоматически поставить в очередь все сегменты. Запускайте каждый сегмент вручную.

## Два режима

Режим| `replace_mode`| Фон маски драйвера| Краткое описание  
---|---|---|---  
**Замена**| `true` (по умолчанию)| Белый| Заменить отслеживаемого человека в управляющем видео на референс-персонажа  
**Анимация**| `false`| Черный| Референс-персонаж выполняет движение из управляющего видео  
  
Установите параметр `replace_mode` на обоих узлах подграфа.

## Входы и параметры

### Общие параметры (Base и Extend)

Параметр| Описание  
---|---  
`pose_video`| Управляющее видео, содержащее движение для переноса  
`reference_image`| Изображение персонажа для анимации или вставки  
`prompt`| Описание выходного видео  
`replace_mode`| `true` = замена, `false` = анимация  
`segment_index`| `1` для первого фрагмента, `2+` для продолжения. Смещение позы = `76 × (index − 1)`  
`width` / `height`| Разрешение на выходе, например `896×512`. Должно делиться на 16  
`frame_count`| Количество кадров на сегмент (по умолчанию: 81)  
`previous_frame_count`| Кадры перекрытия между сегментами (по умолчанию: 5)  
`pose_strength` / `pose_start` / `pose_end`| Сила условия позы и время его применения  
  
### Трекинг SAM3 (два входа)

Входы `sam3_video_object` и `sam3_image_object` управляют трекингом масок SAM3, **а не** промптом вывода SCAIL-2. Они определяют, какие объекты отслеживаются для цветных масок:

Вход| Цель| Выход  
---|---|---  
`sam3_video_object`| Управляющее видео| `pose_video_mask`  
`sam3_image_object`| Опорное изображение| `reference_image_mask`  
  
  * Используйте текст на основе открытого словаря (по умолчанию: `human`)
  * Используйте один и тот же термин, если объект совпадает на видео и на опорном изображении
  * Используйте разные термины, если на видео и на опорном изображении нужен разный акцент (например, в сценах с большим числом объектов)



## Установка моделей

Сначала обновите ComfyUI до последней версии, чтобы использовать встроенные узлы WanSCAILToVideo и SCAIL2ColoredMask.

### Обязательные модели

**diffusion_models**

  * [wan2.1_14B_SCAIL_2_fp16.safetensors](https://huggingface.co/Comfy-Org/SCAIL-2/blob/main/diffusion_models/wan2.1_14B_SCAIL_2_fp16.safetensors)

**text_encoders** (выберите один)

  * [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors)

**clip_vision**

  * [clip_vision_h.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/clip_vision/clip_vision_h.safetensors)

**vae**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan2_1_VAE_bf16.safetensors)

**loras**

  * [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors)
  * [wan2.1_SCAIL_2_DPO_lora_bf16.safetensors](https://huggingface.co/Comfy-Org/SCAIL-2/blob/main/loras/wan2.1_SCAIL_2_DPO_lora_bf16.safetensors)

**checkpoints**

  * [sam3.1_multiplex_fp16.safetensors](https://huggingface.co/Comfy-Org/sam3.1/blob/main/checkpoints/sam3.1_multiplex_fp16.safetensors)



### Расположение файлов
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └── wan2.1_14B_SCAIL_2_fp16.safetensors
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── clip_vision/
    │   │   └── clip_vision_h.safetensors
    │   ├── vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   ├── loras/
    │   │   ├── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   │   └── wan2.1_SCAIL_2_DPO_lora_bf16.safetensors
    │   └── checkpoints/
    │       └── sam3.1_multiplex_fp16.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/zai/scail2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/zai/scail2)

[Kandinsky 5.0](https://docs.comfy.org/ru/tutorials/video/kandinsky/kandinsky-5)[YuE2](https://docs.comfy.org/ru/tutorials/audio/yue2/yue2)
