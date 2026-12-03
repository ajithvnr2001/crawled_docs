---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan-dancer/
title: Wan Dancer: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0442\u0430\u043d\u0446\u0435\u0432\u0430\u043b\u044c\u043d\u043e\u0433\u043e \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u043c\u0443\u0437\u044b\u043a\u0435 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.268377+00:00
---

# Wan Dancer: генерация танцевального видео по музыке - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan-dancer/

## На этой странице

Наверх

  * Ключевые особенности модели
  * Обзор рабочего процесса
  * Рабочий процесс Wan Dancer
    * Wan Dancer: музыка в танец
    * 3\. Скачать модели вручную
    * 4\. Инструкции по рабочему процессу
    * 5\. Выход
  * Информация о модели
  * Сообщить о проблемах



Wan Video

# Wan Dancer: генерация танцевального видео по музыке

Копировать страницуКопировать страницу

Создавайте синхронизированные танцевальные видео по музыке с Wan Dancer в ComfyUI. Используйте референсное изображение и аудио для выразительных движений.

Копировать страницуКопировать страницу

Wan Dancer: это модель генерации танцевального видео по аудио, построенная на архитектуре Wan 2.2. Она использует иерархическую структуру с глобальной и локальной экспертными моделями для создания согласованных и выразительных танцевальных видео, синхронизированных с входной музыкой. По референсному изображению персонажа и аудиодорожке Wan Dancer создаёт танцевальное видео, в котором персонаж выполняет движения, соответствующие ритму и стилю музыки. Глобальная модель отвечает за общую структуру танца и координацию тела, а локальная модель уточняет мелкие детали движения для естественного результата высокого качества.

## Ключевые особенности модели

  * **Генерация танца под аудио** : создаёт танцевальные движения прямо из музыки без ручного кейфрейминга и захвата движения
  * **Иерархическая структура** : двухэтапная архитектура (глобальная и локальная) для согласованного движения тела и детальной доработки движений
  * **Синхронизация с музыкой** : танцевальные движения естественно выровнены по ритму и темпу входного аудио
  * **Управление стилем** : настраиваемые стиль танца и амплитуда движений для творческого направления
  * **Генерация длительностью в минуты** : создаёт длинные связные танцевальные видео с временной согласованностью на всём протяжении



## Обзор рабочего процесса

Рабочий процесс Wan Dancer принимает два входных данных: референсное изображение персонажа и аудиофайл. Он создает два выходных видео: глобальный предпросмотр, показывающий общую структуру танца, и финальный улучшенный результат с более детальной проработкой движения.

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

## Рабочий процесс Wan Dancer

### Wan Dancer: музыка в танец

Генерируйте связные танцевальные видео длиной в минуты из музыки с помощью иерархической структуры Wan Dancer. Загрузите музыкальный файл и референсное изображение, чтобы получить синхронизированные танцевальные видео. ![Предпросмотр рабочего процесса Wan Dancer: музыка в танец](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan_dancer-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan Dancer» в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы:

## blue_dancer.png

Узел `LoadImage` 547 · `blue_dancer.png`

## wan_dancer_reference_audio.mp3

Узел `LoadAudio` 548 · `wan_dancer_reference_audio.mp3`

![blue_dancer.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/blue_dancer.png)

### 3\. Скачать модели вручную

**Диффузионные модели**

  * [wan2.2_dancer_14b_global_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-Dancer/blob/main/diffusion_models/wan2.2_dancer_14b_global_fp8_scaled.safetensors)
  * [wan2.2_dancer_14b_local_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-Dancer/blob/main/diffusion_models/wan2.2_dancer_14b_local_fp8_scaled.safetensors)

**LoRA**

  * [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors)

**Текстовый энкодер**

  * [umt5_xxl_fp16.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp16.safetensors)

**CLIP Vision**

  * [clip_vision_h.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/clip_vision/clip_vision_h.safetensors)

**VAE**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan2_1_VAE_bf16.safetensors)


    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_dancer_14b_global_fp8_scaled.safetensors
    │   │   └─── wan2.2_dancer_14b_local_fp8_scaled.safetensors
    │   ├───📂 loras/
    │   │   └─── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp16.safetensors
    │   ├───📂 clip_vision/
    │   │   └─── clip_vision_h.safetensors
    │   └───📂 vae/
    │       └── Wan2_1_VAE_bf16.safetensors
    

### 4\. Инструкции по рабочему процессу

Wan Dancer обрабатывает 149 кадров за один раз и требует значительного объёма VRAM. Рабочий процесс по умолчанию выдаёт 5-секундное видео. Перед запуском этого рабочего процесса убедитесь, что у вас есть GPU с достаточным объёмом VRAM.

  1. **Загрузите референсное изображение** : используйте узел `Load Image`, чтобы загрузить изображение персонажа. Во входе по умолчанию используется `blue_dancer.png`.
  2. **Загрузите аудиофайл** : используйте узел `Load Audio`, чтобы загрузить музыку или аудиодорожку. Во входе по умолчанию используется `wan_dancer_reference_audio.mp3`.
  3. **Настройте параметры танца** :
     * `dance_style`: выберите стиль танца для выходного видео
     * `motion_amplitude`: управляйте интенсивностью танцевальных движений
     * `audio_duration`: установите значение, соответствующее длительности входного аудио
     * `final_duration`: выберите итоговую длительность выходного видео
  4. **Настройте размеры выходного видео** :
     * `width` и `height`: задайте разрешение выходного видео. Выбирайте значения, соответствующие доступному объёму VRAM вашей GPU.
  5. **Проверьте пути к моделям** : убедитесь, что виджеты выбора моделей указывают на правильные файлы моделей:
     * `global_model`: должен загружать `wan2.2_dancer_14b_global_fp8_scaled.safetensors`
     * `local_model`: должен загружать `wan2.2_dancer_14b_local_fp8_scaled.safetensors`
     * `lightning_lora`: должен загружать `lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors`
     * `clip_vision`: должен загружать `clip_vision_h.safetensors`
  6. **Запустите генерацию** : нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(Cmd) + Enter`, чтобы выполнить генерацию видео.



### 5\. Выход

Рабочий процесс создаёт два выходных видео:

  * **Предпросмотр глобального выхода** : показывает общую структуру танца, сгенерированную глобальной моделью
  * **Итоговый выход** : улучшенное танцевальное видео после обработки локальной моделью

Оба выхода сохраняются автоматически с помощью узлов `SaveVideo`.

## Информация о модели

Wan Dancer это модель с открытым исходным кодом, выпущенная под лицензией Apache 2.0. Веса модели доступны на Hugging Face:

  * [Comfy-Org/Wan-Dancer](https://huggingface.co/Comfy-Org/Wan-Dancer): глобальная и локальная diffusion-модели



## Сообщить о проблемах

Если вы столкнулись с ошибками во время выполнения или неожиданным поведением:

  * Убедитесь, что ComfyUI обновлён до последней версии
  * Проверьте, что все обязательные модели скачаны и размещены в правильных каталогах
  * Для пользователей Desktop/Cloud: обновления следуют стабильным релизам, поэтому модели, поддерживаемые в ночных сборках, могут быть доступны не сразу

Сообщить о проблемах: [ComfyUI/issues](https://github.com/Comfy-Org/ComfyUI/issues)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan-dancer.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan-dancer)

[Wan2.2 Animate](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-animate)[Wan2.2 S2V](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-s2v)
