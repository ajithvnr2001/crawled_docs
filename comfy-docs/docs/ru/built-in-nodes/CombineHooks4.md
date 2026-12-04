---
url: https://docs.comfy.org/ru/built-in-nodes/CombineHooks4/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c \u0445\u0443\u043a\u0438 [4] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.009967+00:00
---

# Объединить хуки [4] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CombineHooks4/

Hooks

# Объединить хуки [4] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Combine Hooks [4] объединяет до четырех отдельных групп хуков в одну комбинированную группу.

Копировать страницуКопировать страницу

Узел Combine Hooks [4] объединяет до четырех отдельных групп хуков в одну комбинированную группу. Он принимает любую комбинацию из четырех доступных входов хуков и объединяет их с помощью системы комбинирования хуков ComfyUI. Это позволяет консолидировать несколько конфигураций хуков для оптимизированной обработки в продвинутых рабочих процессах.

## Входы

Параметр| Описание| Тип данных| Тип входа| По умолчанию| Диапазон  
---|---|---|---|---|---  
`hooks_A`| Первая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_B`| Вторая группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_C`| Третья группа хуков для объединения| HOOKS| опциональный| None| -  
`hooks_D`| Четвертая группа хуков для объединения| HOOKS| опциональный| None| -  
  
**Примечание:** Все четыре входа хуков являются опциональными. Узел объединит только те группы хуков, которые были предоставлены, и вернет пустую группу хуков, если ни один вход не подключен.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`HOOKS`| Комбинированная группа хуков, содержащая все предоставленные конфигурации хуков| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CombineHooks4/ru.md)

* * *

**Source fingerprint (SHA-256):** `92a8038e7b5a7491afcbd48830a1e278fe4d697321fb874821ebf7edd09d5815`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CombineHooks4.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CombineHooks4)

[Объединить хуки [2]](https://docs.comfy.org/ru/built-in-nodes/CombineHooks2)[Объединить хуки [8]](https://docs.comfy.org/ru/built-in-nodes/CombineHooks8)
