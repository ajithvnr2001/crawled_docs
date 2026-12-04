---
url: https://docs.comfy.org/ru/built-in-nodes/TorchCompileModel/
title: \u0421\u043a\u043e\u043c\u043f\u0438\u043b\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c Torch - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:13.313829+00:00
---

# Скомпилировать модель Torch - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TorchCompileModel/

Experimental

# Скомпилировать модель Torch - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел TorchCompileModel применяет компиляцию PyTorch к модели для оптимизации её производительности.

Копировать страницуКопировать страницу

Узел TorchCompileModel применяет компиляцию PyTorch к модели для оптимизации её производительности. Он создаёт копию входной модели и оборачивает её функциональностью компиляции PyTorch с использованием указанного бэкенда. Это может повысить скорость выполнения модели во время инференса.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, которую необходимо скомпилировать и оптимизировать| MODEL| Да| -  
`бэкенд`| Бэкенд компиляции PyTorch, используемый для оптимизации (по умолчанию: “inductor”)| STRING| Да| ”inductor"  
"cudagraphs”  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`модель`| Скомпилированная модель с применённой компиляцией PyTorch| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TorchCompileModel/ru.md)

* * *

**Source fingerprint (SHA-256):** `923e71b528e6e53468916f74c2a02924bf51738f29e36638312c6da6357fcedb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TorchCompileModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TorchCompileModel)

[Направление самовнимания](https://docs.comfy.org/ru/built-in-nodes/SelfAttentionGuidance)[Регулировка яркости](https://docs.comfy.org/ru/built-in-nodes/AdjustBrightness)
