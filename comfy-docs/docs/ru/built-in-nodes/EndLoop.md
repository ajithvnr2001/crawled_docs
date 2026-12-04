---
url: https://docs.comfy.org/ru/built-in-nodes/EndLoop/
title: \u041a\u043e\u043d\u0435\u0446 \u0446\u0438\u043a\u043b\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.187037+00:00
---

# Конец цикла - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EndLoop/

Looping

# Конец цикла - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

End Loop обозначает конец блока цикла. Он собирает значение, создаваемое последним узлом в теле цикла, и возвращает либо только последнюю итерацию

Копировать страницуКопировать страницу

End Loop обозначает конец блока цикла. Он собирает значение, создаваемое последним узлом в теле цикла, и возвращает либо только последнюю итерацию, либо каждую итерацию, в зависимости от настройки `accumulate`, а также передаёт значение обратно в Start Loop, чтобы могла начаться следующая итерация.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`output_value`| Значение, возвращаемое End Loop. Возвращает последнюю итерацию или все итерации в соответствии с `accumulate`.| ANY| Нет| Любой тип значения  
`next_iteration_value`| Значение, отправляемое из End Loop обратно в Start Loop для следующей итерации.| ANY| Нет| Любой тип значения  
`accumulate`| Возвращать `output_value` из каждой итерации, когда включено; иначе возвращать только последнюю итерацию.| BOOLEAN| Нет| `true`  
`false` (по умолчанию: `false`)  
`terminations`| Подключите выходы, которые должны выполняться на каждой итерации. Их значения не возвращаются. Расширяемые слоты с именами `termination_1`, `termination_2` и так далее.| ANY| Нет| 0–50 слотов  
  
Примечание: `terminations` — это расширяемый список слотов с минимумом 0 и максимумом 50 подключений. Значения, подключённые здесь, принудительно выполняются на каждой итерации, но не являются частью возвращаемого результата. Примечание: Этот узел является узлом списка входов, поэтому его входы получают собранные значения из каждой итерации цикла.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`outputs`| Выход `output_value` последней итерации или значения, накопленные за итерации, когда включён `accumulate`.| ANY (list)  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EndLoop/ru.md)

* * *

**Source fingerprint (SHA-256):** `142840dca7f238eb00c72074d265478c548ad5c047e05744d0c3715e452f795a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EndLoop.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EndLoop)

[Ветвь](https://docs.comfy.org/ru/built-in-nodes/BranchNode)[Начало цикла](https://docs.comfy.org/ru/built-in-nodes/StartLoop)
