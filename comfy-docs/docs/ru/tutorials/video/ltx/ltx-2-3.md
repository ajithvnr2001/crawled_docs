---
url: https://docs.comfy.org/ru/tutorials/video/ltx/ltx-2-3/
title: LTX-2.3 \u0432 ComfyUI: \u0440\u0430\u0431\u043e\u0447\u0438\u0435 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u044b \u0434\u043b\u044f \u0432\u0438\u0434\u0435\u043e \u0438 \u0430\u0443\u0434\u0438\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:43.806268+00:00
---

# LTX-2.3 в ComfyUI: рабочие процессы для видео и аудио - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/ltx/ltx-2-3/

## На этой странице

Наверх

  * Ключевые возможности
  * Начало работы
  * Выбрать шаблонный рабочий процесс
  * Нативные рабочие процессы ComfyUI
    * LTX-2.3: текст в видео
    * Загрузки моделей
    * Хранение моделей
    * Советы по составлению промптов
    * LTX-2.3: изображение в видео
    * Загрузки моделей
    * Хранение моделей
    * LTX-2.3: видео из первого и последнего кадра
    * Загрузки моделей
    * Хранение моделей
    * LTX-2.3: изображение и аудио в видео
    * Загрузки моделей
    * Хранение моделей
    * LTX-2.3 IC-LoRA Union Control
    * Загрузки моделей
    * Хранение моделей
    * Редактирование видео с помощью IC-LoRA
    * Удалить субтитры из видео
    * Удалить объект из видео
    * Восстановить архивную запись
    * Видео-аутпейнтинг
    * Бегающие глаза
    * LTX-2.3 ID LoRA
    * Загрузки моделей
    * Хранение моделей
  * Советы по составлению промптов
  * Ресурсы



LTX

# LTX-2.3 в ComfyUI: рабочие процессы для видео и аудио

Копировать страницуКопировать страницу

Используйте LTX-2.3 в ComfyUI: рабочие процессы для текста в видео, изображения в видео, FLF2V, видео по аудио, управления IC-LoRA и персонализации ID-LoRA.

Копировать страницуКопировать страницу

