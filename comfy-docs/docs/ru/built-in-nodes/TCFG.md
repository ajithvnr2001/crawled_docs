---
url: https://docs.comfy.org/ru/built-in-nodes/TCFG/
title: \u0422\u0430\u043d\u0433\u0435\u043d\u0446\u0438\u0430\u043b\u044c\u043d\u043e\u0435 \u0434\u0435\u043c\u043f\u0444\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 CFG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.561952+00:00
---

# Тангенциальное демпфирование CFG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TCFG/

Guidance

# Тангенциальное демпфирование CFG - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

TCFG (Tangential Damping CFG) уточняет безусловные (отрицательные) предсказания для лучшего согласования с условными (положительными) предсказаниями в процессе

Копировать страницуКопировать страницу

TCFG (Tangential Damping CFG) уточняет безусловные (отрицательные) предсказания для лучшего согласования с условными (положительными) предсказаниями в процессе сэмплирования. Этот метод улучшает качество выходных данных за счет применения тангенциального демпфирования к безусловному управлению, основываясь на исследовательской работе 2503.18137. Узел изменяет поведение сэмплирования модели, корректируя обработку безусловных предсказаний во время бесклассового управления.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой применяется тангенциальное демпфирование CFG| MODEL| Да| -  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`patched_model`| Модифицированная модель с примененным тангенциальным демпфированием CFG| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TCFG/ru.md)

* * *

**Source fingerprint (SHA-256):** `de6b4deb8a42f05dff90e393bff1e0b4b8ed58887586ca81c236e1a780be5776`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TCFG.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TCFG)

[Пропустить руководство по слоям SD3](https://docs.comfy.org/ru/built-in-nodes/SkipLayerGuidanceSD3)[Установить хуки CLIP](https://docs.comfy.org/ru/built-in-nodes/SetClipHooks)
