---
url: https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageB_Conditioning/
title: StableCascade_\u042d\u0442\u0430\u043f B_\u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:08.730047+00:00
---

# StableCascade_Этап B_Кондиционирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageB_Conditioning/

Stable Cascade

# StableCascade_Этап B_Кондиционирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StableCascadeStageBConditioning подготавливает данные кондиционирования для генерации Stable Cascade Stage B

Копировать страницуКопировать страницу

Узел StableCascade_StageB_Conditioning подготавливает данные кондиционирования для генерации Stable Cascade Stage B, объединяя существующую информацию кондиционирования с априорным латентным представлением, созданным Stage C. Он копирует каждую запись кондиционирования и сохраняет в неё латентные образцы Stage C, чтобы последующие шаги генерации могли использовать эту априорную информацию для более согласованных результатов.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`кондиционирование`| Данные кондиционирования, которые нужно изменить с помощью априорной информации Stage C. Каждая запись в списке копируется и получает образцы Stage C.| CONDITIONING| Да| -  
`стадия_c`| Латентное представление из Stage C. Его значение `samples` используется как априорная информация, добавляемая к кондиционированию.| LATENT| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Изменённые данные кондиционирования со встроенной априорной информацией Stage C.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StableCascade_StageB_Conditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `3154457773465e5b93221b6d83d2064b565cb653403e12e88615652c7832d1e8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StableCascade_StageB_Conditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StableCascade_StageB_Conditioning)

[ConditioningStableAudio](https://docs.comfy.org/ru/built-in-nodes/ConditioningStableAudio)[Кодирование текста CLIP SD3](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeSD3)
