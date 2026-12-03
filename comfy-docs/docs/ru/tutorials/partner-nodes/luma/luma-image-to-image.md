---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-image-to-image/
title: Luma Image to Image \u0432 ComfyUI: \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043f\u043e \u043f\u0440\u043e\u043c\u043f\u0442\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:36.033601+00:00
---

# Luma Image to Image в ComfyUI: редактирование изображений по промпту - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-image-to-image/

## На этой странице

Наверх

  * Для чего хорошо подходит Luma Image to Image
  * Примеры выходов
  * Рабочий процесс с партнёрскими узлами Luma Image to Image
    * 1\. Скачать файл рабочего процесса
    * 2\. Выполнить шаги рабочего процесса
    * 3\. Результаты с разными значениями image_weight



Luma

# Luma Image to Image в ComfyUI: редактирование изображений по промпту

Копировать страницуКопировать страницу

Редактируйте изображения узлом Luma Image to Image в ComfyUI: изменения объектов и форм по промпту с управлением весом входного изображения.

Копировать страницуКопировать страницу

Узел Luma Image to Image позволяет изменять существующие изображения на основе текстовых промптов с помощью технологии Luma AI, сохраняя некоторые особенности и структуры исходного изображения.

## Для чего хорошо подходит Luma Image to Image

  * **Редактирование изображений по промпту** : изменяет существующие изображения на основе текстовых промптов, сохраняя некоторые особенности и структуры оригинала
  * **Изменение объектов и форм** : узел хорошо справляется с изменением объектов и форм, но может не подойти для изменения цвета
  * **Настраиваемое влияние входа** : параметр `image_weight` управляет тем, насколько сильно входное изображение определяет результат; меньшие значения остаются ближе к оригиналу



## Примеры выходов

Результаты при разных значениях `image_weight`, показывающие, насколько сильно входное изображение влияет на сгенерированный результат: ![Сравнение значений веса](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/i2i_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=d6fc32e5bdbf4f1368f73cfac583643d)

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

## Рабочий процесс с партнёрскими узлами Luma Image to Image

Эта функция хорошо справляется с изменением объектов и форм. Однако она может не подойти для изменения цвета. Рекомендуем использовать меньшие значения веса, около 0.0-0.1.

### 1\. Скачать файл рабочего процесса

Скачайте и перетащите следующее изображение в ComfyUI, чтобы загрузить рабочий процесс (информация о рабочем процессе включена в метаданные изображения): ![Рабочий процесс Luma Image to Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/i2i/luma_i2i.png) Скачайте это изображение, чтобы использовать его как входное: ![Входное изображение для рабочего процесса Luma Image to Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/i2i/input.png)

### 2\. Выполнить шаги рабочего процесса

![Шаги рабочего процесса Luma Image to Image](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/luma_i2i_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=0169a042868519a3cd76ef832fdc714a) Выполните эти пронумерованные шаги:

  1. Нажмите **Upload** на узле `Load Image`, чтобы загрузить входное изображение
  2. (Необязательно) Измените промпты рабочего процесса
  3. (Необязательно) Настройте `image_weight`, чтобы изменить влияние входного изображения (меньшие значения остаются ближе к оригиналу)
  4. Нажмите `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы сгенерировать изображение
  5. После того как API вернёт результаты, просмотрите сгенерированное изображение в узле `Save Image`. Изображения сохраняются в каталог `ComfyUI/output/`



### 3\. Результаты с разными значениями `image_weight`

![Сравнение значений веса](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/i2i_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=d6fc32e5bdbf4f1368f73cfac583643d)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/luma/luma-image-to-image.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/luma/luma-image-to-image)

[Luma Text To Image](https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-text-to-image)[Magnific AI](https://docs.comfy.org/ru/tutorials/partner-nodes/magnific/overview)
