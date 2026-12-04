---
url: https://docs.comfy.org/ru/built-in-nodes/LumaRay32VideoReframeNode/
title: Luma Ray 3.2 \u0412\u0438\u0434\u0435\u043e \u041f\u0435\u0440\u0435\u0444\u043e\u0440\u043c\u0430\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.911705+00:00
---

# Luma Ray 3.2 Видео Переформатирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaRay32VideoReframeNode/

Luma

# Luma Ray 3.2 Видео Переформатирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел изменяет соотношение сторон существующего видео с помощью Luma Ray 3.2, который заполняет вновь открытые области холста сгенерированным содержимым.

Копировать страницуКопировать страницу

Этот узел изменяет соотношение сторон существующего видео с помощью Luma Ray 3.2, который заполняет вновь открытые области холста сгенерированным содержимым. Исходное видео может быть длиной до 10 секунд, а оплата производится за каждую секунду выходного видео.

## Входные данные

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`видео`| Исходное видео для перекомпоновки. До 10 секунд.| VIDEO| Да| -  
`промпт`| Описывает, как должны быть заполнены вновь открытые области холста.| STRING| Да| -  
`соотношение сторон`| Целевое соотношение сторон для перекомпонованного видео (по умолчанию: “16:9”).| STRING| Да| ”16:9"  
"9:16"  
"1:1"  
"4:3"  
"3:4"  
"21:9”  
`разрешение`| Выходное разрешение перекомпонованного видео (по умолчанию: “720p”).| STRING| Да| ”360p"  
"540p"  
"720p"  
"1080p”  
`seed`| Зерно для воспроизводимой генерации.| INT| Да| -  
  
**Примечание:** Разрешение `1080p` недоступно для вертикальных соотношений сторон (`9:16` и `3:4`) при перекомпоновке.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`видео`| Перекомпонованное видео с новым соотношением сторон и заполненными областями холста.| VIDEO  
`generation_id`| Уникальный идентификатор запроса на генерацию.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32VideoReframeNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `e265f3d5245fb3d56778e4e0e72be7bd05f9a1b5dcb37b71cefe6386b4ba934b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaRay32VideoReframeNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaRay32VideoReframeNode)

[Luma Ray 3.2: Редактирование видео](https://docs.comfy.org/ru/built-in-nodes/LumaRay32VideoEditNode)[LumaVideoNode](https://docs.comfy.org/ru/built-in-nodes/LumaVideoNode)
