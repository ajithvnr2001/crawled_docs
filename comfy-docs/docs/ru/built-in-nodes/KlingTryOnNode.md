---
url: https://docs.comfy.org/ru/built-in-nodes/KlingTryOnNode/
title: \u0412\u0438\u0440\u0442\u0443\u0430\u043b\u044c\u043d\u0430\u044f \u043f\u0440\u0438\u043c\u0435\u0440\u043a\u0430 Kling - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:32.158881+00:00
---

# Виртуальная примерка Kling - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingTryOnNode/

Kling

# Виртуальная примерка Kling - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Оденьте человека в предмет одежды с помощью виртуальной примерки Kling.

Копировать страницуКопировать страницу

Оденьте человека в предмет одежды с помощью виртуальной примерки Kling. Подключите фотографию человека и фотографию одежды, и узел вернёт новое изображение этого человека в этом предмете одежды.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`person_image`| Фотография одного человека, желательно в анфас или в три четверти. Должна быть не менее 300x300 пикселей; изображения со стороной более 2048 пикселей сначала уменьшаются.| IMAGE| Да| N/A  
`garment_image`| Одежда, которую нужно надеть: фотография товара, раскладка (flat lay), манекен или фото на модели. Фото на модели может перенести остальную часть этого наряда. Должна быть не менее 300x300 пикселей. Только одежда; обувь, сумки и аксессуары не поддерживаются.| IMAGE| Да| N/A  
`keep_pose`| Отключите, чтобы разрешить изменение позы для лучшей демонстрации наряда. Расширенный параметр (по умолчанию: True).| BOOLEAN| Да| `True`  
`False`  
`seed`| `seed` управляет тем, должен ли узел повторно запускаться; результаты недетерминированы независимо от значения seed. У этого параметра есть функциональность «управление после генерации» (по умолчанию: 42).| INT| Да| 0 до 2147483647  
  
**Примечание:** Результат имеет тот же размер, что и `person_image`, с ограничением 2048 пикселей по самой длинной стороне. Оба входных изображения загружаются в API Kling, что может занять некоторое время.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Человек, на котором надет предмет одежды.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingTryOnNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `03c2f9f1169ec2de3dd58162f9a7718a9c1f9af584aa63f280a0c4feefb70478`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingTryOnNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingTryOnNode)

[Kling Omni Изображение (Pro)](https://docs.comfy.org/ru/built-in-nodes/KlingOmniProImageNode)[Krea 2 Image](https://docs.comfy.org/ru/built-in-nodes/Krea2ImageNode)
