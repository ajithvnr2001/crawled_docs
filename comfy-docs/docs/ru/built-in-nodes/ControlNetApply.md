---
url: https://docs.comfy.org/ru/built-in-nodes/ControlNetApply/
title: \u041f\u0440\u0438\u043c\u0435\u043d\u0438\u0442\u044c ControlNet (\u0423\u0421\u0422\u0410\u0420\u0415\u041b\u041e) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.422464+00:00
---

# Применить ControlNet (УСТАРЕЛО) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ControlNetApply/

Controlnet

# Применить ControlNet (УСТАРЕЛО) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Использование controlNet требует предварительной обработки входных изображений.

Копировать страницуКопировать страницу

Использование controlNet требует предварительной обработки входных изображений. Поскольку стандартные узлы ComfyUI не содержат препроцессоров и моделей controlNet, сначала установите препроцессоры ControlNet [скачать препроцессоры здесь](https://github.com/Fannovel16/comfy_controlnet_preprocessors) и соответствующие модели controlNet.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`positive`| Положительные данные conditioning, поступают из CLIP Text Encoder или других источников conditioning| `CONDITIONING`  
`negative`| Отрицательные данные conditioning, поступают из CLIP Text Encoder или других источников conditioning| `CONDITIONING`  
`control_net`| Применяемая модель controlNet, обычно поступает из узла ControlNet Loader| `CONTROL_NET`  
`изображение`| Изображение для применения controlNet, должно быть обработано препроцессором| `IMAGE`  
`vae`| Входные данные модели VAE| `VAE`  
`сила`| Управляет силой корректировок сети, диапазон значений 0~~10\. Рекомендуемые значения находятся в пределах 0.5~~ 1.5. Меньшие значения дают модели больше свободы, большие значения накладывают более строгие ограничения. Слишком высокие значения могут привести к появлению странных изображений. Вы можете тестировать и корректировать это значение для точной настройки влияния управляющей сети.| `FLOAT`  
`start_percent`| Значение 0.000~1.000, определяет момент начала применения controlNet в процентах. Например, 0.2 означает, что управление ControlNet начнет влиять на генерацию изображения на 20% процесса диффузии| `FLOAT`  
`end_percent`| Значение 0.000~1.000, определяет момент прекращения применения controlNet в процентах. Например, 0.8 означает, что управление ControlNet перестанет влиять на генерацию изображения на 80% процесса диффузии| `FLOAT`  
  
### Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`positive`| Положительные данные conditioning, обработанные ControlNet, могут быть переданы на следующий узел ControlNet или K Sampler| `CONDITIONING`  
`negative`| Отрицательные данные conditioning, обработанные ControlNet, могут быть переданы на следующий узел ControlNet или K Sampler| `CONDITIONING`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ControlNetApply/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ControlNetApply.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ControlNetApply)

[TextEncodeBooguEdit](https://docs.comfy.org/ru/built-in-nodes/TextEncodeBooguEdit)[Применить ControlNet](https://docs.comfy.org/ru/built-in-nodes/ControlNetApplyAdvanced)
