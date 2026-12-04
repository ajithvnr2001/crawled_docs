---
url: https://docs.comfy.org/ru/built-in-nodes/LatentApplyOperation/
title: \u041f\u0440\u0438\u043c\u0435\u043d\u0438\u0442\u044c \u043e\u043f\u0435\u0440\u0430\u0446\u0438\u044e \u043a \u043b\u0430\u0442\u0435\u043d\u0442\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.416426+00:00
---

# Применить операцию к латенту - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentApplyOperation/

Operations

# Применить операцию к латенту - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentApplyOperation применяет заданную операцию к латентным сэмплам.

Копировать страницуКопировать страницу

Узел LatentApplyOperation применяет заданную операцию к латентным сэмплам. Он принимает латентные данные и операцию в качестве входных данных, обрабатывает латентные сэмплы с помощью указанной операции и возвращает измененные латентные данные. Этот узел позволяет преобразовывать или манипулировать латентными представлениями в вашем рабочем процессе. В настоящее время этот узел помечен как экспериментальный.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`образцы`| Латентные сэмплы для обработки операцией| LATENT| Да| -  
`операция`| Операция, применяемая к латентным сэмплам| LATENT_OPERATION| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Измененные латентные сэмплы после применения операции| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentApplyOperation/ru.md)

* * *

**Source fingerprint (SHA-256):** `cba55d019793fde8dcc0d4aeb4eb6020b6149f523c6bffc65d73c533aa2e2c6c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentApplyOperation.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentApplyOperation)

[EmptyAceStepLatentAudio](https://docs.comfy.org/ru/built-in-nodes/EmptyAceStepLatentAudio)[Применить операцию к латенту CFG](https://docs.comfy.org/ru/built-in-nodes/LatentApplyOperationCFG)
