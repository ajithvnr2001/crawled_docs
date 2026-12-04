---
url: https://docs.comfy.org/ru/built-in-nodes/VeedCleanAudioNode/
title: VEED \u041e\u0447\u0438\u0441\u0442\u043a\u0430 \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.769350+00:00
---

# VEED Очистка аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VeedCleanAudioNode/

Audio

# VEED Очистка аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Удаляйте фоновый шум из речи с помощью VEED.

Копировать страницуКопировать страницу

Удаляйте фоновый шум из речи с помощью VEED. Инструмент создан для речи на любом языке: шум под голосом очищается, паузы очищаются полностью, а музыка и звуковые эффекты удаляются, а не сохраняются. На выходе — моноаудио 48 кГц.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Запись речи длительностью менее 30 минут.| AUDIO| Да| До 1799 секунд  
`интенсивность`| Насколько сильно удаляется шум под речью. Меньшие значения сохраняют больше фонового шума помещения за голосом; паузы между словами всегда очищаются полностью, а значения выше значения по умолчанию меняют результат незначительно. (по умолчанию: 0.874)| FLOAT| Да| от 0.0 до 1.0 (шаг 0.001)  
`громкость`| Нормализовать ли громкость выхода. `"normalize"` устанавливает выход на `target_lufs`; `"keep input level"` оставляет уровень без изменений. При выборе опции отображаются её параметры. (по умолчанию: `"normalize"`)| DYNAMIC_COMBO| Да| `"normalize"`  
`"keep input level"`  
`target_lufs`| Интегральная громкость выхода в LUFS. Пики ограничиваются на уровне -1.1 dBTP, поэтому при громких целевых значениях нормализация останавливается раньше (около -15 LUFS для типичной речи). Доступно, когда `loudness` имеет значение `"normalize"` (по умолчанию: -19.0).| FLOAT| Да| от -40.0 до -8.0 (шаг 0.1)  
  
Узел завершается с ошибкой, если запись длиннее 1799 секунд.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Очищенная речь в виде моноаудио 48 кГц.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedCleanAudioNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `c85949385109a5d320e52619e9df17c245b19f8f16cc1a0b69a37ae2e7bb5b6d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VeedCleanAudioNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VeedCleanAudioNode)

[Mirelo: видео в SFX](https://docs.comfy.org/ru/built-in-nodes/MireloVideoToSFX)[Музыка Pika](https://docs.comfy.org/ru/built-in-nodes/PikaMusicNode)
