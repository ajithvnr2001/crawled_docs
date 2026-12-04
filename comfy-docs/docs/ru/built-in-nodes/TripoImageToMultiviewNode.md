---
url: https://docs.comfy.org/ru/built-in-nodes/TripoImageToMultiviewNode/
title: Tripo: \u0418\u0437 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u0432 \u043c\u0443\u043b\u044c\u0442\u0438\u0440\u0430\u043a\u0443\u0440\u0441 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:14.260121+00:00
---

# Tripo: Из изображения в мультиракурс - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoImageToMultiviewNode/

Tripo

# Tripo: Из изображения в мультиракурс - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт фронтальный, левый, задний и правый виды объекта из одного входного изображения с помощью Tripo API.

Копировать страницуКопировать страницу

Создаёт фронтальный, левый, задний и правый виды объекта из одного входного изображения с помощью Tripo API. Изображение загружается, запускается задача многовидовой генерации, состояние которой периодически проверяется до завершения, после чего четыре полученных вида возвращаются вместе с ID задачи. Это платная задача, стоимость которой составляет примерно 0,10 доллара США.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Исходное изображение объекта, из которого Tripo генерирует фронтальный, левый, задний и правый виды. Для запроса используется только одно изображение, даже если передан батч.| IMAGE| Да| Одно изображение  
  
Примечание: Узел вызывает облачный API Tripo и ждёт завершения задачи генерации. Обычно задача занимает около 25 секунд. Аутентификация выполняется автоматически через скрытые входы узла, поэтому в рабочем процессе не нужно указывать API-ключ Tripo. Узел требует наличия всех четырёх URL-адресов видов в ответе Tripo (`front_view_url`, `left_view_url`, `back_view_url`, `right_view_url`); если какой-либо вид отсутствует, выполнение завершается с ошибкой.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`multiview task_id`| Идентификатор задачи, возвращаемый Tripo для запроса на генерацию многовидового изображения. Его можно использовать для ссылки на завершённую задачу, например при уточнении видов с помощью Tripo: Edit Multiview.| MULTIVIEW_TASK_ID  
`front`| Сгенерированный фронтальный вид объекта.| IMAGE  
`left`| Сгенерированный левый вид объекта.| IMAGE  
`back`| Сгенерированный задний вид объекта.| IMAGE  
`right`| Сгенерированный правый вид объекта.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoImageToMultiviewNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `7e96d327940f1f09a3e84031c773c1439380f20afae49c79fd4350fcf0aba5da`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoImageToMultiviewNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoImageToMultiviewNode)

[Tripo: Из изображения в модель](https://docs.comfy.org/ru/built-in-nodes/TripoImageToModelNodeV2)[Tripo: Импорт модели](https://docs.comfy.org/ru/built-in-nodes/TripoImportModelNode)
