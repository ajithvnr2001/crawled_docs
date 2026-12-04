---
url: https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen3a/
title: Runway: \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e (Gen3a Turbo) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.797840+00:00
---

# Runway: Изображение в видео (Gen3a Turbo) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen3a/

Runway

# Runway: Изображение в видео (Gen3a Turbo) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Runway Image to Video (Gen3a Turbo) генерирует видео из одного начального кадра с использованием модели Runway Gen3a Turbo.

Копировать страницуКопировать страницу

Узел Runway Image to Video (Gen3a Turbo) генерирует видео из одного начального кадра с использованием модели Runway Gen3a Turbo. Он принимает текстовый запрос и начальный кадр изображения, а затем создаёт видеопоследовательность на основе указанной длительности и соотношения сторон. Генерация обрабатывается удалённо через API Runway. Этот узел помечен как устаревший.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Текстовый запрос для генерации (по умолчанию: "")| STRING| Да| N/A  
`начальный_кадр`| Начальный кадр, используемый для видео| IMAGE| Да| N/A  
`продолжительность`| Длительность сгенерированного видео в секундах (по умолчанию: “5”)| COMBO| Да| `"5"`  
`"10"`  
`соотношение`| Соотношение сторон сгенерированного видео (по умолчанию: “768:1280”)| COMBO| Да| `"768:1280"`  
`"1280:768"`  
`сид`| Случайное зерно для генерации (по умолчанию: 0)| INT| Да| 0 до 4294967295  
  
**Ограничения параметров:**

  * Значение `prompt` должно содержать как минимум один символ (не может быть пустым).
  * `start_frame` принимает одно изображение (максимум 1).
  * `start_frame` не должен превышать 7999 x 7999 пикселей по размерам.
  * `start_frame` должен иметь соотношение сторон от 1:2 до 2:1 (от 0.5 до 2.0).



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированная видеопоследовательность| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RunwayImageToVideoNodeGen3a/ru.md)

* * *

**Source fingerprint (SHA-256):** `ff66cbdfa80aabeaf96d43e7822dd0c700ee027d13fb430a9dc2079e1a23f38e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RunwayImageToVideoNodeGen3a.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RunwayImageToVideoNodeGen3a)

[Runway: Первый-Последний кадр в видео](https://docs.comfy.org/ru/built-in-nodes/RunwayFirstLastFrameNode)[Runway: Изображение в видео (Gen4 Turbo)](https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen4)
