---
url: https://docs.comfy.org/ru/built-in-nodes/DiffControlNetLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c ControlNet (\u0434\u0438\u0444\u0444) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.665206+00:00
---

# Загрузить модель ControlNet (дифф) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DiffControlNetLoader/

Loaders

# Загрузить модель ControlNet (дифф) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/controlnet, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/controlnet`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел DiffControlNetLoader предназначен для загрузки дифференциальных управляющих сетей (control networks) — специализированных моделей, которые могут изменять поведение другой модели на основе спецификаций управляющей сети. Этот узел позволяет динамически настраивать поведение моделей путем применения дифференциальных управляющих сетей, что упрощает создание настраиваемых выходных данных моделей.

## Входные данные

Поле| Описание| Comfy dtype  
---|---|---  
`модель`| Базовая модель, к которой будет применена дифференциальная управляющая сеть, что позволяет настраивать поведение модели.| `MODEL`  
`название_control_net`| Определяет конкретную дифференциальную управляющую сеть, которая будет загружена и применена к базовой модели для изменения ее поведения.| `COMBO[STRING]`  
  
## Выходные данные

Поле| Описание| Comfy dtype  
---|---|---  
`control_net`| Дифференциальная управляющая сеть, которая была загружена и готова к применению к базовой модели для изменения поведения.| `CONTROL_NET`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DiffControlNetLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DiffControlNetLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DiffControlNetLoader)

[Загрузить кондиционирование](https://docs.comfy.org/ru/built-in-nodes/ConditioningLoader)[Загрузчик диффузоров](https://docs.comfy.org/ru/built-in-nodes/DiffusersLoader)
