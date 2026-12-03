---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/bria/background-removal/
title: \u0423\u0434\u0430\u043b\u0435\u043d\u0438\u0435 \u0444\u043e\u043d\u0430 Bria \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:30.627865+00:00
---

# Удаление фона Bria в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/bria/background-removal/

## На этой странице

Наверх

  * Что умеет Bria Background Removal
  * Примеры выходов
    * Bria: Remove Image Background
    * Bria: Guided Remove Background
  * Обработка фона видео
    * Bria: удаление фона видео
    * Bria: удаление фона видео (прозрачный)
    * Bria: видео Green Screen
    * Bria: замена фона видео



Bria

# Удаление фона Bria в ComfyUI

Копировать страницуКопировать страницу

Удаление фона на изображениях и в видео в ComfyUI с помощью Партнёрских узлов Bria: управляемое удаление, прозрачное видео, зелёный экран и замена фона.

Копировать страницуКопировать страницу

AI-модели Bria для обработки фона теперь доступны в ComfyUI через Партнёрские узлы. На этой странице описаны **Image Background Removal** , **Guided Image Background Removal** , **Video Background Removal** , **Transparent Video Background** , **Video Green Screen** и **Video Background Replacement**.

## Что умеет Bria Background Removal

  * **Удаление фона на изображении** : автоматически удаляет фон изображения и возвращает результат с прозрачным фоном
  * **Удаление фона с учётом промпта** : сохраняет объект, описанный в промпте, и удаляет остальное, поэтому можно вырезать один объект из насыщенной сцены, а не сохранять всё, что не является фоном
  * **Удаление фона на видео** : заменяет фон видео сплошным цветом на ваш выбор или выводит видео с прозрачностью
  * **Зелёный экран на видео** : применяет профессиональный эффект хромакея с зелёным или синим экраном; доступны пресеты broadcast_green, chroma_green и blue_screen
  * **Замена фона на видео** : заменяет фон видео пользовательским изображением или другим видео
  * **Поддержка коротких видео** : обработка фона видео принимает входные видео длительностью до 60 секунд



## Примеры выходов

Удаление фона изображения с возвратом объекта на прозрачном фоне: ![Пример вывода Bria: Remove Image Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_remove_image_background.png)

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

### Bria: Remove Image Background

Загрузите изображение, чтобы автоматически удалить его фон с помощью Bria API. Результат возвращается в виде изображения с прозрачным фоном. Селектор **model** узла переключается между `RMBG2` (по умолчанию) и `RMBG3`. ![Предпросмотр рабочего процесса Bria: Remove Image Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_remove_image_background-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Bria: Remove Image Background» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## denim_girl.png

узел `LoadImage` 26 · `denim_girl.png`

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/denim_girl.png)![Пример вывода Bria: Remove Image Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_remove_image_background.png)

### Bria: Guided Remove Background

Удалите фон изображения, сохранив то, что описывает промпт. Вместо того чтобы сохранять всё, что не является фоном, узел сужает вырезание до названного вами объекта, поэтому один человек или предмет аккуратно выделяется из насыщенной сцены. Оригинальные пиксели возвращаются в полном разрешении с новым альфа-каналом. ![Предпросмотр рабочего процесса Bria: Guided Remove Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_guided_remove_background-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Bria: Guided Background Removal» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## bria_guided_person.png

Загрузите в узел `LoadImage`

Параметр `prompt` задаёт, что останется, например `the man in the blue shirt` или `only the shoes`. Промпт, который ни с чем не совпадает, возвращает полностью прозрачное изображение. `moderation` в значении on добавляет отдельные переключатели визуального входа и выхода; в значении off они пропускаются. Для простого вырезания без направляющего промпта используйте **Bria: Remove Image Background** выше.

## Обработка фона видео

Узлы Bria для обработки фона видео позволяют удалять фон, заменять его или применять эффекты хромакея к фону видео. Входное видео должно быть не длиннее 60 секунд.

### Bria: удаление фона видео

Замените фон видео сплошным цветом на ваш выбор. ![Предпросмотр рабочего процесса Bria: Remove Video Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_remove_video_background-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Bria: Remove Video Background» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadVideo`:

## spear_warrior.mp4

Узел `LoadVideo` 4 · `spear_warrior.mp4`

### Bria: удаление фона видео (прозрачный)

Удалите фон видео и выведите результат с прозрачностью. ![Предпросмотр рабочего процесса Bria: Remove Video Background \(Transparent\)](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_remove_video_background_transparent-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Bria: Remove Video Background (Transparent)» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadVideo`:

## ad_video_demo.mp4

Узел `LoadVideo` 5 · `ad_video_demo.mp4`

### Bria: видео Green Screen

Примените к видео профессиональный эффект зелёного или синего хромакея с несколькими предустановленными вариантами, включая broadcast_green, chroma_green и blue_screen. ![Предпросмотр рабочего процесса Bria: Video Green Screen](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_video_green_screen-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Bria: Video Green Screen» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadVideo`:

## investigator.mp4

Узел `LoadVideo` 5 · `investigator.mp4`

### Bria: замена фона видео

Замените фон видео пользовательским изображением или другим видео. ![Предпросмотр рабочего процесса Bria: Video Replace Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_video_replace_background-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Bria: Video Replace Background» в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadVideo` и `LoadImage`:

## stained_window_vintage_woman.mp4

Узел `LoadVideo` 4 · `stained_window_vintage_woman.mp4`

## gothic_hall_light_rays.png

Узел `LoadImage` 8 · `gothic_hall_light_rays.png`

![gothic_hall_light_rays.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/gothic_hall_light_rays.png)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/bria/background-removal.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/bria/background-removal)

[Редактирование изображений](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/image-editing)[FIBO 2.0](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/fibo)
