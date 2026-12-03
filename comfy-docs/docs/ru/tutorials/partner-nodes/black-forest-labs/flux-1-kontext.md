---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-1-kontext/
title: FLUX.1 Kontext \u0432 ComfyUI: \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u0441 Pro \u0438 Max - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:30.268761+00:00
---

# FLUX.1 Kontext в ComfyUI: редактирование изображений с Pro и Max - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-1-kontext/

## На этой странице

Наверх

  * В чём сильные стороны FLUX.1 Kontext
  * Примеры выходов
  * Использовать
  * Рабочий процесс FLUX.1 Kontext с несколькими входными изображениями
    * 1\. Скачать файл рабочего процесса
    * 2\. Выполните рабочий процесс по шагам
  * Рабочий процесс с партнёрскими узлами FLUX.1 Kontext Pro Image
    * 1\. Скачать файл рабочего процесса
    * 2\. Выполнить рабочий процесс шаг за шагом
  * Рабочий процесс с партнёрскими узлами FLUX.1 Kontext Max Image
    * 1\. Скачать файл рабочего процесса
    * 2\. Выполнить рабочий процесс по шагам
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



Black Forest Labs

# FLUX.1 Kontext в ComfyUI: редактирование изображений с Pro и Max

Копировать страницуКопировать страницу

Редактируйте изображения в ComfyUI с партнёрскими узлами FLUX.1 Kontext Pro и Max: объекты и стиль, замена фона, согласованность персонажей и правка текста.

Копировать страницуКопировать страницу

FLUX.1 Kontext это профессиональная модель редактирования «изображение в изображение», разработанная Black Forest Labs, с акцентом на интеллектуальном понимании контекста изображения и точном редактировании. Она выполняет различные задачи редактирования без сложных описаний, включая изменение объектов, перенос стиля, замену фона, редактирование с сохранением согласованности персонажа и редактирование текста. Главное преимущество Kontext заключается в превосходной способности понимать контекст и сохранять согласованность персонажа: ключевые элементы, такие как черты персонажа и композиция кадра, остаются стабильными даже после нескольких итераций редактирования. В настоящее время ComfyUI поддерживает две модели FLUX.1 Kontext:

  * **Kontext Pro** идеально подходит для редактирования, компоновки и ремикса.
  * **Kontext Max** расширяет границы типографики, точности промпта и скорости.



## В чём сильные стороны FLUX.1 Kontext

  * **Универсальное редактирование без сложных описаний** : изменение объектов, перенос стиля, замена фона, редактирование с сохранением персонажа и редактирование текста
  * **Понимание контекста** : интеллектуальное понимание контекста изображения позволяет вносить точные, целенаправленные правки
  * **Согласованность персонажа** : черты персонажа и композиция остаются стабильными даже после нескольких итераций редактирования
  * **Ввод нескольких изображений** : узел `Image Stitch` объединяет несколько изображений в одно для редактирования с помощью FLUX.1 Kontext
  * **Два уровня моделей** : Kontext Pro для редактирования, компоновки и ремикса; Kontext Max для типографики, точности промпта и скорости



## Примеры выходов

Редактирование составного входа из нескольких изображений (девушка, собака и диван, объединённые в одну сцену): ![Пример входа FLUX.1 Kontext из нескольких изображений](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/multiple_image_input.png) Редактирование изображений с помощью Kontext Pro идеально подходит для правки, композитинга и ремикса: ![Пример редактирования изображений с помощью FLUX.1 Kontext Pro](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image.png) Редактирование изображений с помощью Kontext Max, который раздвигает пределы типографики, точности промпта и скорости: ![Пример редактирования изображений с помощью FLUX.1 Kontext Max](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image.png)

## Использовать

## Вызов из кода

Вызов Kontext Pro или Max по HTTP через Comfy Router с готовыми фрагментами для Python, TypeScript, Swift и cURL

