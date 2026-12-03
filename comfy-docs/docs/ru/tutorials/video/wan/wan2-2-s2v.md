---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-s2v/
title: Wan2.2-S2V \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u0430\u0443\u0434\u0438\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:46.359974+00:00
---

# Wan2.2-S2V в ComfyUI: генерация видео по аудио - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-s2v/

## На этой странице

Наверх

  * Нативный рабочий процесс Wan2.2 S2V в ComfyUI
    * Генерация видео по аудио с Wan2.2-S2V
    * 2\. Ссылки на модели
    * 3\. Инструкции по рабочему процессу
    * 3.1 О Lightning LoRA
    * 3.2 О моделях fp8_scaled и bf16
    * 3.3 Пошаговые инструкции



Wan Video

# Wan2.2-S2V в ComfyUI: генерация видео по аудио

Копировать страницуКопировать страницу

Анимируйте портрет по аудио с Wan2.2-S2V в ComfyUI: модели диффузии 14B fp8 или bf16 и расширение видео для роликов длиной в минуты.

Копировать страницуКопировать страницу

Мы рады сообщить, что Wan2.2-S2V, продвинутая модель генерации видео по аудио, теперь поддерживается в ComfyUI нативно! Эта мощная ИИ-модель превращает статические изображения и аудио в динамичное видео и подходит для диалогов, пения, выступлений и других творческих задач. **Ключевые особенности модели**

  * **Генерация видео по аудио** : превращает статические изображения и аудио в синхронизированное видео
  * **Качество кинематографического уровня** : создаёт видео кинематографического качества с естественной мимикой и движениями
  * **Генерация длиной в минуты** : поддерживает создание длинных видео
  * **Поддержка разных форматов** : работает с персонажами в полный рост и по пояс
  * **Расширенный контроль движения** : генерирует действия и окружение по текстовым инструкциям

