---
url: https://docs.comfy.org/ru/built-in-nodes/Mahiro/
title: Mahiro \u043d\u0430\u0441\u0442\u043e\u043b\u044c\u043a\u043e \u043c\u0438\u043b\u0430, \u0447\u0442\u043e \u0437\u0430\u0441\u043b\u0443\u0436\u0438\u0432\u0430\u0435\u0442 \u043b\u0443\u0447\u0448\u0435\u0439 \u0444\u0443\u043d\u043a\u0446\u0438\u0438 \u0440\u0443\u043a\u043e\u0432\u043e\u0434\u0441\u0442\u0432\u0430!! (\u3002\u30fb\u03c9\u30fb\u3002) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.102911+00:00
---

# Mahiro настолько мила, что заслуживает лучшей функции руководства!! (。・ω・。) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Mahiro/

Experimental

# Mahiro настолько мила, что заслуживает лучшей функции руководства!! (。・ω・。) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Mahiro изменяет функцию управления (guidance), чтобы она больше фокусировалась на направлении позитивного промпта

Копировать страницуКопировать страницу

Узел Mahiro изменяет функцию управления (guidance), чтобы она больше фокусировалась на направлении позитивного промпта, а не на разнице между позитивным и негативным промптами. Он создает модифицированную модель, которая применяет пользовательский подход к масштабированию управления, используя косинусное сходство между нормализованными условными и безусловными результатами шумоподавления. Этот экспериментальный узел помогает направить генерацию более точно в сторону заданного направления позитивного промпта.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой будет применена модифицированная функция управления| MODEL| Да|   
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`patched_model`| Модифицированная модель с примененной функцией управления Mahiro| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Mahiro/ru.md)

* * *

**Source fingerprint (SHA-256):** `8b4a73cfa488f97d87e5a18d5ab30765055b5d5a66c6c2f1a5f016eed2af0300`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Mahiro.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Mahiro)

[Извлечь и сохранить LoRA](https://docs.comfy.org/ru/built-in-nodes/LoraSave)[PerpNeg (УСТАРЕЛО из-за PerpNegGuider)](https://docs.comfy.org/ru/built-in-nodes/PerpNeg)
