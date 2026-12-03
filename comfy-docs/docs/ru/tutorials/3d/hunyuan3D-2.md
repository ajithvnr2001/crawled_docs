---
url: https://docs.comfy.org/ru/tutorials/3d/hunyuan3D-2/
title: Hunyuan3D 2.0 \u0438 2.1 \u0432 ComfyUI: \u0440\u0430\u0431\u043e\u0447\u0438\u0435 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u044b \u00ab\u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 3D-\u0441\u0435\u0442\u043a\u0443\u00bb - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:24.397108+00:00
---

# Hunyuan3D 2.0 и 2.1 в ComfyUI: рабочие процессы «изображение в 3D-сетку» - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/3d/hunyuan3D-2/

## На этой странице

Наверх

  * Введение в Hunyuan3D 2.0
  * Пример рабочего процесса ComfyUI Hunyuan3D-2mv
    * HY 3D 2.0 MV
    * 1\. Рабочий процесс
    * 2\. Ручная установка модели
    * 3\. Шаги запуска рабочего процесса
  * Рабочий процесс Hunyuan3D-2mv-turbo
    * HY 3D 2.0 MV Turbo
    * 1\. Рабочий процесс
    * 2\. Ручная установка модели
    * 3\. Запустить рабочий процесс
  * Рабочий процесс Hunyuan3D-2 для одного вида
    * HY 3D 2.0
    * 1\. Рабочий процесс
    * 2\. Ручная установка модели
    * 3\. Шаги запуска рабочего процесса
  * Рабочий процесс Hunyuan3D 2.1 для одного ракурса
    * HY 3D 2.1
    * 1\. Установить модель вручную
    * 2\. Запустить рабочий процесс
  * Ресурсы сообщества
  * Открытая серия моделей Hunyuan3D 2.0



3D

# Hunyuan3D 2.0 и 2.1 в ComfyUI: рабочие процессы «изображение в 3D-сетку»

Копировать страницуКопировать страницу

Создавайте 3D-сетки в ComfyUI по одному изображению или четырём согласованным видам с помощью открытых моделей Tencent Hunyuan3D 2.0, 2.1 и turbo.

Копировать страницуКопировать страницу

# Введение в Hunyuan3D 2.0

