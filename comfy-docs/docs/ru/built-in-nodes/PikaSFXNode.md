---
url: https://docs.comfy.org/ru/built-in-nodes/PikaSFXNode/
title: Pika SFX - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.613373+00:00
---

# Pika SFX - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PikaSFXNode/

Audio

# Pika SFX - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует звуковой эффект по текстовому описанию с помощью Pika.

Копировать страницуКопировать страницу

Этот узел генерирует звуковой эффект по текстовому описанию с помощью Pika. Опишите звук и его продолжительность, и узел вернёт аудиоклип.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Каким должен быть звуковой эффект. Не должен быть пустым. По умолчанию: "" (пустая строка).| STRING| Да| от 1 до 4000 символов  
`длительность`| Длительность звукового эффекта в секундах. По умолчанию: 5.0.| FLOAT| Да| от 1.0 до 20.0 (шаг: 0.1)  
`сид`| Сид для сэмплирования. По умолчанию: 42.| INT| Да| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Сгенерированный звуковой эффект.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PikaSFXNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `a1dcd374d158009aceae2aecd87ed08f8105bff7db75160a99e8624be9459dfa`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PikaSFXNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PikaSFXNode)

[Музыка Pika](https://docs.comfy.org/ru/built-in-nodes/PikaMusicNode)[Sonilo Music 1.5](https://docs.comfy.org/ru/built-in-nodes/SoniloMusic15)
