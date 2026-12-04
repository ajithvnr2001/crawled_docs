---
url: https://docs.comfy.org/ru/built-in-nodes/LoraModelLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c LoRA - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.733847+00:00
---

# Загрузить модель LoRA - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoraModelLoader/

Loaders

# Загрузить модель LoRA - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoraModelLoader применяет обученные веса LoRA (низкоранговая адаптация) к диффузионной модели.

Копировать страницуКопировать страницу

Узел LoraModelLoader применяет обученные веса LoRA (низкоранговая адаптация) к диффузионной модели. Он изменяет базовую модель, загружая веса LoRA из обученной модели LoRA и регулируя силу их влияния. Это позволяет настраивать поведение диффузионных моделей без их переобучения с нуля, включая режим обхода, который оставляет веса базовой модели без изменений.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`model`| Диффузионная модель, к которой будет применена LoRA.| MODEL| Да| -  
`lora`| Модель LoRA, применяемая к диффузионной модели.| LORA_MODEL| Да| -  
`strength_model`| Насколько сильно изменять диффузионную модель. Это значение может быть отрицательным (по умолчанию: 1.0).| FLOAT| Да| -100.0 до 100.0  
`bypass`| Если включено, применяет LoRA в режиме обхода без изменения весов базовой модели. Полезно для обучения и когда веса модели выгружены (по умолчанию: False).| BOOLEAN| Да| True или False  
  
**Примечание:** Когда для `strength_model` установлено значение 0, узел возвращает исходную модель без применения каких-либо модификаций LoRA.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Измененная диффузионная модель с примененными весами LoRA.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoraModelLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `81eb2a9b0376fe7453f6e7e422414472e80a3d1b92bb6874b91df6de8aed0d9a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoraModelLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoraModelLoader)

[Загрузка LoRA (Обход, только модель) (для отладки)](https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypassModelOnly)[LTXV Загрузчик аудио-текстового энкодера](https://docs.comfy.org/ru/built-in-nodes/LTXAVTextEncoderLoader)
