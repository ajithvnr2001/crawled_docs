---
url: https://docs.comfy.org/ru/tutorials/flux/flux-1-kontext-dev/
title: FLUX.1 Kontext Dev \u0432 ComfyUI: \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043b\u043e\u043a\u0430\u043b\u044c\u043d\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:26.684144+00:00
---

# FLUX.1 Kontext Dev в ComfyUI: редактирование изображений локально - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux-1-kontext-dev/

## На этой странице

Наверх

  * О FLUX.1 Kontext Dev
    * Информация о версии
  * Загрузка модели
  * Рабочий процесс FLUX.1 Kontext Dev
    * Редактирование изображений с FLUX Kontext Dev
    * 1\. Скачивание рабочего процесса и входного изображения
    * 2\. Выполните рабочий процесс по шагам
  * Приёмы составления промптов для FLUX Kontext
    * 1\. Базовые изменения
    * 2\. Перенос стиля
    * 3\. Согласованность персонажа
    * 4\. Редактирование текста
  * Решение частых проблем
    * Персонаж меняется слишком сильно
    * Смещается положение в композиции
    * Неточное применение стиля
  * Основные принципы
  * Шаблоны лучших практик



FLUX

# FLUX.1 Kontext Dev в ComfyUI: редактирование изображений локально

Копировать страницуКопировать страницу

Редактируйте изображения локально в ComfyUI с FLUX.1 Kontext Dev, 12B-моделью Black Forest Labs: правки с сохранением персонажа и итеративная доработка.

Копировать страницуКопировать страницу

## О FLUX.1 Kontext Dev

FLUX.1 Kontext — прорывная мультимодальная модель редактирования изображений от Black Forest Labs, которая поддерживает одновременный ввод текста и изображений, интеллектуально понимает контекст изображения и выполняет точное редактирование. Её версия для разработчиков представляет собой открытую диффузионную модель на архитектуре трансформера с 12 миллиардами параметров, отличающуюся превосходным пониманием контекста и сохранением согласованности персонажей: ключевые элементы, такие как черты персонажа и композиция кадра, остаются стабильными даже после множества итеративных правок. Она обладает теми же ключевыми возможностями, что и вся линейка FLUX.1 Kontext:

  * Согласованность персонажей: сохраняет уникальные элементы изображений в разных сценах и окружениях, например референсных персонажей или объекты на изображении.
  * Редактирование: вносит точечные изменения в конкретные элементы изображения, не затрагивая остальные части.
  * Референс стиля: создаёт новые сцены, сохраняя уникальный стиль референсного изображения в соответствии с текстовыми промптами.
  * Интерактивная скорость: минимальная задержка при генерации и редактировании изображений.

Ранее выпущенная API-версия обеспечивает максимальную точность и скорость, а FLUX.1 Kontext [Dev] работает полностью на локальных машинах, давая непревзойдённую гибкость разработчикам, исследователям и продвинутым пользователям, которые хотят экспериментировать.

### Информация о версии

  * **[FLUX.1 Kontext [pro]** : коммерческая версия, ориентированная на быстрое итеративное редактирование
  * **FLUX.1 Kontext [max]** : экспериментальная версия с более точным следованием промпту
  * **FLUX.1 Kontext [dev]** : открытая версия (используется в этом руководстве), 12 млрд параметров, в основном для исследований

Сейчас в ComfyUI можно использовать все эти версии: [версии Pro и Max](https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-1-kontext) вызываются через Партнёрские узлы, а для открытой версии Dev смотрите инструкции в этом руководстве.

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

## Загрузка модели

Чтобы успешно запустить рабочие процессы из этого руководства, сначала скачайте перечисленные файлы моделей. Ссылки на загрузку можно взять и из самих рабочих процессов: информация о файлах моделей уже записана в них. **Модель диффузии**

  * [flux1-dev-kontext_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/flux1-kontext-dev_ComfyUI/blob/main/split_files/diffusion_models/flux1-dev-kontext_fp8_scaled.safetensors)



Если хотите использовать оригинальные веса, возьмите их в соответствующем репозитории Black Forest Labs.

**VAE**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/blob/main/split_files/vae/ae.safetensors)

**Текстовый энкодер**

  * [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors)
  * [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors) или [t5xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn_scaled.safetensors)

Куда сохранить модели
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── flux1-dev-kontext_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── ae.safetensor
    │   └── 📂 text_encoders/
    │       ├── clip_l.safetensors
    │       └── t5xxl_fp16.safetensors or t5xxl_fp8_e4m3fn_scaled.safetensors
    

## Рабочий процесс FLUX.1 Kontext Dev

### Редактирование изображений с FLUX Kontext Dev