![Hunyuan 3D 2](https://raw.githubusercontent.com/Tencent/Hunyuan3D-2/main/assets/images/e2e-1.gif) ![Hunyuan 3D 2](https://raw.githubusercontent.com/Tencent/Hunyuan3D-2/main/assets/images/e2e-2.gif) [Hunyuan3D 2.0](https://github.com/Tencent/Hunyuan3D-2) представляет собой открытую модель генерации 3D-ассетов, выпущенную Tencent, способную создавать высокодетализированные 3D-модели с картами текстур высокого разрешения по тексту или изображению. Hunyuan3D 2.0 использует двухэтапный подход: сначала генерируется геометрическая модель без текстур, затем синтезируются карты текстур высокого разрешения. Это позволяет эффективно разделить сложность генерации формы и текстуры. Ниже приведены два ключевых компонента Hunyuan3D 2.0:

  1. **Модель генерации геометрии (Hunyuan3D-DiT)** : основана на архитектуре flow diffusion Transformer и генерирует геометрические модели без текстур, точно соответствующие входным условиям.
  2. **Модель генерации текстур (Hunyuan3D-Paint)** : объединяет геометрические условия и методы multi-view diffusion, чтобы добавить моделям текстуры высокого разрешения, и поддерживает PBR-материалы.

**Ключевые преимущества**

  * **Высокая точность генерации** : чёткие геометрические структуры, насыщенные цвета текстур, поддержка генерации PBR-материалов, почти реалистичные эффекты освещения.
  * **Разнообразные способы использования** : вызовы из кода, плагин для Blender, приложения Gradio и онлайн-демонстрация на официальном сайте, что подходит для разных задач пользователей.
  * **Лёгкость и совместимость** : модели Hunyuan3D-2mini требуется всего 5 ГБ видеопамяти, стандартной версии для генерации формы нужно 6 ГБ видеопамяти, а полный процесс (форма + текстура) требует всего 12 ГБ видеопамяти.

Недавно (18 марта 2025 года) в Hunyuan3D 2.0 также появилась модель генерации формы по нескольким видам (Hunyuan3D-2mv), которая поддерживает создание более детализированных геометрических структур по входным данным с разных ракурсов. В этот пример входят четыре рабочих процесса:

  * Использование Hunyuan3D-2mv с несколькими входными видами для генерации 3D-моделей
  * Использование Hunyuan3D-2mv-turbo с несколькими входными видами для генерации 3D-моделей
  * Использование Hunyuan3D-2 с одним входным видом для генерации 3D-моделей
  * Использование Hunyuan3D 2.1 с одним входным видом для генерации 3D-моделей



ComfyUI теперь нативно поддерживает Hunyuan3D-2mv, но пока не поддерживает генерацию текстур и материалов. Перед началом убедитесь, что вы обновились до последней версии [ComfyUI](https://github.com/Comfy-Org/ComfyUI).PNG-изображения с примерами рабочих процессов в этом руководстве содержат JSON рабочего процесса в своих метаданных:

  * Их можно перетащить напрямую в ComfyUI
  * Или использовать меню `Workflows` -> `Open (ctrl+o)`

Загрузится соответствующий рабочий процесс, и вам будет предложено скачать необходимые модели. Сгенерированные модели в формате `.glb` будут сохранены в папку `ComfyUI/output/mesh`.

## Пример рабочего процесса ComfyUI Hunyuan3D-2mv

В рабочем процессе Hunyuan3D-2mv мы используем изображения с нескольких ракурсов, чтобы сгенерировать 3D-модель. Обратите внимание, что несколько изображений ракурсов не обязательны: для генерации 3D-модели можно использовать только изображение ракурса `front`.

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

### HY 3D 2.0 MV

Генерируйте 3D-модели по нескольким ракурсам с помощью Hunyuan3D 2.0 MV. ![Превью рабочего процесса HY 3D 2.0 MV](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d_multiview_to_model-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс сразу в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «HY 3D 2.0 MV» в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## 3d_hunyuan3d_multiview_to_model_front_image.png

Узел `LoadImage` 56 · вид спереди

## 3d_hunyuan3d_multiview_to_model_left_image.png

Узел `LoadImage` 78 · вид слева

## 3d_hunyuan3d_multiview_to_model_back_image.png

Узел `LoadImage` 80 · вид сзади

## 3d_hunyuan3d_multiview_to_model_right_image.png

Узел `LoadImage` 87 · вид справа

### 1\. Рабочий процесс

Скачайте изображения ниже и перетащите их в ComfyUI, чтобы загрузить рабочий процесс. ![Рабочий процесс Hunyuan3D-2mv](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/hunyuan-3d-multiview-elf.webp) Скачайте изображения ниже, мы будем использовать их как входные изображения. ![входное изображение](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/front.png) ![входное изображение](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/left.png) ![входное изображение](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/back.png)

В этом примере входные изображения уже предварительно обработаны для удаления лишнего фона. В реальном использовании вы можете применять пользовательские узлы, например [ComfyUI_essentials](https://github.com/cubiq/ComfyUI_essentials), чтобы автоматически удалять лишний фон.

### 2\. Ручная установка модели

Скачайте модель ниже и сохраните её в соответствующую папку ComfyUI

  * hunyuan3d-dit-v2-mv: [model.fp16.safetensors](https://huggingface.co/tencent/Hunyuan3D-2mv/blob/main/hunyuan3d-dit-v2-mv/model.fp16.safetensors?download=true) \- после загрузки можно переименовать файл в `hunyuan3d-dit-v2-mv.safetensors`


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── hunyuan3d-dit-v2-mv.safetensors  // переименованный файл
    

### 3\. Шаги запуска рабочего процесса

![ComfyUI hunyuan3d_2mv](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/3d/hunyuan3d-2mv/hunyuan3d_2mv.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=17e6ac738f0e0133536bceb6e3ea1b56)

  1. Убедитесь, что Image Only Checkpoint Loader(img2vid model) загрузил нашу скачанную и переименованную модель `hunyuan3d-dit-v2-mv.safetensors`
  2. Загрузите соответствующие изображения ракурсов в каждый узел `Load Image`
  3. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс

Если вам нужно добавить больше ракурсов, загрузите другие изображения ракурсов в узел `Hunyuan3Dv2ConditioningMultiView` и убедитесь, что в узлы `Load Image` загружены соответствующие изображения ракурсов.

## Рабочий процесс Hunyuan3D-2mv-turbo

В рабочем процессе Hunyuan3D-2mv-turbo мы будем использовать модель Hunyuan3D-2mv-turbo для генерации 3D-моделей. Эта модель представляет собой версию Hunyuan3D-2mv с пошаговой дистилляцией, что позволяет быстрее генерировать 3D-модели. В этой версии рабочего процесса мы задаём `cfg` равным 1.0 и добавляем узел `flux guidance` для управления генерацией `distilled cfg`.

### HY 3D 2.0 MV Turbo

Генерировать 3D-модели по нескольким видам с помощью Hunyuan3D 2.0 MV Turbo. ![Предпросмотр рабочего процесса HY 3D 2.0 MV Turbo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d_multiview_to_model_turbo-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс сразу в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “HY 3D 2.0 MV Turbo” в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## 3d_hunyuan3d_multiview_to_model_turbo_front_view.png

узел `LoadImage` 56 · вид спереди

## 3d_hunyuan3d_multiview_to_model_turbo_back_view.png

узел `LoadImage` 82 · вид сзади

## 3d_hunyuan3d_multiview_to_model_turbo_left_view.png

узел `LoadImage` 85 · вид слева

## 3d_hunyuan3d_multiview_to_model_turbo_right_view.png

узел `LoadImage` 87 · вид справа

### 1\. Рабочий процесс

Скачайте изображения ниже и перетащите их в ComfyUI, чтобы загрузить рабочий процесс. ![Рабочий процесс Hunyuan3D-2mv-turbo](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_turbo/hunyuan-3d-turbo.webp) Скачайте изображения ниже: мы будем использовать их как входные изображения. ![входное изображение](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_turbo/front.png) ![входное изображение](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_turbo/right.png)

### 2\. Ручная установка модели

Скачайте модель ниже и сохраните её в соответствующую папку ComfyUI

  * hunyuan3d-dit-v2-mv-turbo: [model.fp16.safetensors](https://huggingface.co/tencent/Hunyuan3D-2mv/blob/main/hunyuan3d-dit-v2-mv-turbo/model.fp16.safetensors?download=true) \- после загрузки вы можете переименовать его в `hunyuan3d-dit-v2-mv-turbo.safetensors`


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── hunyuan3d-dit-v2-mv-turbo.safetensors  // переименованный файл
    

### 3\. Запустить рабочий процесс

![ComfyUI hunyuan3d_2mv_turbo](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/3d/hunyuan3d-2mv/hunyuan3d_2mv_turbo.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=33bb861fd695fd4b10a53345f004d2cc)

  1. Убедитесь, что узел `Image Only Checkpoint Loader(img2vid model)` загрузил нашу переименованную модель `hunyuan3d-dit-v2-mv-turbo.safetensors`
  2. Загрузите соответствующие изображения видов в каждый из узлов `Load Image`
  3. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



## Рабочий процесс Hunyuan3D-2 для одного вида

В рабочем процессе Hunyuan3D-2 мы используем модель Hunyuan3D-2 для генерации 3D-моделей. Эта модель не является моделью с несколькими видами. В этом рабочем процессе мы используем узел `Hunyuan3Dv2Conditioning` вместо узла `Hunyuan3Dv2ConditioningMultiView`.

### HY 3D 2.0

Генерируйте 3D-модели из одиночных изображений с помощью Hunyuan3D 2.0. ![Предпросмотр рабочего процесса HY 3D 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d_image_to_model-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс мгновенно в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «HY 3D 2.0» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## 3d_hunyuan3d_image_to_model_input_image.png

Узел `LoadImage` 56 · `3d_hunyuan3d_image_to_model_input_image.png`

### 1\. Рабочий процесс

Скачайте изображение ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс. ![Hunyuan3D-2 workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d-non-multiview-train.webp) Скачайте изображение ниже: мы будем использовать его как входное изображение. ![ComfyUI Hunyuan 3D 2 workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan_3d_v2_non_multiview_train.png)

### 2\. Ручная установка модели

Скачайте модель ниже и сохраните её в соответствующую папку ComfyUI

  * hunyuan3d-dit-v2-0: [model.fp16.safetensors](https://huggingface.co/tencent/Hunyuan3D-2/blob/main/hunyuan3d-dit-v2-0/model.fp16.safetensors?download=true) \- после загрузки вы можете переименовать его в `hunyuan3d-dit-v2.safetensors`


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── hunyuan3d-dit-v2.safetensors  // переименованный файл
    

### 3\. Шаги запуска рабочего процесса

![ComfyUI hunyuan3d_2](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/3d/hunyuan3d-2mv/hunyuan3d_2_non_multiview.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=33c158fcfb133560674aa56bfdb5087d)

  1. Убедитесь, что узел `Image Only Checkpoint Loader(img2vid model)` загрузил наш переименованный файл модели `hunyuan3d-dit-v2.safetensors`
  2. Загрузите изображение в узле `Load Image`
  3. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



## Рабочий процесс Hunyuan3D 2.1 для одного ракурса

Hunyuan3D 2.1 представляет собой обновлённую модель формы от Tencent, выпущенную в июне 2025 года. Она улучшает качество геометрии Hunyuan3D 2.0, а чекпойнт для ComfyUI объединяет весь конвейер формы в один файл, поэтому в этом рабочем процессе достаточно скачать одну модель вместо отдельных файлов DiT и VAE. Как и другие рабочие процессы на этой странице, он выдаёт сетку без текстур.

### HY 3D 2.1

Генерируйте 3D-сетку из одного изображения с помощью Hunyuan3D 2.1. ![ПРЕДПРОСМОТР рабочего процесса HY 3D 2.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d-v2.1-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс сразу в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «HY 3D 2.1» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## 3d_hunyuan3d-v2.1_input_image.png

Узел `LoadImage` 2 · `3d_hunyuan3d-v2.1_input_image.png`

### 1\. Установить модель вручную

Скачайте чекпойнт ниже и сохраните его в папку `checkpoints`:

## hunyuan_3d_v2.1.safetensors

Поместите в `ComfyUI/models/checkpoints/`
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 checkpoints/
    │       └── hunyuan_3d_v2.1.safetensors
    

Размер файла составляет около 7.4 ГБ.

### 2\. Запустить рабочий процесс

  1. Убедитесь, что узел `Image Only Checkpoint Loader(img2vid model)` загрузил `hunyuan_3d_v2.1.safetensors`
  2. Загрузите референсное изображение в узел `Load Image`
  3. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс

Сгенерированная сетка `.glb` сохраняется в `ComfyUI/output/mesh/`.

## Ресурсы сообщества

Ниже приведены ресурсы сообщества ComfyUI, связанные с Hunyuan3D-2:

  * [ComfyUI-Hunyuan3DWrapper](https://github.com/kijai/ComfyUI-Hunyuan3DWrapper)
  * [Kijai/Hunyuan3D-2_safetensors](https://huggingface.co/Kijai/Hunyuan3D-2_safetensors/tree/main)
  * [ComfyUI-3D-Pack](https://github.com/MrForExample/ComfyUI-3D-Pack)



## Открытая серия моделей Hunyuan3D 2.0

В настоящее время Hunyuan3D 2.0 открыла исходный код нескольких моделей, охватывающих полный процесс 3D-генерации. Подробнее можно узнать на странице [Hunyuan3D-2](https://github.com/Tencent/Hunyuan3D-2). **Серия Hunyuan3D-2mini**

Модель| Описание| Дата| Параметры| Huggingface  
---|---|---|---|---  
Hunyuan3D-DiT-v2-mini| Мини-модель преобразования изображения в форму| 2025-03-18| 0.6B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2mini/tree/main/hunyuan3d-dit-v2-mini)  
  
**Серия Hunyuan3D-2mv**

Модель| Описание| Дата| Параметры| Huggingface  
---|---|---|---|---  
Hunyuan3D-DiT-v2-mv-Fast| Версия с дистилляцией направления, вдвое сокращает время вывода DIT| 2025-03-18| 1.1B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2mv/tree/main/hunyuan3d-dit-v2-mv-fast)  
Hunyuan3D-DiT-v2-mv| Модель преобразования многоракурсного изображения в форму, подходит для 3D-создания, требующего нескольких углов для понимания сцены| 2025-03-18| 1.1B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2mv/tree/main/hunyuan3d-dit-v2-mv)  
  
**Серия Hunyuan3D-2**

Модель| Описание| Дата| Параметры| Huggingface  
---|---|---|---|---  
Hunyuan3D-DiT-v2-0-Fast| Модель с дистилляцией направления| 2025-02-03| 1.1B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-dit-v2-0-fast)  
Hunyuan3D-DiT-v2-0| Модель преобразования изображения в форму| 2025-01-21| 1.1B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-dit-v2-0)  
Hunyuan3D-Paint-v2-0| Модель генерации текстуры| 2025-01-21| 1.3B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-paint-v2-0)  
Hunyuan3D-Delight-v2-0| Модель удаления освещения с изображения| 2025-01-21| 1.3B| [Перейти](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-delight-v2-0)  
  
Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/3d/hunyuan3D-2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/3d/hunyuan3D-2)

[TripoSplat](https://docs.comfy.org/ru/tutorials/3d/triposplat)[Gemma 4](https://docs.comfy.org/ru/tutorials/llm/gemma4/gemma4)
