---
url: https://docs.comfy.org/ru/built-in-nodes/HypernetworkLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a hypernetwork - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:27.165963+00:00
---

# Загрузчик hypernetwork - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HypernetworkLoader/

Loaders

# Загрузчик hypernetwork - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/hypernetworks, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/hypernetworks`, а также считывает модели из дополнительных путей, настроенных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел HypernetworkLoader предназначен для расширения или изменения возможностей заданной модели путем применения гиперсети. Он загружает указанную гиперсеть и применяет её к модели, потенциально изменяя её поведение или производительность в зависимости от параметра силы. Этот процесс позволяет динамически корректировать архитектуру или параметры модели, обеспечивая более гибкие и адаптивные системы ИИ.

## Входные данные

Поле| Описание| Тип Comfy  
---|---|---  
`модель`| Базовая модель, к которой будет применена гиперсеть, определяющая архитектуру, подлежащую расширению или модификации.| `MODEL`  
`название_hypernetwork`| Название гиперсети, которая будет загружена и применена к модели, влияющее на изменённое поведение или производительность модели.| `COMBO[STRING]`  
`сила`| Скалярный коэффициент, регулирующий интенсивность воздействия гиперсети на модель, позволяющий точно настраивать изменения.| `FLOAT`  
  
## Выходные данные

Поле| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель после применения гиперсети, демонстрирующая влияние гиперсети на исходную модель.| `MODEL`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HypernetworkLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HypernetworkLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HypernetworkLoader)

[Загрузчик GLIGEN](https://docs.comfy.org/ru/built-in-nodes/GLIGENLoader)[Загрузчик checkpoint только для изображения (модель img2vid)](https://docs.comfy.org/ru/built-in-nodes/ImageOnlyCheckpointLoader)
