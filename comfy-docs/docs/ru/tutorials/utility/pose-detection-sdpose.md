---
url: https://docs.comfy.org/ru/tutorials/utility/pose-detection-sdpose/
title: SDPose: \u0434\u0435\u0442\u0435\u043a\u0446\u0438\u044f \u043f\u043e\u0437 \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:42.755335+00:00
---

# SDPose: детекция поз в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/pose-detection-sdpose/

## На этой странице

Наверх

  * Ключевые преимущества
  * Рабочие процессы SDPose
    * 1\. Загрузка рабочих процессов
    * SDPose: детекция нескольких людей на изображении
    * SDPose: детекция нескольких людей на видео
    * SDPose-OOD: изображение в карту позы
    * SDPose-OOD: видео в карту позы
    * 2\. Загрузка моделей
    * 3\. Использование рабочих процессов
    * Несколько людей (изображение)
    * Несколько людей (видео)
    * OOD: изображение в позу
    * OOD: видео в карту позы
  * Дополнительные примечания



Поза и детекция

# SDPose: детекция поз в ComfyUI

Копировать страницуКопировать страницу

Извлечение ключевых точек и карт поз всего тела из изображений и видео с SDPose в ComfyUI плюс RT-DETRv4 для детекции нескольких людей и вне домена.

Копировать страницуКопировать страницу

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

