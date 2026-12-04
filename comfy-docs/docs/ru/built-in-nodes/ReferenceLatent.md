---
url: https://docs.comfy.org/ru/built-in-nodes/ReferenceLatent/
title: \u042d\u0442\u0430\u043b\u043e\u043d\u043d\u044b\u0439 \u043b\u0430\u0442\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:54.154866+00:00
---

# Эталонный латент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ReferenceLatent/

Conditioning

# Эталонный латент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел задаёт направляющий латент для модели редактирования.

Копировать страницуКопировать страницу

Этот узел задаёт направляющий латент для модели редактирования. Он принимает данные кондиционирования и необязательный входной латент, а затем изменяет кондиционирование, добавляя в него информацию об эталонном латенте. Если модель это поддерживает, можно соединить в цепочку несколько узлов Set Reference Latent, чтобы задать несколько эталонных изображений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`кондиционирование`| Данные кондиционирования, которые нужно изменить, добавив информацию об эталонном латенте| CONDITIONING| Да| -  
`латент`| Необязательные латентные данные, используемые как эталон для модели редактирования. Если не указаны, кондиционирование возвращается без изменений| LATENT| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Изменённые данные кондиционирования, содержащие информацию об эталонном латенте| CONDITIONING  
  
## Примечания

  * Эталонный латент хранится как список тензоров-образцов, поэтому последовательное подключение нескольких узлов Set Reference Latent добавляет дополнительные эталоны, а не заменяет предыдущий.
  * Если `latent` не подключён, узел передаёт входящее `conditioning` дальше без изменений.



> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ReferenceLatent/ru.md)

* * *

**Source fingerprint (SHA-256):** `40b02df8ac436480f478fcfa929cc2e13181954507f4bdcd70aade051a25f7d5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ReferenceLatent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ReferenceLatent)

[PiD Conditioning](https://docs.comfy.org/ru/built-in-nodes/PiDConditioning)[Задать эталонный мульти-латент](https://docs.comfy.org/ru/built-in-nodes/ReferenceMultiLatent)
