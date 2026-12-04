---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVDualCFGGuider/
title: LTXV Dual CFG Guider - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.292890+00:00
---

# LTXV Dual CFG Guider - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVDualCFGGuider/

Guiders

# LTXV Dual CFG Guider - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт объект направляемого сэмплирования (CFG guider) для моделей LTXV-AV.

Копировать страницуКопировать страницу

Этот узел создаёт объект направляемого сэмплирования (CFG guider) для моделей LTXV-AV. Он применяет отдельный масштаб управления к видеочасти и аудиочасти упакованного латента LTXV-AV, позволяя независимо управлять влиянием кондиционирования на каждую модальность. Если оба масштаба равны или латент не содержит отдельных видео- и аудиокомпонентов, вместо этого используется единый общий масштаб.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, используемая при сэмплировании.| MODEL| Да| -  
`positive`| Положительное кондиционирование, к которому нужно направлять генерацию.| CONDITIONING| Да| -  
`negative`| Отрицательное кондиционирование, от которого нужно отводить генерацию.| CONDITIONING| Да| -  
`video_cfg`| Сила управления, применяемая к видеомодальности латента (по умолчанию: 3.0).| FLOAT| Да| 0.0–100.0  
`audio_cfg`| Сила управления, применяемая к аудиомодальности латента (по умолчанию: 7.0).| FLOAT| Да| 0.0–100.0  
  
Примечание. Когда `video_cfg` и `audio_cfg` равны (или очень близки по значению), CFG guider использует это значение как единый масштаб CFG для всего латента. Если латент не является упакованным латентом LTXV-AV, используется только значение `video_cfg`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`guider`| Настроенный CFG guider, который следует передать в узел сэмплера.| GUIDER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVDualCFGGuider/ru.md)

* * *

**Source fingerprint (SHA-256):** `8b5ea32d0e73ab4f9b9f053ac7513d621fcc047e1ff468b6d0b5dd2aa3ff791a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVDualCFGGuider.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVDualCFGGuider)

[Двойной CFG-гуидер модели](https://docs.comfy.org/ru/built-in-nodes/DualModelGuider)[Направление Video Linear CFG](https://docs.comfy.org/ru/built-in-nodes/VideoLinearCFGGuidance)
