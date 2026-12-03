---
url: https://docs.comfy.org/ru/tutorials/utility/remove-background-birefnet/
title: BiRefNet: \u0443\u0434\u0430\u043b\u0435\u043d\u0438\u0435 \u0444\u043e\u043d\u0430 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:43.261200+00:00
---

# BiRefNet: удаление фона изображения в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/remove-background-birefnet/

## На этой странице

Наверх

  * Ключевые преимущества
  * Рабочий процесс удаления фона BiRefNet
    * 1\. Скачать рабочий процесс
    * BiRefNet: Удалить фон
    * 2\. Скачать модели
    * 3\. Использовать рабочий процесс
  * Дополнительные примечания



Сегментация и фон

# BiRefNet: удаление фона изображения в ComfyUI

Копировать страницуКопировать страницу

Узнайте, как удалять фон изображений с помощью модели BiRefNet, поддерживаемой в ComfyUI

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

BiRefNet (Bilateral Reference Network) — это модель высокого качества для удаления фона на изображениях. Она создаёт чистые детализированные маски для широкого круга объектов: людей, товаров, животных и сложных предметов с мелкими деталями, такими как волосы или шерсть. BiRefNet поддерживается в ComfyUI нативно (PR [#12747](https://github.com/Comfy-Org/ComfyUI/pull/12747)). Веса модели доступны по [лицензии MIT](https://github.com/ZhengPeng7/BiRefNet/blob/main/LICENSE). [BiRefNet на Hugging Face](https://huggingface.co/ZhengPeng7/BiRefNet) | [Репозиторий моделей Comfy-Org](https://huggingface.co/Comfy-Org/BiRefNet) | [Статья (arXiv)](https://arxiv.org/abs/2401.00807)

### Ключевые преимущества

  * **Маски высокого качества** : точная детекция краёв для волос, шерсти и мелких деталей
  * **Универсальная детекция объектов** : хорошо работает с людьми, товарами, животными и сложными сценами
  * **Простой рабочий процесс в один клик** : достаточно загрузить изображение, остальное модель сделает сама
  * **Вывод RGBA** : создаёт изображение с прозрачным фоном, готовое к композиционированию



> **Ограничения:** на сильно загруженных фонах или когда объект сливается с фоном, маски могут получаться менее точными. Модель обрабатывает одно изображение за раз.

## Рабочий процесс удаления фона BiRefNet

### 1\. Скачать рабочий процесс

Обновите ComfyUI до последней версии, затем откройте `Workflow` -> `Browse Templates` и найдите «BiRefNet: Remove Background» в категории Utility.

### BiRefNet: Удалить фон

Загрузите изображение с любым фоном. Сгенерируйте версию с удалённым фоном и точную маску сегментации. ![Предпросмотр рабочего процесса удаления фона BiRefNet](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_remove_background-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «BiRefNet: Remove Background» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## the_lily_veil.png

Узел `LoadImage` 17 · `the_lily_veil.png`

### 2\. Скачать модели

Модель BiRefNet доступна в [репозитории моделей Comfy-Org BiRefNet](https://huggingface.co/Comfy-Org/BiRefNet).

  * [birefnet.safetensors](https://huggingface.co/Comfy-Org/BiRefNet/blob/main/background_removal/birefnet.safetensors)

Поместите его в следующую структуру каталогов:
    
    
    📂 ComfyUI/
    └── 📂 models/
        └── 📂 background_removal/
            └── birefnet.safetensors
    

### 3\. Использовать рабочий процесс

  * **Изображение** : загрузите изображение через узел `Load Image` (поместите его в папку `input/` ComfyUI)
  * Подграф `Remove Background (BiRefNet)` обрабатывает изображение и выводит: 
    * **IMAGE** : результат с прозрачным фоном (RGBA)
    * **mask** : извлечённую маску переднего плана

Выходы можно просмотреть и подать на вход другим узлам для композиционирования, дальнейшего редактирования или сохранения.

## Подробнее о подграфах

В этом рабочем процессе используются узлы подграфов для модульной обработки. Ознакомьтесь с документацией по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

## Дополнительные примечания

  * **Папка модели** : модель должна находиться в `ComfyUI/models/background_removal/`, а не в папке `checkpoints`
  * **Требуется обновление** : поддержка BiRefNet доступна в недавних версиях ComfyUI. Убедитесь, что ваша версия ComfyUI обновлена.
  * **Вывод RGBA** : результат с прозрачным фоном можно напрямую наложить на новый фон или использовать в последующих рабочих процессах.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/remove-background-birefnet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/remove-background-birefnet)

[WeVisOne-VL](https://docs.comfy.org/ru/tutorials/utility/wevisone-vl)[RMBG 3.0](https://docs.comfy.org/ru/tutorials/utility/rmbg-3-0)