[LTX-2.3](https://huggingface.co/Lightricks/LTX-2.3) — последняя эволюция открытой модели генерации аудио и видео от Lightricks, которая теперь нативно поддерживается в ComfyUI. Развивая LTX-2, этот релиз приносит значительные улучшения качества мелких деталей, портретного видео, аудио, согласованности при генерации из изображения в видео, понимания промптов и рендеринга текста. В ComfyUI входят шесть нативных рабочих процессов для LTX-2.3, каждый из которых рассчитан на определённый режим генерации:

  * **Text-to-Video** (T2V): генерируйте видео по текстовым промптам
  * **Image-to-Video** (I2V): генерируйте видео по входному изображению
  * **FLF2V** : интерполируйте между начальным и конечным изображением
  * **Image-Audio-to-Video** (IA2V): генерируйте видео с синхронизацией губ по изображению и аудио
  * **IC-LoRA Union Control** : управляйте генерацией видео с помощью карт глубины, позы или контуров
  * **ID-LoRA** : генерируйте персонализированные видео с синхронизированным аудио по референсному изображению и аудиоклипу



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

## Ключевые возможности

  * **Более мелкие детали** : новое латентное пространство и обновлённый VAE для более резких текстур, более чистых рёбер и более точной визуализации
  * **Поддержка портретной ориентации 9:16** : значительно улучшено качество вертикальных портретных видео
  * **Улучшенное аудио** : более чистый звук с уменьшенным шумом и улучшенной передачей диалогов
  * **Улучшенное преобразование изображения в видео** : более стабильное движение и меньше артефактов
  * **Более точное понимание промптов** : улучшенный текстовый энкодер для более точной интерпретации
  * **Нативная поддержка ComfyUI** : все рабочие процессы встроены, пользовательские узлы не требуются



## Начало работы

LTX-2.3 поддерживается в ComfyUI нативно. Чтобы начать:

  1. Обновите ComfyUI до последней версии
  2. Перейдите в **Библиотека шаблонов** > **Видео** и выберите любой рабочий процесс LTX-2.3
  3. Следуйте инструкциям во всплывающем окне, чтобы скачать модели и запустить рабочий процесс



## Выбрать шаблонный рабочий процесс

В **Template Library** > **Video** доступно шесть нативных шаблонов LTX-2.3 (это примеры, а не полный список).

## Текст в видео (T2V)

Текстовые промпты с улучшенным пониманием промптов и отрисовкой текста.

## Изображение в видео (I2V)

Анимация статичного изображения с более плавным движением.

## Первый и последний кадр (FLF2V)

Интерполяция между начальным и конечным изображением.

## Изображение и аудио (IA2V)

Видео с синхронизацией губ по изображению и аудиоклипу.

## IC-LoRA Union Control

Управление с помощью видео глубины, позы, контуров или других направляющих.

## ID-LoRA

Персонализированное видео с синхронизированным аудио по референсному изображению и голосу.

## Нативные рабочие процессы ComfyUI

### LTX-2.3: текст в видео

Генерируйте видео из текстовых промптов с улучшенным пониманием промптов и рендерингом текста. ![Предпросмотр рабочего процесса LTX-2.3: текст в видео](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_t2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «LTX-2.3 T2V» в Библиотеке шаблонов

#### Загрузки моделей

## Чекпойнт: ltx-2.3-22b-dev-fp8

Поместите в `ComfyUI/models/checkpoints/`

## LoRA: distilled 1.1

Поместите в `ComfyUI/models/loras/`

## LoRA: gemma abliterated

Поместите в `ComfyUI/models/loras/`

## Текстовый энкодер: gemma 12B

Поместите в `ComfyUI/models/text_encoders/`

## Апскейлер: spatial x2

Поместите в `ComfyUI/models/latent_upscale_models/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

#### Советы по составлению промптов

  1. **Основные действия** : описывайте события и действия по мере их развития во времени
  2. **Визуальные детали** : опишите все визуальные детали, которые вы хотите видеть в видео
  3. **Аудио** : опишите звуки и диалоги, необходимые для сцены



* * *

### LTX-2.3: изображение в видео

Генерируйте видео из входного изображения с улучшенной согласованностью движения. ![Предпросмотр рабочего процесса LTX-2.3: изображение в видео](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_i2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «LTX-2.3 I2V» в Библиотеке шаблонов

## Входное изображение: egyptian_queen.png

Скачайте стандартное входное изображение или используйте собственное.

#### Загрузки моделей

Рабочий процесс I2V использует тот же набор моделей, что и текст в видео.

## Чекпойнт: ltx-2.3-22b-dev-fp8

Поместите в `ComfyUI/models/checkpoints/`

## LoRA: distilled 1.1

Поместите в `ComfyUI/models/loras/`

## LoRA: gemma abliterated

Поместите в `ComfyUI/models/loras/`

## Текстовый энкодер: gemma 12B

Поместите в `ComfyUI/models/text_encoders/`

## Апскейлер: spatial x2

Поместите в `ComfyUI/models/latent_upscale_models/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

* * *

### LTX-2.3: видео из первого и последнего кадра

Интерполируйте между начальным и конечным изображением, чтобы получить плавный переход в видео. ![Предпросмотр рабочего процесса LTX-2.3 «первый и последний кадры в видео»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_flf2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «LTX-2.3 FLF2V» в Библиотеке шаблонов

## Начальное изображение: high_view_classic_car.png

Первый кадр видео.

## Конечное изображение: low_view_classic_car.png

Последний кадр видео.

#### Загрузки моделей

В рабочем процессе FLF2V используется distilled-чекпойнт вместо чекпойнта dev.

## Чекпойнт: ltx-2.3-22b-distilled-fp8

Поместите в `ComfyUI/models/checkpoints/`

## Текстовый энкодер: gemma 12B

Поместите в `ComfyUI/models/text_encoders/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-distilled-fp8.safetensors
    │   └── 📂 text_encoders/
    │       └── gemma_3_12B_it_fp4_mixed.safetensors
    

* * *

### LTX-2.3: изображение и аудио в видео

Загрузите изображение и аудиофайл, чтобы сгенерировать видео с синхронизацией движения губ. ![Предпросмотр рабочего процесса LTX-2.3 «Изображение и аудио в видео»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_ia2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «LTX-2.3 IA2V» в библиотеке шаблонов

## Входное изображение: cactus_man.png

Референсное изображение говорящего персонажа.

## Референсное аудио: ltx_23_audio.mp3

Аудиодорожка для синхронизации губ.

#### Загрузки моделей

Рабочий процесс IA2V использует тот же набор моделей, что и рабочий процесс «текст в видео».

## Чекпойнт: ltx-2.3-22b-dev-fp8

Поместите в `ComfyUI/models/checkpoints/`

## LoRA: distilled 1.1

Поместите в `ComfyUI/models/loras/`

## LoRA: gemma abliterated

Поместите в `ComfyUI/models/loras/`

## Текстовый энкодер: gemma 12B

Поместите в `ComfyUI/models/text_encoders/`

## Апскейлер: spatial x2

Поместите в `ComfyUI/models/latent_upscale_models/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

* * *

### LTX-2.3 IC-LoRA Union Control

Генерируйте видео LTX-2.3 с помощью IC-LoRA, используя выровненные управляющие входы, такие как карты глубины, поза или рёбра. IC-LoRA это in-context LoRA, обученная поверх LTX-2.3 и применяющая структурное управление на основе референсного видео. Она принимает управляющие сигналы от различных предобработчиков, включая карты глубины, рёбра Canny и скелеты поз. В этом рабочем процессе используется подграф для модульной обработки. ![Превью LTX-2.3 IC-LoRA](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_ic_lora-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «LTX-2.3 IC-LoRA» в библиотеке шаблонов

## Подробнее о подграфах

В этом рабочем процессе для модульной обработки используется узел подграфа. Обратитесь к документации по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

**Входные материалы**

## Управляющее видео: stone_ruins.mp4

Видео-драйвер для извлечения управляющего сигнала.

## Референсное изображение: the_forgotten_gate.png

Референсное изображение для стиля и содержимого.

#### Загрузки моделей

## Чекпойнт: ltx-2.3-22b-distilled-fp8

Поместите в `ComfyUI/models/checkpoints/`

## LoRA: IC-LoRA Union Control

Поместите в `ComfyUI/models/loras/`

## LoRA: gemma abliterated

Поместите в `ComfyUI/models/loras/`

## Текстовый энкодер: gemma 12B

Поместите в `ComfyUI/models/text_encoders/`

## Геометрия: MoGe Normal

Поместите в `ComfyUI/models/geometry_estimation/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-distilled-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 geometry_estimation/
    │       └── moge_2_vitl_normal_fp16.safetensors
    

* * *

### Редактирование видео с помощью IC-LoRA

Веса IC-LoRA не ограничиваются управлением генерацией. Библиотека шаблонов содержит готовые рабочие процессы LTX-2.3 IC-LoRA для редактирования существующего видео, и каждый из них запускается в Comfy Cloud или локально в ComfyUI. Чекпойнты IC-LoRA от сообщества, обученные на основе LTX-2.3 (например, семейство [LTX2.3-ICEdit-Insight](https://huggingface.co/joyfox/LTX2.3-ICEdit-Insight)), также совместимы с нативной моделью LTX-2.3.

#### Удалить субтитры из видео

Удалите субтитры, подписи, водяные знаки и другие текстовые наложения с видео: ![Превью рабочего процесса LTX-2.3 Remove Subtitles](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_remove_subtitles_from_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Remove Subtitles» в Библиотеке шаблонов

#### Удалить объект из видео

Удалите конкретный объект с переднего плана видео, описав его в промпте: ![Превью рабочего процесса LTX-2.3 Remove Object](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_obscura_remova_lora_remove_object_from_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Remove Object» в Библиотеке шаблонов

#### Восстановить архивную запись

Восстановите старые или повреждённые архивные записи: ![Превью рабочего процесса LTX-2.3 Restore Archival Footage](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_restore_archival_footage-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Restore Archival» в Библиотеке шаблонов

#### Видео-аутпейнтинг

Расширьте видео в любом направлении с помощью IC-LoRA LTX-2.3 Video Outpainting: ![Превью рабочего процесса LTX-2.3 Video Outpainting](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_video_outpainting-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Video Outpainting» в Библиотеке шаблонов

#### Бегающие глаза

Примените LoRA Googlyeyes для LTX-2.3 к входному видео, чтобы у всех в кадре появились бегающие глаза: ![Превью рабочего процесса LTX-2.3 Googly Eyes](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_googly_eyes-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Googly Eyes» в библиотеке шаблонов

Для IC-LoRA сообщества поместите редактирующий LoRA в `ComfyUI/models/loras/` и загрузите его с помощью загрузчика LoRA вместе с чекпойнтом LTX-2.3, затем запустите рабочий процесс, используя ваше видео в качестве входных данных и промпт, например:
    
    
    Remove subtitles, captions, and related text occlusions from the video, restoring a clean and natural underlying image.
    

* * *

### LTX-2.3 ID LoRA

Генерируйте персонализированные видео с синхронизированным аудио по текстовому промпту, референсному изображению и короткому аудиофрагменту. Использует ID-LoRA для адаптации внешнего вида и голоса человека в одной генеративной модели. ![Предпросмотр рабочего процесса LTX-2.3 ID LoRA](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_id_lora-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «LTX-2.3 ID-LoRA» в библиотеке шаблонов

## Референсное изображение: vintage_thinker.png

Референсное изображение для внешнего вида персонажа.

## Референсное аудио: ltx23_reference_audio.mp3

Аудиофрагмент для клонирования голоса и синхронизации губ.

#### Загрузки моделей

## Чекпойнт: ltx-2.3-22b-dev-fp8

Поместите в `ComfyUI/models/checkpoints/`

## LoRA: distilled 1.1

Поместите в `ComfyUI/models/loras/`

## LoRA: ID-LoRA TalkVid

Поместите в `ComfyUI/models/loras/`

## Текстовый энкодер: gemma 12B

Поместите в `ComfyUI/models/text_encoders/`

## Апскейлер: spatial x2

Поместите в `ComfyUI/models/latent_upscale_models/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── ltx-2.3-id-lora-talkvid-3k.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

## Советы по составлению промптов

При написании промптов для LTX-2.3 сосредоточьтесь на подробных, хронологических описаниях действий и сцен:

  1. **Основные действия** : описывайте события и действия по мере их развития во времени
  2. **Визуальные детали** : описывайте все визуальные детали, которые должны появиться в видео
  3. **Аудио** : описывайте звуки и диалоги, необходимые для сцены



## Ресурсы

  * [Модель на Hugging Face](https://huggingface.co/Lightricks/LTX-2.3)
  * [Репозиторий на GitHub](https://github.com/Lightricks/LTX-2)
  * [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo/)
  * [Модель IC-LoRA](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/ltx/ltx-2-3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/ltx/ltx-2-3)

[LTX-2.5](https://docs.comfy.org/ru/tutorials/video/ltx/ltx-2-5)[LTX-2.0](https://docs.comfy.org/ru/tutorials/video/ltx/ltx-2)
