---
url: https://docs.comfy.org/ru/built-in-nodes/ViggleVideoRemixTransparentNode/
title: Viggle Video Remix (\u041f\u0440\u043e\u0437\u0440\u0430\u0447\u043d\u044b\u0439) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:22.826425+00:00
---

# Viggle Video Remix (Прозрачный) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ViggleVideoRemixTransparentNode/

Viggle

# Viggle Video Remix (Прозрачный) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Viggle Video Remix (Transparent) заменяет основного человека в видео персонажем из изображения с помощью Viggle и возвращает кадры

Копировать страницуКопировать страницу

Узел Viggle Video Remix (Transparent) заменяет основного человека в видео персонажем из изображения с помощью Viggle и возвращает кадры, а также маску персонажа. Используйте Join Image with Alpha и Save WEBM для записи прозрачного видео: выберите кодек VP9 (AV1 отбрасывает альфа-канал) и установите fps равным 25 (по умолчанию 24). Стоимость зависит от длительности результата.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`изображение`| Персонаж, который заменяет основного человека в видео. Одно изображение.| IMAGE| Да| Н/Д  
`видео`| Источник движения. Заменяется только основной (спереди, в центре) человек; остальные остаются. 0.5–60 с, до 100 МБ.| VIDEO| Да| от 0.5 до 60 секунд  
`модель`| V4 сохраняет пропорции и детали персонажа; V3 делает персонажа стройнее, приближая его к человеческим пропорциям (по умолчанию: `"V4"`).| COMBO| Да| `"V3"`  
`"V4"`  
`сид`| Seed определяет, следует ли перезапускать узел; результаты недетерминированы независимо от seed (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Примечание:** Вход изображения должен содержать ровно одно изображение; пакет изображений отклоняется. Видео перед загрузкой преобразуется в MP4 (H.264), нечётные размеры обрезаются до чётных, а видео размером более 100 МБ отклоняется.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображения`| Кадры с частотой 25 fps. Установите fps в Save WEBM на 25; по умолчанию используется 24.| IMAGE  
`маска`| 1 там, где находится фон. Используйте Join Image with Alpha и Save WEBM (только кодек VP9) для прозрачного видео; добавьте Invert Mask перед Image Composite Masked.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixTransparentNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `cb2985704f258f2f755abc152d230da166720a155ea2d8e85704b5da55190b05`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ViggleVideoRemixTransparentNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ViggleVideoRemixTransparentNode)

[Viggle Video Remix](https://docs.comfy.org/ru/built-in-nodes/ViggleVideoRemixNode)[Добавить префикс к тексту](https://docs.comfy.org/ru/built-in-nodes/AddTextPrefix)
