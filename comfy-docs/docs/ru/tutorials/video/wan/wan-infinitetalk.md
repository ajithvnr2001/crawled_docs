---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan-infinitetalk/
title: Wan2.1 InfiniteTalk \u0432 ComfyUI: \u0441\u0438\u043d\u0445\u0440\u043e\u043d\u0438\u0437\u0430\u0446\u0438\u044f \u0433\u0443\u0431 \u043f\u043e \u0430\u0443\u0434\u0438\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.974811+00:00
---

# Wan2.1 InfiniteTalk в ComfyUI: синхронизация губ по аудио - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan-infinitetalk/

## На этой странице

Наверх

  * Рабочий процесс InfiniteTalk для преобразования изображения в видео
  * Установка моделей
    * Расположение моделей
    * Примеры входных файлов
  * Шаги рабочего процесса
    * Увеличение длины видео



Wan2.1

# Wan2.1 InfiniteTalk в ComfyUI: синхронизация губ по аудио

Копировать страницуКопировать страницу

InfiniteTalk: модель дубляжа видео на базе Wan2.1, синхронизирует губы и движения тела персонажа с любым входным аудио.

Копировать страницуКопировать страницу

**Wan2.1 InfiniteTalk** это открытая модель генерации видео по аудио, построенная на Wan2.1 и разработанная [MeiGen-AI](https://github.com/MeiGen-AI/InfiniteTalk). Она позволяет генерировать видео с говорящим человеком в полный рост из одного референсного изображения и аудиовхода. Движения рта и тела персонажа автоматически синхронизируются с поданным аудио. **Ключевые возможности** :

  * **Синхронизация губ по аудио** : генерация естественных движений рта, соответствующих входному аудио
  * **Движение всего тела** : сохраняет идентичность, фон и движение камеры, добавляя синхронизированное движение тела
  * **Два режима** : поддержка сценариев как с одним персонажем, так и с несколькими
  * **Нативный для ComfyUI** : встроенный узел `WanInfiniteTalkToVideo`, пользовательские узлы не требуются

**Связанные ссылки** :

  * [Репозиторий InfiniteTalk на GitHub](https://github.com/MeiGen-AI/InfiniteTalk)
  * [Репозиторий кода Wan2.1](https://github.com/Wan-Video/Wan2.1)
  * [Репозиторий моделей Wan2.1](https://huggingface.co/Wan-AI)



## О подграфе

В этом рабочем процессе используются узлы подграфов для модульной обработки. Обратитесь к документации по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

## Рабочий процесс InfiniteTalk для преобразования изображения в видео

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «InfiniteTalk» в Библиотеке шаблонов

![ПРЕДПРОСМОТР рабочего процесса Wan2.1 InfiniteTalk](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_1_infinitetalk-1.webp)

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

## Установка моделей

Следующие модели необходимо скачать и поместить в соответствующие каталоги: **diffusion_models**

  * [Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors](https://huggingface.co/Kijai/WanVideo_comfy_fp8_scaled/resolve/main/I2V/Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors)

**text_encoders**

  * [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors)

**model_patches**

  * [wan2.1_infiniteTalk_single_fp16.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/model_patches/wan2.1_infiniteTalk_single_fp16.safetensors): для сценариев с одним персонажем
  * [wan2.1_infiniteTalk_multi_fp16.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/model_patches/wan2.1_infiniteTalk_multi_fp16.safetensors): для сценариев с несколькими персонажами

**audio_encoders**

  * [wav2vec2-chinese-base_fp16.safetensors](https://huggingface.co/Kijai/wav2vec2_safetensors/resolve/main/wav2vec2-chinese-base_fp16.safetensors)

**vae**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan2_1_VAE_bf16.safetensors)

**loras**

  * [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors)



### Расположение моделей
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 model_patches/
    │   │   ├── wan2.1_infiniteTalk_single_fp16.safetensors
    │   │   └── wan2.1_infiniteTalk_multi_fp16.safetensors
    │   ├── 📂 audio_encoders/
    │   │   └── wav2vec2-chinese-base_fp16.safetensors
    │   ├── 📂 vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   └── 📂 loras/
    │       └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    

### Примеры входных файлов

Скачайте эти примеры входных файлов и перетащите их в соответствующие узлы:

## Скачать пример изображения

Референсное изображение персонажа

## Скачать аудио спикера 1

Аудиодорожка для персонажа 1

## Скачать аудио спикера 2

Аудиодорожка для персонажа 2

## Шаги рабочего процесса

  1. **Загрузите входное изображение** : перетащите референсное изображение персонажа в узел `Load Image`. Для сценариев с несколькими персонажами используйте Редактор масок, чтобы нарисовать маски для каждого персонажа.
  2. **Загрузите аудиодорожки** : подключите аудиофайлы к узлам `Load Audio` (по одному на каждого персонажа).
  3. **Загрузите модель диффузии** : убедитесь, что узел `Load Diffusion Model` использует `Wan2_1-I2V-14B-480p_fp8_e4m3fn_scaled_KJ.safetensors`.
  4. **Загрузите патчи модели** : загрузите подходящий патч InfiniteTalk (вариант `single` или `multi`) через узел `ModelPatchLoader`.
  5. **Настройте InfiniteTalk** : задайте параметры узла `WanInfiniteTalkToVideo`, такие как `length` (длина видео в кадрах), `motion_frame_count` (предыдущие кадры, используемые как контекст движения) и `audio_scale`.
  6. **Сгенерируйте видео** : запустите рабочий процесс. Модель создаст видео с говорящим персонажем в полный рост, синхронизированное с входным аудио.



### Увеличение длины видео

Каждая группа **Video Extend** удлиняет видео примерно на 3,24 секунды (81 кадр при 25 fps). Если ваше аудио длиннее, вы можете:

  1. Выделите рамкой группу «Video Extend»
  2. Нажмите `Ctrl-C` (копировать), затем `Ctrl-Shift-V` (вставить со связями)
  3. Подключите выход `IMAGE` предыдущего узла `InfiniteTalk (Base Generation)` ко входу `previous_frames` нового узла `WanInfiniteTalkToVideo`
  4. Подключите выход `IMAGE` узла `Batch Images` ко входу изображения нового узла `Batch Images`



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan-infinitetalk.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan-infinitetalk)

[Wan2.1](https://docs.comfy.org/ru/tutorials/video/wan/wan-video)[Causal Forcing I2V](https://docs.comfy.org/ru/tutorials/video/wan/wan-causal-forcing)
