---
url: https://docs.comfy.org/ru/built-in-nodes/ByteDanceCreateImageAsset/
title: ByteDance \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435-\u0410\u043a\u0442\u0438\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:09.733121+00:00
---

# ByteDance Создать Изображение-Актив - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ByteDanceCreateImageAsset/

Bytedance

# ByteDance Создать Изображение-Актив - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создает персональный ассет изображения для сервиса Seedance 2.0 от ByteDance.

Копировать страницуКопировать страницу

Этот узел создает персональный ассет изображения для сервиса Seedance 2.0 от ByteDance. Он загружает входное изображение и регистрирует его в указанной группе ассетов. Если идентификатор группы не указан, в вашем браузере будет запущен процесс проверки реального человека для создания новой группы перед добавлением ассета.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение, которое будет зарегистрировано как персональный ассет.| IMAGE| Да|   
`group_id`| Повторное использование существующего идентификатора группы ассетов Seedance для пропуска повторной проверки человека для одного и того же лица. Оставьте пустым для запуска проверки реального человека в браузере и создания новой группы (по умолчанию: пусто).| STRING| Нет|   
  
**Ограничения изображения:**

  * Ширина изображения должна быть от 300 до 6000 пикселей.
  * Высота изображения должна быть от 300 до 6000 пикселей.
  * Соотношение сторон изображения должно быть от 0,4:1 до 2,5:1.



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`asset_id`| Уникальный идентификатор созданного ассета изображения.| STRING  
`group_id`| Идентификатор группы ассетов. Это будет указанный `group_id` или вновь созданный.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDanceCreateImageAsset/ru.md)

* * *

**Source fingerprint (SHA-256):** `b8b7b4cbbc16a8bb0102982757496ad4e8140bd87155902668c0be0d8b4d3d98`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ByteDanceCreateImageAsset.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ByteDanceCreateImageAsset)

[Bria: восстановление фото](https://docs.comfy.org/ru/built-in-nodes/BriaRestorePhoto)[ByteDance Seedream 5.0 Pro: разделение на слои (устаревшее)](https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedreamLayerSeparationNode)