Умное редактирование изображений, которое сохраняет персонажей неизменными, позволяет править отдельные части, не затрагивая остальные, и сохраняет исходные стили. ![Предпросмотр рабочего процесса FLUX Kontext Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux_kontext_dev_basic-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «FLUX Kontext Dev» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flux_kontext_dev_basic_input_image.jpg

Узел `LoadImage` 190 · `flux_kontext_dev_basic_input_image.jpg`

![flux_kontext_dev_basic_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_kontext_dev_basic_input_image.jpg)

**Пример вывода**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_kontext_dev_basic_input_image.jpg)![Пример вывода FLUX Kontext Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux_kontext_dev_basic.png)

Этот рабочий процесс использует узел `Load Image(from output)` для загрузки изображения, которое нужно отредактировать, что упрощает доступ к отредактированному изображению для нескольких раундов редактирования.

### 1\. Скачивание рабочего процесса и входного изображения

### 2\. Выполните рабочий процесс по шагам

![Пошаговое руководство по рабочему процессу](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux_1_kontext_dev_basic_step_guide.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=90995e36fa39a53693aeff3b560c60ef) Ориентируйтесь на номера на изображении, чтобы выполнить запуск рабочего процесса:

  1. В узле `Load Diffusion Model` загрузите модель `flux1-dev-kontext_fp8_scaled.safetensors`
  2. В узле `DualCLIP Load` убедитесь, что загружены `clip_l.safetensors` и `t5xxl_fp16.safetensors` или `t5xxl_fp8_e4m3fn_scaled.safetensors`
  3. В узле `Load VAE` убедитесь, что загружена модель `ae.safetensors`
  4. В узле `Load Image(from output)` загрузите предоставленное входное изображение
  5. В узле `CLIP Text Encode` измените промпты, поддерживается только английский язык
  6. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



## Приёмы составления промптов для FLUX Kontext

### 1\. Базовые изменения

  * Просто и напрямую: `"Change the car color to red"`
  * Сохраняйте стиль: `"Change to daytime while maintaining the same style of the painting"`



### 2\. Перенос стиля

**Принципы:**

  * Чётко называйте стиль: `"Transform to Bauhaus art style"`
  * Описывайте характеристики: `"Transform to oil painting with visible brushstrokes, thick paint texture"`
  * Сохраняйте композицию: `"Change to Bauhaus style while maintaining the original composition"`



### 3\. Согласованность персонажа

**Структура:**

  * Конкретное описание: `"The woman with short black hair"` вместо «она»
  * Сохраняйте черты: `"while maintaining the same facial features, hairstyle, and expression"`
  * Изменяйте по шагам: сначала фон, затем действия



### 4\. Редактирование текста

  * Используйте кавычки: `"Replace 'joy' with 'BFL'"`
  * Сохраняйте формат: `"Replace text while maintaining the same font style"`



## Решение частых проблем

### Персонаж меняется слишком сильно

❌ Неправильно: `"Transform the person into a Viking"` ✅ Правильно: `"Change the clothes to be a viking warrior while preserving facial features"`

### Смещается положение в композиции

❌ Неправильно: `"Put him on a beach"` ✅ Правильно: `"Change the background to a beach while keeping the person in the exact same position, scale, and pose"`

### Неточное применение стиля

❌ Неправильно: `"Make it a sketch"` ✅ Правильно: `"Convert to pencil sketch with natural graphite lines, cross-hatching, and visible paper texture"`

## Основные принципы

  1. **Будьте конкретны и понятны** — используйте точные описания, избегайте расплывчатых формулировок
  2. **Редактируйте по шагам** — разбивайте сложные изменения на несколько простых шагов
  3. **Явно указывайте, что сохранить** — перечисляйте, что должно остаться неизменным
  4. **Выбирайте глаголы** — используйте “change”, “replace”, а не “transform”



## Шаблоны лучших практик

**Изменение объекта:** `"Change [object] to [new state], keep [content to preserve] unchanged"` **Перенос стиля:** `"Transform to [specific style], while maintaining [composition/character/other] unchanged"` **Замена фона:** `"Change the background to [new background], keep the subject in the exact same position and pose"` **Редактирование текста:** `"Replace '[original text]' with '[new text]', maintain the same font style"`

> **Помните:** чем конкретнее, тем лучше. Kontext отлично понимает подробные инструкции и сохраняет согласованность.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux-1-kontext-dev.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux-1-kontext-dev)

[FLUX.1 Krea Dev](https://docs.comfy.org/ru/tutorials/flux/flux1-krea-dev)[Flux.1 текст в изображение](https://docs.comfy.org/ru/tutorials/flux/flux-1-text-to-image)