SDPose это модель детекции позы всего тела, которая извлекает ключевые точки человека из изображений и видео. В сочетании с детектором объектов RT-DETRv4 она поддерживает детекцию нескольких людей и оценку позы вне домена (OOD), что делает её универсальным инструментом для анимационных пайплайнов, генерации по позе и рабочих процессов отслеживания движения. SDPose + RT-DETRv4 поддерживаются в ComfyUI нативно (PR [#12748](https://github.com/Comfy-Org/ComfyUI/pull/12748)). Веса модели доступны на Hugging Face. [Модель SDPose на Hugging Face](https://huggingface.co/Comfy-Org/SDPose) | [Статья RT-DETRv4 (arXiv)](https://arxiv.org/abs/2510.25257) | [Статья SDPose (arXiv)](https://arxiv.org/abs/2509.24980)

### Ключевые преимущества

  * **Ключевые точки всего тела** : детектирует ключевые точки тела, кистей, лица и стоп в единой модели
  * **Поддержка нескольких людей** : детектирует и размечает нескольких человек на одном изображении или видео
  * **Настраиваемые выходы** : выберите, какие части тела визуализировать (тело, кисти, лицо, стопы), и управляйте толщиной линий скелета и размером шрифта
  * **Детекция границ (Bounding Box)** : включает детекцию объектов с настраиваемыми порогами и выбором классов
  * **Поддержка изображений и видео** : отдельные рабочие процессы для одиночных изображений, видео и оценки позы OOD



> **Ограничения:** точность детекции зависит от разрешения изображения и видимости объекта. Сильно перекрытые или очень маленькие объекты могут дать меньше ключевых точек.

## Рабочие процессы SDPose

Доступно четыре рабочих процесса в зависимости от задачи:

Рабочий процесс| Вход| Выход| Задача  
---|---|---|---  
Несколько людей (изображение)| Одно изображение| Карта позы + BBoxes| Фотографии с несколькими людьми  
Несколько людей (видео)| Видео| Карта позы по кадрам + BBoxes| Отслеживание поз на видео  
OOD: изображение в позу| Одно изображение| Карта позы| Перенос стиля / изображение в позу  
OOD: видео в карту позы| Видео| Карта позы по кадрам| Анимация «видео в позу»  
  
### 1\. Загрузка рабочих процессов

Обновите ComfyUI до последней версии, затем откройте `Workflow` -> `Browse Templates` и найдите рабочие процессы SDPose в категории Utility.

### SDPose: детекция нескольких людей на изображении

Загрузите изображение, чтобы определить позы людей. Поддерживается детекция как одного человека, так и нескольких в одной сцене. ![Предпросмотр рабочего процесса обнаружения нескольких людей на изображении SDPose](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_multi_person-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «SDPose: Image Multi-Person Detection» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## group_photo.png

`LoadImage` node 679 · `group_photo.png`

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/group_photo.png)

### SDPose: детекция нескольких людей на видео

Загрузите видео, чтобы определить позы людей. Поддерживается детекция как одного человека, так и нескольких в одной сцене. ![Предпросмотр рабочего процесса обнаружения нескольких людей на видео SDPose](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_multi_person_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «SDPose: Video Multi-Person Detection» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadVideo`:

## man_playing_violin.mp4

`LoadVideo` node 694 · `man_playing_violin.mp4`

### SDPose-OOD: изображение в карту позы

Загрузите изображение, чтобы извлечь ключевые точки позы и построить соответствующую карту позы моделью SDPose-OOD. ![Предпросмотр рабочего процесса SDPose-OOD: изображение в карту поз](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_ood_image_to_pose-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «SDPose-OOD: Image to Pose Map» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## dancer.png

`LoadImage` node 667 · `dancer.png`

**Пример результата**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/dancer.png)![Пример результата SDPose-OOD: изображение в карту поз](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_sdpose_ood_image_to_pose.png)

### SDPose-OOD: видео в карту позы

Загрузите видео, чтобы извлечь ключевые точки позы и построить карту позы. Рабочий процесс поддерживает детекцию нескольких людей и использует улучшенную модель SDPose для точного извлечения признаков всего тела. ![Предпросмотр рабочего процесса SDPose-OOD: видео в карту поз](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_ood_video_to_pose_map-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «SDPose-OOD: Video to Pose Map» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadVideo`:

## man_in_the_rain.mp4

`LoadVideo` node 679 · `man_in_the_rain.mp4`

**Пример результата**

### 2\. Загрузка моделей

Чекпойнты моделей SDPose и RT-DETRv4 размещены в [репозитории моделей Comfy-Org SDPose](https://huggingface.co/Comfy-Org/SDPose). **checkpoints** (модель SDPose):

  * [sdpose_wholebody_fp16.safetensors](https://huggingface.co/Comfy-Org/SDPose/blob/main/checkpoints/sdpose_wholebody_fp16.safetensors)

**diffusion_models** (детектор RT-DETRv4):

  * [rt_detr_v4-x-hgnet_fp16.safetensors](https://huggingface.co/Comfy-Org/SDPose/blob/main/diffusion_models/rt_detr_v4-x-hgnet_fp16.safetensors) (рекомендуется)
  * [rt_detr_v4-x-hgnet_fp32.safetensors](https://huggingface.co/Comfy-Org/SDPose/blob/main/diffusion_models/rt_detr_v4-x-hgnet_fp32.safetensors) (полная точность, больше по размеру)

Разместите их в следующей структуре каталогов:
    
    
    📂 ComfyUI/
    └── 📂 models/
        ├── 📂 checkpoints/
        │   └── sdpose_wholebody_fp16.safetensors
        └── 📂 diffusion_models/
            ├── rt_detr_v4-x-hgnet_fp16.safetensors
            └── rt_detr_v4-x-hgnet_fp32.safetensors
    

### 3\. Использование рабочих процессов

#### Несколько людей (изображение)

  * **Вход** : загрузите изображение через узел `Load Image`. Используйте изображение с одним или несколькими людьми (пример: `group_photo.png`).
  * **Детекция** : подграф `Image to Pose Map (SDPose Multi-Person)` обрабатывает изображение и выдаёт: 
    * **IMAGE** : визуализация скелета позы поверх изображения
    * **keypoints** : исходные данные ключевых точек всего тела
    * **bboxes** : координаты ограничивающих рамок
  * **Параметры отрисовки** : выберите, какие части тела рисовать: 
    * `draw_body`, `draw_hands`, `draw_face`, `draw_feet`: включают и выключают отображение
    * `stick_width`, `face_point_size`: настраивают визуальный стиль
    * `score_threshold`: минимальная уверенность для отображения ключевых точек
  * **Параметры детекции** : 
    * `resize_type.longer_size`: масштабирует длинную сторону перед детекцией
    * `max_detections`: максимальное число людей для детекции
    * `detect_threshold`: порог уверенности детекции
    * `detect_class`: класс объекта для детекции (по умолчанию: person)



#### Несколько людей (видео)

То же, что и рабочий процесс для изображений, но кадры видео обрабатываются последовательно. Используйте `Load Video` для ввода видеофайла и `Save Video` для экспорта результата.

#### OOD: изображение в позу

Модель SDPose строит чистую карту позы по изображению без визуализации ограничивающих рамок. Это удобно для переноса стиля, когда нужно извлечь скелет позы из одного изображения и применить его к другому.

#### OOD: видео в карту позы

Создаёт карты позы по кадрам видео. Результат — видеофайл, в каждом кадре которого содержится извлечённый скелет позы; он подходит для последующей анимации и рабочих процессов ControlNet.

## Подробнее о подграфах

В этих рабочих процессах используются узлы подграфов для модульной обработки. В документации по подграфам описано, как настраивать и расширять рабочие процессы.

## Дополнительные примечания

  * **Каталог моделей** : чекпойнт SDPose размещается в `models/checkpoints/`, а детектор RT-DETRv4 — в `models/diffusion_models/`
  * **Пример входного изображения** : файл `group_photo.png` доступен в каталоге `input/` шаблона рабочего процесса для тестирования
  * **Выход ключевых точек** : тип POSE_KEYPOINT можно подключить к последующим узлам, которые принимают данные о позе для условной генерации
  * **Требуется обновление** : поддержка SDPose + RT-DETRv4 доступна в недавних версиях ComfyUI. Убедитесь, что ваш ComfyUI обновлён.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/pose-detection-sdpose.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/pose-detection-sdpose)

[Детекция лиц MediaPipe](https://docs.comfy.org/ru/tutorials/utility/face-detection/mediapipe)[Marigold V2](https://docs.comfy.org/ru/tutorials/utility/marigold-v2)
