---
url: https://docs.comfy.org/ru/built-in-nodes/ComfySwitchNode/
title: \u041f\u0435\u0440\u0435\u043a\u043b\u044e\u0447\u0430\u0442\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.230872+00:00
---

# Переключатель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfySwitchNode/

Logic

# Переключатель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел If/Else Switch выбирает между двумя возможными входами на основе логического условия.

Копировать страницуКопировать страницу

Узел If/Else Switch выбирает между двумя возможными входами на основе логического условия. Когда `switch` включён (true), он передаёт вход `on_true` на выход; когда отключён (false), он передаёт `on_false`. Входы являются ленивыми, поэтому вычисляется только выбранная ветвь, а другой вход не обязательно должен быть подключён.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`переключатель`| Логическое условие, определяющее, какой вход передаётся на выход. Когда включено (true), выбирается вход `on_true`. Когда отключено (false), выбирается вход `on_false`.| BOOLEAN| Да|   
`если_ложь`| Данные, передаваемые на выход, когда `switch` отключён (false). Этот вход запрашивается только когда `switch` имеет значение false.| MATCH_TYPE| Нет|   
`если_истина`| Данные, передаваемые на выход, когда `switch` включён (true). Этот вход запрашивается только когда `switch` имеет значение true.| MATCH_TYPE| Нет|   
  
**Примечание о требованиях к входам:** Входы `on_false` и `on_true` запрашиваются условно. Узел запрашивает `on_true` только когда `switch` имеет значение true, и запрашивает `on_false` только когда `switch` имеет значение false. Оба входа должны иметь один и тот же тип данных, и этот тип должен совпадать с типом данных выхода. Если выбранный вход не подключён, узел не выводит значение.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Выбранные данные: значение из `on_true`, когда `switch` имеет значение true, или значение из `on_false`, когда `switch` имеет значение false.| MATCH_TYPE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfySwitchNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `42c442efeda0197d950702c52647233dee1a30216fb07e1ce4bc844784a6c5f2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfySwitchNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfySwitchNode)

[ИЛИ](https://docs.comfy.org/ru/built-in-nodes/ComfyOrNode)[Ветвь](https://docs.comfy.org/ru/built-in-nodes/BranchNode)
