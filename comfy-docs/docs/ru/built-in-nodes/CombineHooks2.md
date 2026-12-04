---
url: https://docs.comfy.org/ru/built-in-nodes/CombineHooks2/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c \u0445\u0443\u043a\u0438 [2] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.084613+00:00
---

# Объединить хуки [2] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CombineHooks2/

Hooks

# Объединить хуки [2] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел “Объединить хуки [2]” объединяет две группы хуков в одну комбинированную группу.

Копировать страницуКопировать страницу

Узел “Объединить хуки [2]” объединяет две группы хуков в одну комбинированную группу. Он принимает два необязательных входа хуков и объединяет их с помощью функциональности объединения хуков ComfyUI. Это позволяет консолидировать несколько конфигураций хуков для оптимизированной обработки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`hooks_A`| Первая группа хуков для объединения| HOOKS| Нет| -  
`hooks_B`| Вторая группа хуков для объединения| HOOKS| Нет| -  
  
**Примечание:** Оба входа являются необязательными, но для работы узла должна быть предоставлена хотя бы одна группа хуков. Если предоставлена только одна группа хуков, она будет возвращена без изменений.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`hooks`| Объединенная группа хуков, содержащая все хуки из обеих входных групп| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CombineHooks2/ru.md)

* * *

**Source fingerprint (SHA-256):** `558ceef1cebedd0b7e045b7d1eb1afa4316ea6a3c35f982968af132dca164126`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CombineHooks2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CombineHooks2)

[Диапазон временных шагов](https://docs.comfy.org/ru/built-in-nodes/ConditioningTimestepsRange)[Объединить хуки [4]](https://docs.comfy.org/ru/built-in-nodes/CombineHooks4)