Код Wan2.2 S2V: [GitHub](https://github.com/aigc-apps/VideoX-Fun) Модель Wan2.2 S2V: [Hugging Face](https://huggingface.co/Wan-AI/Wan2.2-S2V-14B)

## Нативный рабочий процесс Wan2.2 S2V в ComfyUI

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

### Генерация видео по аудио с Wan2.2-S2V

Превращайте статические изображения и аудио в динамичные видео с идеальной синхронизацией и генерацией длиной в минуты. ![Превью рабочего процесса генерации видео по аудио Wan2.2-S2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_s2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan2.2 S2V» в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы:

## video_wan2_2_14B_s2v_reference_image.jpg

`LoadImage`, узел 52 · `video_wan2_2_14B_s2v_reference_image.jpg`

## video_wan2_2_14B_s2v_input_audio.MP3

`LoadAudio`, узел 58 · `video_wan2_2_14B_s2v_input_audio.MP3`

![video_wan2_2_14B_s2v_reference_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2_2_14B_s2v_reference_image.jpg)

### 2\. Ссылки на модели

Модели можно найти в [нашем репозитории](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) **diffusion_models**

## wan2.2_s2v_14B_fp8_scaled.safetensors

Модель диффузии FP8 scaled. Поместите в `ComfyUI/models/diffusion_models/`

## wan2.2_s2v_14B_bf16.safetensors

Модель диффузии BF16. Поместите в `ComfyUI/models/diffusion_models/`

**audio_encoders**

## wav2vec2_large_english_fp16.safetensors

Модель аудиоэнкодера. Поместите в `ComfyUI/models/audio_encoders/`

**vae**

## wan_2.1_vae.safetensors

Модель VAE Wan2.1. Поместите в `ComfyUI/models/vae/`

**text_encoders**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

Текстовый энкодер FP8 scaled. Поместите в `ComfyUI/models/text_encoders/`
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_s2v_14B_fp8_scaled.safetensors
    │   │   └─── wan2.2_s2v_14B_bf16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   ├───📂 audio_encoders/ # Создайте её, если не можете найти эту папку
    │   │   └─── wav2vec2_large_english_fp16.safetensors 
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Инструкции по рабочему процессу

![Инструкции по рабочему процессу](https://mintcdn.com/dripart/ht3vzHrjy1qaRsl9/images/tutorial/video/wan/wan_2.2_14b_s2v.jpg?fit=max&auto=format&n=ht3vzHrjy1qaRsl9&q=85&s=295f87179e12d937cbfbcc3e21d474c0)

#### 3.1 О Lightning LoRA

#### 3.2 О моделях fp8_scaled и bf16

Обе модели можно найти [здесь](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models):

## wan2.2_s2v_14B_fp8_scaled.safetensors

Модель диффузии FP8 scaled

## wan2.2_s2v_14B_bf16.safetensors

Модель диффузии BF16

В этом шаблоне используется `wan2.2_s2v_14B_fp8_scaled.safetensors`, для которого требуется меньше VRAM. Но вы можете попробовать `wan2.2_s2v_14B_bf16.safetensors`, чтобы снизить потерю качества.

#### 3.3 Пошаговые инструкции

**Шаг 1: Загрузить модели**

  1. **Загрузить модель диффузии** : загрузите `wan2.2_s2v_14B_fp8_scaled.safetensors` или `wan2.2_s2v_14B_bf16.safetensors`
     * В предлагаемом рабочем процессе используется `wan2.2_s2v_14B_fp8_scaled.safetensors`, для которого требуется меньше VRAM
     * Но вы можете попробовать `wan2.2_s2v_14B_bf16.safetensors`, чтобы снизить потерю качества
  2. **Загрузить CLIP** : загрузите `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. **Загрузить VAE** : загрузите `wan_2.1_vae.safetensors`
  4. **AudioEncoderLoader** : загрузите `wav2vec2_large_english_fp16.safetensors`
  5. **LoraLoaderModelOnly** : загрузите `wan2.2_t2v_lightx2v_4steps_lora_v1.1_high_noise.safetensors` (Lightning LoRA)
     * Мы протестировали все lightning LoRA для wan2.2. Поскольку это не LoRA, специально обученная для Wan2.2 S2V, многие ключевые значения не совпадают, но мы добавили её, так как она значительно сокращает время генерации. Мы продолжим оптимизировать этот шаблон
     * Её использование приведёт к заметной потере динамики и качества
     * Если качество результата кажется вам слишком низким, попробуйте оригинальный рабочий процесс с 20 шагами
  6. **LoadAudio** : загрузите предоставленный нами аудиофайл или собственное аудио
  7. **Загрузить изображение** : загрузите референсное изображение
  8. **Размеры батча** : задайте в соответствии с количеством добавленных узлов подграфа Video S2V Extend
     * Каждый подграф Video S2V Extend добавляет 77 кадров к итоговому результату
     * Например: если вы добавили 2 подграфа Video S2V Extend, размер батча должен быть 3, то есть общее количество итераций выборки
     * **Chunk Length** : оставьте значение по умолчанию 77
  9. **Настройки сэмплера** : выберите настройки в зависимости от того, используете ли вы Lightning LoRA
     * С 4-шаговой Lightning LoRA: steps: 4, cfg: 1.0
     * Без 4-шаговой Lightning LoRA: steps: 20, cfg: 6.0
  10. **Настройки размера** : задайте размеры выходного видео
  11. **Video S2V Extend** : узлы подграфа расширения видео. Поскольку по умолчанию за одну выборку создаётся 77 кадров, а модель работает на 16 fps, каждое расширение даёт 77 / 16 = 4.8125 секунды видео
     * Нужно рассчитать количество узлов подграфа расширения видео так, чтобы оно соответствовало длине входного аудио. Например: если входное аудио длится 14 с, всего нужно 14x16=224 кадра, каждое расширение даёт 77 кадров, значит нужно 224/77 = 2.9, округляем вверх до 3 узлов подграфа расширения видео
  12. Нажмите Ctrl-Enter или кнопку Run, чтобы выполнить рабочий процесс



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan2-2-s2v.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan2-2-s2v)

[Wan Dancer](https://docs.comfy.org/ru/tutorials/video/wan/wan-dancer)[Wan2.2 Fun Inp](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-inp)
