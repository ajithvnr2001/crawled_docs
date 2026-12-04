---
url: https://docs.comfy.org/ru/built-in-nodes/VideoLinearCFGGuidance/
title: \u041d\u0430\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 Video Linear CFG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.419352+00:00
---

# Направление Video Linear CFG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VideoLinearCFGGuidance/

Guiders

# Направление Video Linear CFG - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VideoLinearCFGGuidance применяет линейную шкалу направляющего воздействия (conditioning guidance) к видеомодели

Копировать страницуКопировать страницу

Узел VideoLinearCFGGuidance применяет линейную шкалу направляющего воздействия (conditioning guidance) к видеомодели, регулируя влияние обусловленных и необусловленных компонентов в заданном диапазоне. Это обеспечивает динамический контроль над процессом генерации, позволяя точно настраивать выходные данные модели в зависимости от желаемого уровня обусловленности.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`модель`| Параметр model представляет видеомодель, к которой будет применено линейное CFG-направление. Он необходим для определения базовой модели, которая будет модифицирована с помощью шкалы направляющего воздействия.| MODEL  
`мин_cfg`| Параметр min_cfg задает минимальную шкалу направляющего воздействия, которая будет применена, и служит начальной точкой для линейной регулировки шкалы. Он играет ключевую роль в определении нижней границы шкалы направляющего воздействия, влияя на выходные данные модели.| `FLOAT`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`модель`| Выходные данные представляют собой модифицированную версию входной модели с примененной линейной шкалой CFG-направления. Эта скорректированная модель способна генерировать результаты с различной степенью обусловленности в зависимости от заданной шкалы направляющего воздействия.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoLinearCFGGuidance/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VideoLinearCFGGuidance.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VideoLinearCFGGuidance)

[LTXV Dual CFG Guider](https://docs.comfy.org/ru/built-in-nodes/LTXVDualCFGGuider)[Направление Video Triangle CFG](https://docs.comfy.org/ru/built-in-nodes/VideoTriangleCFGGuidance)
