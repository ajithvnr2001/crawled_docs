---
url: https://docs.comfy.org/ru/built-in-nodes/IdeogramV4/
title: Ideogram V4 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:27.793190+00:00
---

# Ideogram V4 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/IdeogramV4/

Ideogram

# Ideogram V4 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует изображения с использованием модели Ideogram 4.0 на основе текстового запроса.

Копировать страницуКопировать страницу

Генерирует изображения с использованием модели Ideogram 4.0 на основе текстового запроса. Этот узел отправляет ваше текстовое описание в API Ideogram и возвращает сгенерированное изображение в виде выходного тензора.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`запрос`| Текстовый запрос для генерации изображения.| STRING| Да| Без ограничений  
`разрешение`| Разрешение сгенерированного изображения. По умолчанию: “Auto” — модель сама выбирает оптимальное разрешение.| COMBO| Да| `"Auto"`  
`"2048x2048 (1:1)"`  
`"1440x2880 (1:2)"`  
`"2880x1440 (2:1)"`  
`"1664x2496 (2:3)"`  
`"2496x1664 (3:2)"`  
`"1792x2240 (4:5)"`  
`"2240x1792 (5:4)"`  
`"1440x2560 (9:16)"`  
`"2560x1440 (16:9)"`  
`"1600x2560 (5:8)"`  
`"2560x1600 (8:5)"`  
`"1728x2304 (3:4)"`  
`"2304x1728 (4:3)"`  
`"1296x3168 (9:22)"`  
`"3168x1296 (22:9)"`  
`"1152x2944 (9:23)"`  
`"2944x1152 (23:9)"`  
`"1248x3328 (3:8)"`  
`"3328x1248 (8:3)"`  
`"1280x3072 (5:12)"`  
`"3072x1280 (12:5)"`  
`скорость_рендеринга`| Управляет балансом между скоростью генерации и качеством. По умолчанию: “DEFAULT”.| COMBO| Да| `"DEFAULT"`  
`"TURBO"`  
`"QUALITY"`  
`seed`| Сид для воспроизводимой генерации. По умолчанию: 0.| INT| Да| Мин: 0  
Макс: 2147483647  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Сгенерированное изображение в виде тензора.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/IdeogramV4/ru.md)

* * *

**Source fingerprint (SHA-256):** `47a486824211d34b9109c5038b0b094d192c4e243c0a6c4ceab13af3bdabe6e4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/IdeogramV4.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/IdeogramV4)

[Ideogram V3](https://docs.comfy.org/ru/built-in-nodes/IdeogramV3)[Kling 4.0: изображение](https://docs.comfy.org/ru/built-in-nodes/Kling4ImageNode)
