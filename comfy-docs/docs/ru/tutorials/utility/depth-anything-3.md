---
url: https://docs.comfy.org/ru/tutorials/utility/depth-anything-3/
title: Depth Anything 3 \u0432 ComfyUI: \u0433\u043b\u0443\u0431\u0438\u043d\u0430, \u043f\u043e\u0437\u0430 \u0438 3D-\u0440\u0435\u043a\u043e\u043d\u0441\u0442\u0440\u0443\u043a\u0446\u0438\u044f - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:42.207851+00:00
---

# Depth Anything 3 в ComfyUI: глубина, поза и 3D-реконструкция - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/depth-anything-3/

## На этой странице

Наверх

  * Введение в ComfyUI Depth Anything 3
  * Установка моделей
  * Примеры рабочих процессов
    * Depth Anything 3: оценка глубины изображения
    * Как запустить
    * Depth Anything 3: оценка глубины видео
    * Как запустить
  * Варианты модели
  * Ресурсы сообщества



Глубина и 3D

# Depth Anything 3 в ComfyUI: глубина, поза и 3D-реконструкция

Копировать страницуКопировать страницу

Запустите Depth Anything 3 в ComfyUI для оценки глубины, восстановления позы камеры и 3D-реконструкции по изображениям и видео.

Копировать страницуКопировать страницу

# Введение в ComfyUI Depth Anything 3

[Depth Anything 3 (DA3)](https://github.com/ByteDance-Seed/Depth-Anything-3) от ByteDance Seed: это визуальный трансформер, который восстанавливает пространственно согласованную геометрию из произвольных визуальных входов, с известными позами камеры или без них. Единый обычный DINO-энкодер и унифицированное представление depth-ray позволяют одному семейству моделей охватывать монокулярную глубину, многовидовую глубину, оценку позы камеры и 3D-реконструкцию. Ключевые возможности:

  * **Единая монокулярная и многовидовая глубина** : оценка глубины по одному изображению или нескольким видам
  * **Оценка позы камеры** : восстановление положений камеры по неупорядоченным наборам изображений
  * **3D-реконструкция** по многовидовым входам
  * **Оценка глубины видео** : последовательности глубины по кадрам для видеовходов
  * **Несколько вариантов модели** : Small, Base, Mono/Metric Large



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

ComfyUI теперь нативно поддерживает узлы Depth Anything 3. Перед началом работы убедитесь, что вы обновились до последней версии [ComfyUI](https://github.com/Comfy-Org/ComfyUI).

## Установка моделей

Скачайте чекпойнт Depth Anything 3 и сохраните его в соответствующую папку ComfyUI:

  * **Small** ([depth_anything_3_small.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_small.safetensors)): лёгкий вариант с быстрым выводом
  * **Base** ([depth_anything_3_base.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_base.safetensors)): сбалансированная производительность
  * **Mono-Large** ([depth_anything_3_mono_large.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_mono_large.safetensors)): лучший для монокулярной глубины, включает определение неба
  * **Metric-Large** ([depth_anything_3_metric_large.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_metric_large.safetensors)): глубина в метрическом масштабе, включает определение неба


    
    
    ComfyUI/
    ├── models/
    │   ├── geometry_estimation/
    │   │   ├── depth_anything_3_small.safetensors
    │   │   ├── depth_anything_3_base.safetensors
    │   │   ├── depth_anything_3_mono_large.safetensors
    │   │   └── depth_anything_3_metric_large.safetensors
    

## Примеры рабочих процессов

### Depth Anything 3: оценка глубины изображения

Загрузите одно изображение и сгенерируйте карту глубины с помощью Depth Anything 3. Просмотрите сравнение оригинала и результата глубины рядом друг с другом. ![Превью рабочего процесса оценки глубины изображения Depth Anything 3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_depth_anything3_image_depth_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите “Depth Anything 3: Image Depth Estimation” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## retro_futuristic_home.png

Узел `LoadImage` 85 · `retro_futuristic_home.png`

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/retro_futuristic_home.png)

### Как запустить

  1. **LoadImage** : загрузите входное изображение
  2. **LoadDA3Model** : выберите вариант Depth Anything 3
  3. **Run** : нажмите Queue или используйте `Cmd+Enter`
  4. Рабочий процесс выдаёт карту глубины и сравнение рядом друг с другом



## Узнать о подграфах

В этом рабочем процессе используются узлы подграфа для модульной обработки. Ознакомьтесь с документацией по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

### Depth Anything 3: оценка глубины видео

Загрузите видео, чтобы получить последовательность карт глубины для каждого кадра. Внутри подграфа **GetVideoComponents** разбивает входное видео на кадры, **LoadDA3Model** загружает модель, а **SetVideoComponents** собирает кадры глубины обратно в видео. ![Превью рабочего процесса оценки глубины видео Depth Anything 3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_depth_anything3_video_depth_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите “Depth Anything 3: Video Depth Estimation” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadVideo`:

## empty_room_assembly.mp4

Узел `LoadVideo` 87 · `empty_room_assembly.mp4`

### Как запустить

  1. **LoadVideo** : загрузите входное видео
  2. **Выбрать модель** : выберите один из вариантов: **Small** , **Base** , **Mono-Large** или **Metric-Large**
  3. **Run** : нажмите Queue или используйте `Cmd+Enter`
  4. Рабочий процесс выдаёт видео с картами глубины для каждого кадра



## Узнать о подграфах

В этом рабочем процессе используются узлы подграфа для модульной обработки. Ознакомьтесь с документацией по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

## Варианты модели

Вариант| head_type| has_sky| has_confidence| camera_decoder| Лучше всего подходит для  
---|---|---|---|---|---  
**Small**|  dualdpt| ❌| ✅| ✅| Быстрый вывод, мобильные и периферийные устройства  
**Base**|  dualdpt| ❌| ✅| ✅| Сбалансированная производительность  
**Mono-Large**|  dpt| ✅| ❌| ❌| Монокулярная глубина с детекцией неба  
**Metric-Large**|  dpt| ✅| ❌| ❌| Физическая метрическая глубина в метрах  
  
  * **Small** и **Base** используют тип головы `dualdpt` с оценкой уверенности и поддержкой декодера камеры для многовидовых задач.
  * **Mono-Large** и **Metric-Large** используют тип головы `dpt` с детекцией неба. Metric-Large выдаёт исходную глубину в метрах.



## Ресурсы сообщества

  * [Depth Anything 3 на GitHub (ByteDance-Seed)](https://github.com/ByteDance-Seed/Depth-Anything-3): научная статья и код
  * [Comfy-Org/Depth-Anything-3](https://huggingface.co/Comfy-Org/Depth-Anything-3): официальные веса модели для ComfyUI



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/depth-anything-3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/depth-anything-3)

[Marigold V2](https://docs.comfy.org/ru/tutorials/utility/marigold-v2)[MoGe](https://docs.comfy.org/ru/tutorials/utility/moge)
