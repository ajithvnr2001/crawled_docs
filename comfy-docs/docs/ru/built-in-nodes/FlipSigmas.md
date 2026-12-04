---
url: https://docs.comfy.org/ru/built-in-nodes/FlipSigmas/
title: \u041f\u0435\u0440\u0435\u0432\u0435\u0440\u043d\u0443\u0442\u044c \u0441\u0438\u0433\u043c\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.733909+00:00
---

# Перевернуть сигмы - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FlipSigmas/

Sigmas

# Перевернуть сигмы - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел FlipSigmas предназначен для управления последовательностью значений сигма, используемых в диффузионных моделях

Копировать страницуКопировать страницу

Узел `FlipSigmas` предназначен для управления последовательностью значений сигма, используемых в диффузионных моделях, путем обращения их порядка и обеспечения ненулевого первого значения, если изначально оно было нулевым. Эта операция важна для адаптации уровней шума в обратном порядке, облегчая процесс генерации в моделях, которые работают путем постепенного уменьшения шума из данных.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Параметр ‘sigmas’ представляет собой последовательность значений сигма, подлежащих обращению. Эта последовательность важна для управления уровнями шума, применяемыми в процессе диффузии, а ее обращение необходимо для процесса обратной генерации.| `SIGMAS`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sigmas`| Выходные данные представляют собой измененную последовательность значений сигма, обращенную и скорректированную для обеспечения ненулевого первого значения, если изначально оно было нулевым, готовую к использованию в последующих операциях диффузионной модели.| `SIGMAS`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FlipSigmas/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FlipSigmas.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FlipSigmas)

[ExtendIntermediateSigmas](https://docs.comfy.org/ru/built-in-nodes/ExtendIntermediateSigmas)[ManualSigmas](https://docs.comfy.org/ru/built-in-nodes/ManualSigmas)
