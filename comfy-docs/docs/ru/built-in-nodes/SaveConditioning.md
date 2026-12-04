---
url: https://docs.comfy.org/ru/built-in-nodes/SaveConditioning/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:03.081973+00:00
---

# Сохранить кондиционирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveConditioning/

Conditioning

# Сохранить кондиционирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел сохраняет один conditioning в папку output в виде файла safetensors.

Копировать страницуКопировать страницу

Этот узел сохраняет один conditioning в папку output в виде файла safetensors. Сохранённый файл можно переместить в папку models/embeddings и позже загрузить с помощью Load Conditioning, например чтобы пропустить текстовый энкодер. Узел передаёт conditioning без изменений, поэтому его по-прежнему можно использовать позже в рабочем процессе.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`conditioning`| Conditioning для сохранения. Поддерживается только одна запись conditioning.| CONDITIONING| Да| -  
`filename_prefix`| Префикс, используемый для формирования имени выходного файла. Файл записывается в папку output с добавленным числовым счётчиком. По умолчанию: `conditioning/ComfyUI`| STRING| Да| -  
  
**Примечания:**

  * Если вход `conditioning` содержит более одной записи (например, после объединения conditioning), узел выдаёт ошибку: “Save Conditioning supports a single conditioning entry, save it before combining.”
  * Опции conditioning, которые являются тензорами, списками/кортежами тензоров, булевыми значениями, целыми числами, числами с плавающей запятой или строками, сохраняются вместе с conditioning. Опции со значением `None` пропускаются. Любой другой тип опции вызывает ошибку с сообщением о том, что опцию невозможно сохранить.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`conditioning`| Тот же conditioning, который был передан на вход, без изменений.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `07b7d2be5262c4782f237138d034b130322507e62ae8775b9c94634df8e7a3fa`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveConditioning)

[ReferenceTimbreAudio](https://docs.comfy.org/ru/built-in-nodes/ReferenceTimbreAudio)[Применить SeedVR2 Conditioning](https://docs.comfy.org/ru/built-in-nodes/SeedVR2Conditioning)
