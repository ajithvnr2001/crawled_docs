---
url: https://docs.comfy.org/ru/built-in-nodes/PixverseV6FirstLastFrameNode/
title: PixVerse V6: \u0438\u0437 \u043f\u0435\u0440\u0432\u043e\u0433\u043e \u0438 \u043f\u043e\u0441\u043b\u0435\u0434\u043d\u0435\u0433\u043e \u043a\u0430\u0434\u0440\u0430 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:49.229903+00:00
---

# PixVerse V6: из первого и последнего кадра в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PixverseV6FirstLastFrameNode/

Pixverse

# PixVerse V6: из первого и последнего кадра в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

PixVerse V6 First-Last-Frame to Video создаёт видео, которое выполняет переход от первого кадра к последнему с помощью PixVerse

Копировать страницуКопировать страницу

PixVerse V6 First-Last-Frame to Video создаёт видео, которое выполняет переход от первого кадра к последнему с помощью PixVerse, при необходимости с нативной аудиодорожкой. Два предоставленных изображения отправляются в PixVerse API, который создаёт видео перехода и возвращает его в виде видеофайла. В выходном видео сохраняется соотношение сторон первого кадра.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`first_frame`| Начальное изображение видео.| IMAGE| Да| —  
`last_frame`| Конечное изображение видео.| IMAGE| Да| —  
`model`| Модель и настройки генерации. Выбирает модель PixVerse и показывает её параметры генерации.| DYNAMIC_COMBO| Да| ”PixVerse V6”  
  
### Входы PixVerse V6

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Промпт, описывающий переход.| STRING| Да| До 5000 символов  
`quality`| Разрешение выходного видео. Задаёт длинную сторону: 360p — 640px, 540p — 1024px, 720p — 1280px, 1080p — 1920px. (по умолчанию: 720p)| COMBO| Да| ”360p"  
"540p"  
"720p"  
"1080p”  
`duration_seconds`| Длительность создаваемого видео в секундах. (по умолчанию: 5)| INT| Да| от 1 до 15  
`generate_audio`| Создавать нативную аудиодорожку вместе с видео. (по умолчанию: true)| BOOLEAN| Да| true  
false  
`seed`| Seed для генерации видео. PixVerse записывает его, но не воспроизводит по нему запуск. (по умолчанию: 42)| INT| Да| от 0 до 2147483647  
`negative_prompt`| Необязательное текстовое описание нежелательных элементов в видео.| STRING| Нет| До 2048 символов  
`style`| Необязательный визуальный стиль, применяемый ко всему видео. (по умолчанию: none)| COMBO| Нет| Доступно несколько вариантов (по умолчанию: “none”)  
  
Примечание. Промпт не должен быть пустым после удаления пробелов и ограничен 5000 символами. Негативный промпт, если он указан, ограничен 2048 символами. Длительность должна быть от 1 до 15 секунд. Выходное видео сохраняет соотношение сторон первого кадра.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Созданное видео, которое выполняет переход от первого кадра к последнему, включая аудиодорожку, когда `generate_audio` включён.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PixverseV6FirstLastFrameNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `cdb5e45e9de2b429b9d43bbff90b6529af246911ecae8c2809c8abd539101aaa`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PixverseV6FirstLastFrameNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PixverseV6FirstLastFrameNode)

[PixVerse V6: продление видео](https://docs.comfy.org/ru/built-in-nodes/PixverseV6ExtendVideoNode)[PixVerse V6 Fusion (референсы в видео)](https://docs.comfy.org/ru/built-in-nodes/PixverseV6FusionVideoNode)
