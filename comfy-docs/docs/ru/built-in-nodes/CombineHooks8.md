---
url: https://docs.comfy.org/ru/built-in-nodes/CombineHooks8/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c \u0445\u0443\u043a\u0438 [8] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.310509+00:00
---

# Объединить хуки [8] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CombineHooks8/

Hooks

# Объединить хуки [8] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Combine Hooks [8] объединяет до восьми различных групп хуков в одну комбинированную группу.

Копировать страницуКопировать страницу

Узел **Combine Hooks [8]** объединяет до восьми различных групп хуков в одну комбинированную группу. Он принимает несколько входных хуков и объединяет их с помощью функциональности объединения хуков ComfyUI. Это позволяет консолидировать несколько конфигураций хуков для оптимизированной обработки в продвинутых рабочих процессах.

## Входные параметры

Параметр| Описание| Тип данных| Тип входа| По умолчанию| Диапазон  
---|---|---|---|---|---  
`hooks_A`| Первая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_B`| Вторая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_C`| Третья группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_D`| Четвертая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_E`| Пятая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_F`| Шестая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_G`| Седьмая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_H`| Восьмая группа хуков для объединения| HOOKS| опциональный| None| -  
  
**Примечание:** Все входные параметры являются опциональными. Узел объединяет только те группы хуков, которые были предоставлены, игнорируя пустые. Вы можете передать от одной до восьми групп хуков для объединения.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`HOOKS`| Единая комбинированная группа хуков, содержащая все предоставленные конфигурации хуков| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CombineHooks8/ru.md)

* * *

**Source fingerprint (SHA-256):** `8cd13ec6710a9b2905c14301cfd15be616c00f1b4140451cdf0915f091c77197`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CombineHooks8.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CombineHooks8)

[Объединить хуки [4]](https://docs.comfy.org/ru/built-in-nodes/CombineHooks4)[Установить значение по умолчанию для объединения кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetDefaultCombine)
