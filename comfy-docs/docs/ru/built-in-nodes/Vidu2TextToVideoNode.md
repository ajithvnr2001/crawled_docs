---
url: https://docs.comfy.org/ru/built-in-nodes/Vidu2TextToVideoNode/
title: Vidu2 \u0413\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u0442\u0435\u043a\u0441\u0442\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.065855+00:00
---

# Vidu2 Генерация видео по тексту - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Vidu2TextToVideoNode/

Vidu

# Vidu2 Генерация видео по тексту - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu2 Text-to-Video Generation создаёт видео из текстового описания.

Копировать страницуКопировать страницу

Узел Vidu2 Text-to-Video Generation создаёт видео из текстового описания. Он подключается к внешнему API для генерации видеоконтента на основе вашего промпта, позволяя управлять длительностью видео, визуальным стилем и форматом.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| ИИ-модель, используемая для генерации видео. В настоящее время доступна только одна модель.| COMBO| Да| `"viduq2"`  
`prompt`| Текстовое описание для генерации видео, максимальная длина — 2000 символов.| STRING| Да| -  
`duration`| Длительность создаваемого видео в секундах. Значение можно регулировать с помощью ползунка (по умолчанию: 5).| INT| Нет| 1–10  
`seed`| Число, используемое для управления случайностью генерации и обеспечивающее воспроизводимость результатов. Его можно контролировать после генерации (по умолчанию: 1).| INT| Нет| 0–2147483647  
`aspect_ratio`| Пропорциональное соотношение между шириной и высотой видео.| COMBO| Нет| `"16:9"`  
`"9:16"`  
`"3:4"`  
`"4:3"`  
`"1:1"`  
`resolution`| Пиксельные размеры создаваемого видео. Это расширенный параметр.| COMBO| Нет| `"720p"`  
`"1080p"`  
`background_music`| Добавлять ли фоновую музыку к создаваемому видео (по умолчанию: False). Это расширенный параметр.| BOOLEAN| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu2TextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `27b7c05ae1b3b23d07e775f67474ecef1ffc0bd8240f4aa2219e15949d854f27`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Vidu2TextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Vidu2TextToVideoNode)

[Vidu2 Генерация видео по начальному и конечному кадрам](https://docs.comfy.org/ru/built-in-nodes/Vidu2StartEndToVideoNode)[Vidu Q3: генерация видео из изображения](https://docs.comfy.org/ru/built-in-nodes/Vidu3ImageToVideoNode)
