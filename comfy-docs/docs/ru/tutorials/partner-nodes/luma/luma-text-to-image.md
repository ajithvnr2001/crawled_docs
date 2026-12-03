---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-text-to-image/
title: Luma Text to Image \u0432 ComfyUI: \u0441\u0442\u0438\u043b\u0435\u0432\u044b\u0435 \u0438 \u043f\u0435\u0440\u0441\u043e\u043d\u0430\u0436\u043d\u044b\u0435 \u0440\u0435\u0444\u0435\u0440\u0435\u043d\u0441\u044b - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:36.369572+00:00
---

# Luma Text to Image в ComfyUI: стилевые и персонажные референсы - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-text-to-image/

## На этой странице

Наверх

  * Сильные стороны Luma Text to Image
  * Примеры выходов
  * Рабочий процесс партнёрских узлов Luma Text to Image
    * 1\. Скачать файлы рабочего процесса
    * 2\. Выполнить шаги для запуска рабочего процесса
    * 3\. Дополнительные примечания



Luma

# Luma Text to Image в ComfyUI: стилевые и персонажные референсы

Копировать страницуКопировать страницу

Генерация изображений по тексту в ComfyUI с узлом Luma Text to Image: стилевые изображения, вес стиля и до четырёх референсных или персонажных изображений.

Копировать страницуКопировать страницу

Узел Luma Text to Image позволяет генерировать высококачественные изображения по текстовым промптам с помощью передовых технологий Luma AI, создавая фотореалистичный контент и изображения в художественном стиле.

## Сильные стороны Luma Text to Image

  * **Высококачественная генерация текст-в-изображение** : создаёт фотореалистичные изображения и изображения в художественном стиле по текстовым промптам.
  * **Референсы стиля** : вход `style_image` определяет внешний вид результата, а `style_image_weight` управляет влиянием референсного изображения стиля.
  * **Референсы изображений и персонажей** : вход `image_luma_ref` поддерживает генерацию с опорой на референсы; можно одновременно использовать до 4 референсных изображений и референсы персонажей.



## Примеры выходов

Генерация с управлением стилем при разных значениях `style_image_weight`, демонстрирующая влияние референсного изображения стиля: ![Сравнение весов изображения стиля](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/t2i_style_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=7f47d2d3a6acdde87df046460afa393f)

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

## Рабочий процесс партнёрских узлов Luma Text to Image

Когда узел `Luma Text to Image` используется без входных изображений, он работает как рабочий процесс текст в изображение. В этом руководстве мы создали примеры с использованием `style_image` и `image_luma_ref`, чтобы продемонстрировать превосходные возможности обработки изображений Luma AI.

### 1\. Скачать файлы рабочего процесса

Информация о рабочем процессе включена в метаданные изображения ниже. Скачайте его и перетащите в ComfyUI, чтобы загрузить рабочий процесс. ![Рабочий процесс Luma Text to Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/t2i/luma_t2i.png) Скачайте эти изображения для входов: ![Входное изображение: референсное](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/t2i/input_ref.png) ![Входное изображение: стилевое](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/t2i/input_style.png)

### 2\. Выполнить шаги для запуска рабочего процесса

![Шаги рабочего процесса Luma Text to Image](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/luma_t2i_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=e3122c711034e8270d086ae8c139cb64) Следуйте пронумерованным шагам на изображении, чтобы выполнить базовый рабочий процесс:

  1. Загрузите референсное изображение в узле `Load image`
  2. Загрузите референсное изображение стиля в узле `Load image (renamed to styleref)`
  3. (Необязательно) Измените промпты в узле `Luma Text to Image`
  4. (Необязательно) Настройте `style_image_weight`, чтобы управлять влиянием референсного изображения стиля
  5. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы сгенерировать изображение
  6. После того как API вернёт результаты, просмотрите сгенерированное изображение в узле `Save Image`. Изображения сохраняются в каталог `ComfyUI/output/`

![Сравнение веса изображения стиля](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/t2i_style_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=7f47d2d3a6acdde87df046460afa393f)

### 3\. Дополнительные примечания

  * Узел допускает до 4 референсных изображений и референсов персонажей одновременно.
  * Чтобы включить несколько входных изображений, щёлкните правой кнопкой мыши по фиолетовым узлам «Bypassed» и установите их `mode` в значение `always`



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/luma/luma-text-to-image.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/luma/luma-text-to-image)

[Luma Uni 1](https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-uni-1)[Luma Image To Image](https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-image-to-image)
