---
url: https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen4/
title: Runway: \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e (Gen4 Turbo) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.845384+00:00
---

# Runway: Изображение в видео (Gen4 Turbo) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen4/

Runway

# Runway: Изображение в видео (Gen4 Turbo) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел “Runway Image to Video (Gen4 Turbo)” генерирует видео из одного начального кадра с помощью модели Gen4 Turbo от Runway.

Копировать страницуКопировать страницу

Узел “Runway Image to Video (Gen4 Turbo)” генерирует видео из одного начального кадра с помощью модели Gen4 Turbo от Runway. Он принимает текстовый запрос и начальное изображение, затем создает видеопоследовательность на основе заданных параметров длительности и соотношения сторон. Узел обрабатывает загрузку начального кадра в API Runway и возвращает сгенерированное видео.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Текстовый запрос для генерации (по умолчанию: пустая строка)| STRING| Да| -  
`начальный_кадр`| Начальный кадр, используемый для видео| IMAGE| Да| -  
`продолжительность`| Длительность видео в секундах (по умолчанию: “5”)| COMBO| Да| `"5"`  
`"10"`  
`соотношение`| Соотношение сторон для генерируемого видео (по умолчанию: “1024:1024”)| COMBO| Да| `"1024:1024"`  
`"1280:720"`  
`"720:1280"`  
`"1920:1080"`  
`"1080:1920"`  
`"2048:1080"`  
`"1080:2048"`  
`сид`| Случайное зерно для генерации (по умолчанию: 0)| INT| Нет| от 0 до 4294967295  
  
**Ограничения параметров:**

  * Изображение `start_frame` должно иметь размеры, не превышающие 7999x7999 пикселей
  * Изображение `start_frame` должно иметь соотношение сторон от 0.5 до 2.0
  * Параметр `prompt` должен содержать хотя бы один символ



## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео на основе входного кадра и запроса| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RunwayImageToVideoNodeGen4/ru.md)

* * *

**Source fingerprint (SHA-256):** `ebb5f1cd5e6bf6e0fcfb4910c774c087980daf9a1987900ad966120608b924e7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RunwayImageToVideoNodeGen4.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RunwayImageToVideoNodeGen4)

[Runway: Изображение в видео (Gen3a Turbo)](https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen3a)[sync.so Lip Sync](https://docs.comfy.org/ru/built-in-nodes/SyncLipSyncNode)
