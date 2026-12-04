---
url: https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncAudioToVideoNode/
title: Kling \u0441\u0438\u043d\u0445\u0440\u043e\u043d\u0438\u0437\u0430\u0446\u0438\u044f \u0433\u0443\u0431 \u0432 \u0432\u0438\u0434\u0435\u043e \u0441 \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:31.236364+00:00
---

# Kling синхронизация губ в видео с аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncAudioToVideoNode/

Kling

# Kling синхронизация губ в видео с аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Kling Lip Sync Audio to Video синхронизирует движения губ в видеофайле с аудиосодержимым аудиофайла.

Копировать страницуКопировать страницу

Узел Kling Lip Sync Audio to Video синхронизирует движения губ в видеофайле с аудиосодержимым аудиофайла. Этот узел анализирует голосовые паттерны в аудио и корректирует мимику в видео, чтобы создать реалистичную синхронизацию губ. Для процесса требуются как видео, содержащее отчётливо различимое лицо, так и аудиофайл с чётко различимым вокалом.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видеофайл, содержащий лицо, для которого требуется синхронизация губ| VIDEO| Да| -  
`аудио`| Аудиофайл, содержащий вокал для синхронизации с видео| AUDIO| Да| -  
`язык голоса`| Язык голоса в аудиофайле (по умолчанию: “en”)| COMBO| Да| `"en"`  
`"zh"`  
`"es"`  
`"fr"`  
`"de"`  
`"it"`  
`"pt"`  
`"pl"`  
`"tr"`  
`"ru"`  
`"nl"`  
`"cs"`  
`"ar"`  
`"ja"`  
`"hu"`  
`"ko"`  
  
**Важные ограничения:**

  * Размер аудиофайла не должен превышать 5 МБ
  * Размер видеофайла не должен превышать 100 МБ
  * Размеры видео должны быть от 720px до 1920px по высоте/ширине
  * Длительность видео должна быть от 2 до 10 секунд
  * Аудио должно содержать чётко различимый вокал
  * Видео должно содержать отчётливо различимое лицо



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Обработанное видео с синхронизированными движениями губ| VIDEO  
`video_id`| Уникальный идентификатор обработанного видео| STRING  
`duration`| Длительность обработанного видео| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingLipSyncAudioToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `2f88af3191ac4f9c5c9fa1aaa5b744a12620b66e55a1fe0ab16b8b3b61110128`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingLipSyncAudioToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingLipSyncAudioToVideoNode)

[Kling: изображение (первый кадр) в видео с аудио](https://docs.comfy.org/ru/built-in-nodes/KlingImageToVideoWithAudio)[Kling Синхронизация губ в видео с текстом](https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncTextToVideoNode)