Это работает в той же учётной записи Comfy и оплачивается теми же кредитами, что и запуск в ComfyUI ниже. Тарифы по моделям смотрите на странице [Кредиты партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing), а ограничения на количество одновременных запросов на странице [Лимиты параллельных запросов](https://docs.comfy.org/ru/tutorials/partner-nodes/concurrency-limits).

Чтобы использовать Партнёрские узлы, убедитесь, что вы правильно авторизованы и находитесь в разрешённой сетевой среде. Обратитесь к разделу [Обзор партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/overview) документации, чтобы узнать конкретные требования к использованию Партнёрских узлов.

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

## Рабочий процесс FLUX.1 Kontext с несколькими входными изображениями

Мы недавно добавили поддержку рабочих процессов с несколькими входными изображениями. С помощью нового узла `Image Stitch` можно склеить несколько изображений в одно и отредактировать его с помощью FLUX.1 Kontext.

### 1\. Скачать файл рабочего процесса

`metadata` приведённых ниже изображений содержит информацию о рабочем процессе. Скачайте их и перетащите в ComfyUI, чтобы загрузить соответствующий рабочий процесс. ![Рабочий процесс партнёрских узлов ComfyUI FLUX.1 Kontext Pro Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/multiple_image_input.png) Скачайте следующие изображения для входа или используйте свои: ![Рабочий процесс партнёрских узлов ComfyUI FLUX.1 Kontext Pro Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/girl.jpg) ![Рабочий процесс партнёрских узлов ComfyUI FLUX.1 Kontext Pro Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/dog.jpg) ![Рабочий процесс партнёрских узлов ComfyUI FLUX.1 Kontext Pro Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/sofa.jpg)

### 2\. Выполните рабочий процесс по шагам

![Шаги рабочего процесса партнёрских узлов ComfyUI FLUX.1 Kontext Pro Image](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_multiple_image_input_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=bf6e2ac1877f37556b354699f1960129) Вы можете следовать пронумерованным шагам на изображении, чтобы выполнить рабочий процесс:

  1. Загрузите предоставленные изображения в узле `Load image`
  2. Измените необходимые параметры в `Flux.1 Kontext Pro Image`: 
     * `prompt` Введите промпт для изображения, которое хотите отредактировать
     * `aspect_ratio` Задайте соотношение сторон исходного изображения, оно должно быть в диапазоне от 1:4 до 4:1
     * `prompt_upsampling` Укажите, использовать ли апсемплинг промпта. Если включено, промпт будет автоматически изменён для получения более богатых результатов, но результаты не воспроизводимы
  3. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить редактирование изображения
  4. После того как API вернёт результаты, вы можете просмотреть отредактированное изображение в узле `Save Image`, а соответствующее изображение также будет сохранено в каталог `ComfyUI/output/`



Два последующих рабочих процесса отличаются только используемыми Партнёрскими узлами. Фактически вам нужно лишь внести изменения на основе рабочего процесса с несколькими входными изображениями, значительных отличий нет

## Рабочий процесс с партнёрскими узлами FLUX.1 Kontext Pro Image

### 1\. Скачать файл рабочего процесса

`metadata` изображения ниже содержит информацию о рабочем процессе. Скачайте изображение и перетащите его в ComfyUI, чтобы загрузить соответствующий рабочий процесс. ![Рабочий процесс с партнёрскими узлами ComfyUI FLUX.1 Kontext Pro Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image.png) Скачайте изображение ниже для использования в качестве входного или используйте собственное изображение: ![Рабочий процесс с партнёрскими узлами ComfyUI FLUX.1 Kontext Pro Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image_input.png)

### 2\. Выполнить рабочий процесс шаг за шагом

![Шаги рабочего процесса с партнёрскими узлами ComfyUI FLUX.1 Kontext Pro Image](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_pro_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ff2c42a34894ae54e32a24058ad12755) Вы можете выполнить рабочий процесс, следуя пронумерованным шагам на изображении:

  1. Загрузите изображение, которое хотите отредактировать, в узле `Load Image`
  2. (Необязательно) Измените необходимые параметры в `Flux.1 Kontext Pro Image`
  3. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить редактирование изображения
  4. После ожидания ответа API вы можете просмотреть отредактированное изображение в узле `Save Image`, а соответствующее изображение также будет сохранено в каталог `ComfyUI/output/`



## Рабочий процесс с партнёрскими узлами FLUX.1 Kontext Max Image

### 1\. Скачать файл рабочего процесса

`metadata` изображения ниже содержит информацию о рабочем процессе. Скачайте изображение и перетащите его в ComfyUI, чтобы загрузить соответствующий рабочий процесс. ![Рабочий процесс с партнёрскими узлами ComfyUI FLUX.1 Kontext Max Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image.png) Скачайте изображение ниже в качестве входного или используйте собственное изображение для демонстрации: ![Рабочий процесс с партнёрскими узлами ComfyUI FLUX.1 Kontext Max Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image_input.png)

### 2\. Выполнить рабочий процесс по шагам

![Этапы рабочего процесса с партнёрскими узлами ComfyUI FLUX.1 Kontext Max Image](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_max_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=3f91d4f54822bef88bca4e7024170950) Чтобы выполнить рабочий процесс, следуйте пронумерованным шагам на изображении:

  1. Загрузите изображение, которое хотите отредактировать, в узле `Load Image`.
  2. (Необязательно) Измените необходимые параметры в узле `Flux.1 Kontext Max Image`.
  3. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить редактирование изображения.
  4. После того как API вернёт результаты, вы можете просмотреть отредактированное изображение в узле `Save Image`, а соответствующее изображение также будет сохранено в каталог `ComfyUI/output/`.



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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/black-forest-labs/flux-1-kontext.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/black-forest-labs/flux-1-kontext)

[FLUX 1 1 Pro Ultra Image](https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image)[Beeble Switchx](https://docs.comfy.org/ru/tutorials/partner-nodes/beeble/beeble-switchx)
