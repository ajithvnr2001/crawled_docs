---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5/
title: Topaz Image Enhance Wonder 3.5 - \u0443\u043b\u0443\u0447\u0448\u0435\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u0441 \u043f\u043e\u043c\u043e\u0449\u044c\u044e \u0418\u0418 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:40.146550+00:00
---

# Topaz Image Enhance Wonder 3.5 - улучшение изображений с помощью ИИ - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5/

## На этой странице

Наверх

  * Что умеет Topaz Image Enhance Wonder 3.5
  * Примеры выходов
  * Topaz Image Enhance Wonder 3.5
    * Обзор рабочего процесса
    * Как запустить
  * Начать



Topaz

# Topaz Image Enhance Wonder 3.5 - улучшение изображений с помощью ИИ

Копировать страницуКопировать страницу

Повышайте разрешение и улучшайте изображения с Topaz Image Enhance Wonder 3.5 в ComfyUI: восстановление деталей, снижение шума и повышение резкости текста

Копировать страницуКопировать страницу

Topaz Image Enhance Wonder 3.5 представляет собой генеративную модель улучшения, доступную в ComfyUI через партнёрские узлы Topaz. Она добавляет мелкие детали, уменьшает шум и повышает резкость текста и структурированной графики; доступны низкая, средняя и высокая степень усиления. Модель сохраняет соотношение сторон входного изображения и поддерживает коэффициенты увеличения от 1x до 6x.

## Что умеет Topaz Image Enhance Wonder 3.5

  * **Генеративное восстановление деталей** : добавляет мелкие детали на исходное изображение
  * **Подавление шума** : очищает от шума во время улучшения
  * **Повышение резкости текста и графики** : повышает резкость текста и структурированной графики
  * **Настраиваемая сила воздействия** : выберите низкую, среднюю или высокую силу улучшения
  * **Гибкий вывод** : сохраняет соотношение сторон входа и поддерживает коэффициенты увеличения от 1x до 6x

У Wonder 4 свой рабочий процесс и настройки; см. [Topaz Image Enhance Wonder 4](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-4).

## Примеры выходов

Улучшение изображения с добавлением мелких деталей и уменьшением шума: ![Результат Topaz Image Enhance Wonder 3.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_topaz_image_enhance_wonder3_5.png)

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

## Topaz Image Enhance Wonder 3.5

Увеличьте и улучшите одно изображение с помощью генеративной модели Wonder 3.5, которая добавляет мелкие детали, снижает шум и повышает резкость текста и структурированной графики. Рабочий процесс принимает 1 входное изображение и создает 1 улучшенный результат вместе со сравнением бок о бок. ![Предпросмотр рабочего процесса Topaz Image Enhance Wonder 3.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_image_enhance_wonder3_5-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Topaz Image Enhance Wonder 3.5» в Библиотеке шаблонов

![Результат Topaz Image Enhance Wonder 3.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_topaz_image_enhance_wonder3_5.png)

### Обзор рабочего процесса

Этот рабочий процесс использует четыре узла:

  * **LoadImage** : предоставляет исходное изображение
  * **TopazImageEnhanceV2** : основной узел, настроенный на модель улучшения `Wonder 3.5`
  * **SaveImageAdvanced** : сохраняет улучшенный результат в формате PNG
  * **ImageCompare** : показывает улучшенный результат рядом с оригиналом для сравнения



### Как запустить

  1. **Загрузить изображение** : загрузите или выберите входное изображение в узле **LoadImage**
  2. **Выбрать модель** : оставьте `Wonder 3.5` на узле **TopazImageEnhanceV2**
  3. **Выбрать силу улучшения** : `low`, `medium` или `high`
  4. **Задать размер выходного изображения** : в расширенном поле `output_width` или `output_height` введите размер в пикселях от 1x до 6x от входного (оставьте оба поля равными 0 для исходного размера)
  5. **Нажмите Queue** : нажмите `Ctrl+Enter` для генерации



## Начать

  1. Обновите ComfyUI до последней версии.
  2. Откройте Библиотеку шаблонов и найдите `Topaz Image Enhance Wonder 3.5`.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5)

[Topaz Labs](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/overview)[Image Enhance Wonder 4](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-4)
