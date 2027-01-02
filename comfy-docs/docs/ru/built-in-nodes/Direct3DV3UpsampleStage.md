---
url: https://docs.comfy.org/ru/built-in-nodes/Direct3DV3UpsampleStage/
title: \u042d\u0442\u0430\u043f \u0430\u043f\u0441\u0435\u043c\u043f\u043b\u0438\u043d\u0433\u0430 Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:21.117377+00:00
---

# Этап апсемплинга Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Direct3DV3UpsampleStage/

Direct3d V3

# Этап апсемплинга Direct3D-V3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Direct3D-V3 Upsample Stage настраивает следующий этап каскада на основе сэмплированного латента предыдущего этапа: он декодирует латент и выполняет

Копировать страницуКопировать страницу

Узел Direct3D-V3 Upsample Stage настраивает следующий этап каскада на основе сэмплированного латента предыдущего этапа: он декодирует латент и выполняет вокселизацию сетки с более высоким разрешением, повторно используя признаки изображения первого этапа.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`позитивный`| Положительный кондиционинг предыдущего этапа.| CONDITIONING| Да| Н/Д  
`сэмплы`| Сэмплированный латент предыдущего этапа.| LATENT| Да| Н/Д  
`разрешение`| SDF-сетка этого этапа; используйте модель с тем же разрешением (по умолчанию: `"1024"`).| COMBO| Да| `"1024"`  
`"1536"`  
  
**Примечание:** Вход `positive` должен поступать от узла Direct3D-V3 Conditioning или предыдущего Upsample Stage, иначе узел выдаст ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`положительный`| Положительный кондиционинг для этого этапа.| CONDITIONING  
`отрицательный`| Отрицательный кондиционинг для этого этапа.| CONDITIONING  
`LATENT`| Латент, сгенерированный для этого этапа, для подачи в сэмплер; сэмплированный латент подаётся в следующий Upsample Stage.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3UpsampleStage/ru.md)

* * *

**Source fingerprint (SHA-256):** `2cde6240d7960bac894d1783dffb9397108798f4e68ab4f79cd3fce62808dff7`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Direct3DV3UpsampleStage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Direct3DV3UpsampleStage)

[Кондиционирование Direct3D-V3](https://docs.comfy.org/ru/built-in-nodes/Direct3DV3Conditioning)[Empty Ace Step 1.5 Latent Audio](https://docs.comfy.org/ru/built-in-nodes/EmptyAceStep1.5LatentAudio)
