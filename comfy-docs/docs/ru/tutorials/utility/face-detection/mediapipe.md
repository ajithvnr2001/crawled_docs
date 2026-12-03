---
url: https://docs.comfy.org/ru/tutorials/utility/face-detection/mediapipe/
title: MediaPipe: \u0434\u0435\u0442\u0435\u043a\u0446\u0438\u044f \u043b\u0438\u0446 \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:42.143227+00:00
---

# MediaPipe: детекция лиц в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/face-detection/mediapipe/

## На этой странице

Наверх

  * Ключевые возможности
  * Рабочий процесс детекции лиц MediaPipe
    * Mediapipe: детекция лиц на изображении
    * 1\. Скачать рабочий процесс
    * 2\. Скачать модель
    * 3\. Использовать рабочий процесс
    * 4\. Запустить рабочий процесс
  * Ресурсы сообщества



Обнаружение лиц

# MediaPipe: детекция лиц в ComfyUI

Копировать страницуКопировать страницу

Узнайте, как использовать MediaPipe Face Detection в ComfyUI для детекции лиц и извлечения ключевых точек, ограничивающих рамок и масок областей на изображениях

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

[MediaPipe](https://github.com/google-ai-edge/mediapipe) представляет собой открытое решение Google для машинного обучения в задачах восприятия в реальном времени. В ComfyUI MediaPipe Face Detection обеспечивает детекцию **BlazeFace** , оценку ключевых точек **FaceMesh v2** и blendshapes **ARKit-52** в едином рабочем процессе. MediaPipe Face Detection поддерживается в ComfyUI нативно (PR [#14009](https://github.com/Comfy-Org/ComfyUI/pull/14009)), а веса модели доступны по [лицензии Apache 2.0](https://github.com/google-ai-edge/mediapipe/blob/master/LICENSE). [MediaPipe GitHub](https://github.com/google-ai-edge/mediapipe) | [Репозиторий моделей Comfy-Org](https://huggingface.co/Comfy-Org/mediapipe)

### Ключевые возможности

  * **Быстрая детекция лиц** : детектор на основе BlazeFace с вариантами малого (~2 м) и полного (~5 м) диапазона
  * **478 точек лица** : плотные ключевые точки FaceMesh v2 для каждого обнаруженного лица
  * **Blendshapes ARKit-52** : коэффициенты мимики в реальном времени
  * **Маски областей лица** : маски для овала лица, губ, глаз и радужки
  * **Ограничивающие рамки лиц** : выходы совместимы с `DrawBBoxes` для визуализации рамок



> **Область применения:** только детекция лиц: BlazeFace + FaceMesh v2 + blendshapes ARKit. Здесь не рассматриваются детекция рук, позы и holistic-детекция.

## Рабочий процесс детекции лиц MediaPipe

### Mediapipe: детекция лиц на изображении

Загрузите изображение и определите до 6 лицевых ориентиров на каждое лицо. Это обеспечивает сверхбыструю детекцию нескольких лиц. ![Превью рабочего процесса детекции лиц Mediapipe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_face_detection_mediapipe-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Mediapipe: Image Face Detection» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## soft_neon_girl.png

Узел `LoadImage` 5 · `soft_neon_girl.png`

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/soft_neon_girl.png)

### 1\. Скачать рабочий процесс

Обновите ComfyUI до последней версии, затем перейдите в `Workflow` → `Browse Templates` и найдите «Mediapipe: Image Face Detection» в категории Utility.

### 2\. Скачать модель

Модель MediaPipe Face Detection размещена в [репозитории моделей Comfy-Org MediaPipe](https://huggingface.co/Comfy-Org/mediapipe).

  * [mediapipe_face_fp32.safetensors](https://huggingface.co/Comfy-Org/mediapipe/blob/main/detection/mediapipe_face_fp32.safetensors)

Поместите её в следующую структуру каталогов:
    
    
    📂 ComfyUI/
    └── 📂 models/
        └── 📂 detection/
            └── mediapipe_face_fp32.safetensors
    

### 3\. Использовать рабочий процесс

Этот рабочий процесс использует узел **подграфа** , который управляет детекцией лиц, визуализацией и генерацией маски. Подграф предоставляет следующие элементы управления:

## Подробнее о подграфе

В этом рабочем процессе узлы подграфа используются для модульной обработки. Ознакомьтесь с документацией по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

**Входы подграфа:**

Вход| Описание  
---|---  
**image**|  Пакет входных изображений для анализа  
**face_landmarker**|  Необязательно. Оставьте пусто, чтобы использовать встроенный загрузчик модели. Подключите внешний выход `FACE_DETECTION_MODEL`, чтобы переопределить его  
  
**Параметры подграфа:**

Параметр| По умолчанию| Описание  
---|---|---  
**model_name**| `mediapipe_face_fp32.safetensors`| Чекпойнт в `ComfyUI/models/detection/`. Если он отсутствует, скачайте модель выше  
**detector_variant**| `short`| **short** : настроен на близкие/крупные лица (диапазон ~2 м). **full** : охватывает меньшие/более далёкие лица (~5 м), работает медленнее. **both** : запускает оба детектора и оставляет тот результат, где найдено больше лиц на кадр (затраты ~2×)  
**num_faces**| `1`| Максимальное число лиц, возвращаемых на кадр. `0` = без ограничения (вернуть все обнаруженные). Диапазон: 0–16  
**custom_face_oval**| `false`| Включать область контура лица в выходную маску  
**custom_lips**| `false`| Включать губы в маску (объединение с другими включёнными областями)  
**custom_left_eye**| `false`| Включать область левого глаза в маску  
**custom_right_eye**| `false`| Включать область правого глаза в маску  
**custom_irises**| `false`| Включать области радужки в маску  
  
Переключатели маски внутренне используют пользовательский режим: заполняются только отмеченные области; если включено несколько областей, они **объединяются** в одну маску на кадр. **Выходы подграфа:**

Выход| Тип| Описание  
---|---|---  
**face_landmarks**| `FACE_LANDMARKS`| Лица по кадрам с 478 2D/3D ориентирами, blendshapes ARKit-52 и данными топологии сетки. Передаётся в узлы визуализации и маски  
**bboxes**| `BOUNDING_BOX`| Ограничивающие рамки лиц: совместимы с узлом `DrawBBoxes`  
**mask**| `MASK`| Бинарная маска из включённых переключателей областей  
  
### 4\. Запустить рабочий процесс

  1. Убедитесь, что файл модели находится в `ComfyUI/models/detection/`
  2. Загрузите изображение в узле `Load Image`
  3. Настройте параметры детекции по необходимости
  4. Нажмите `Queue` или используйте `Ctrl(Cmd) + Enter` для запуска
  5. Рабочий процесс выводит перекрытие сетки, ограничивающие рамки и предпросмотр маски



## Ресурсы сообщества

  * [MediaPipe GitHub](https://github.com/google-ai-edge/mediapipe): исходный фреймворк MediaPipe
  * [Comfy-Org/mediapipe](https://huggingface.co/Comfy-Org/mediapipe): официальные веса моделей ComfyUI
  * [ComfyUI Subgraph Guide](https://docs.comfy.org/interface/features/subgraph): как работают подграфы



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/face-detection/mediapipe.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/face-detection/mediapipe)

[SAM 3D Body](https://docs.comfy.org/ru/tutorials/utility/sam3d-body)[Детекция поз SDPose](https://docs.comfy.org/ru/tutorials/utility/pose-detection-sdpose)
