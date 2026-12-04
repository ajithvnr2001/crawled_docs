---
url: https://docs.comfy.org/ru/built-in-nodes/VeedCleanVideoAudioNode/
title: VEED \u041e\u0447\u0438\u0441\u0442\u043a\u0430 \u0430\u0443\u0434\u0438\u043e (\u0432 \u0432\u0438\u0434\u0435\u043e) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.832730+00:00
---

# VEED Очистка аудио (в видео) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VeedCleanVideoAudioNode/

Video

# VEED Очистка аудио (в видео) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Удалите фоновый шум из речи в видео с помощью VEED.

Копировать страницуКопировать страницу

Удалите фоновый шум из речи в видео с помощью VEED. Меняется только звуковая дорожка: она заменяется очищенной монофонической речью с частотой дискретизации 48 кГц, тогда как изображение, разрешение и частота кадров остаются прежними. Инструмент предназначен для речи на любом языке; музыка и звуковые эффекты удаляются, а не сохраняются.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео со звуковой дорожкой речи длительностью менее 30 минут. Видео должно иметь аудиодорожку.| VIDEO| Да| До 1799 секунд  
`интенсивность`| Степень удаления шума в речевом сигнале. Меньшие значения сохраняют больше естественного фона помещения за голосом; паузы между словами всегда очищаются полностью, а значения выше значения по умолчанию мало что меняют. (по умолчанию: 0.874)| FLOAT| Да| от 0.0 до 1.0 (шаг 0.001)  
`громкость`| Нормализовать ли громкость речи. `"normalize"` устанавливает её равной `target_lufs`; `"keep input level"` оставляет уровень без изменений. При выборе опции отображаются её параметры. (по умолчанию: `"normalize"`)| DYNAMIC_COMBO| Да| `"normalize"`  
`"keep input level"`  
`target_lufs`| Интегральная громкость очищенной речи в LUFS. Пиковые значения ограничиваются на уровне -1.1 dBTP, поэтому при высоких целевых значениях громкости нормализация останавливается раньше (около -15 LUFS для типичной речи). Доступно, когда `loudness` имеет значение `"normalize"` (по умолчанию: -19.0).| FLOAT| Да| от -40.0 до -8.0 (шаг 0.1)  
  
Узел завершает работу с ошибкой, если клип длиннее 1799 секунд или если в видео отсутствует аудиодорожка.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Входное видео, звуковая дорожка которого заменена очищенной речью.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedCleanVideoAudioNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b8ff533f3ce45691cccd3449596252b0216178fdef0e7e728ccccbc9a8712217`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VeedCleanVideoAudioNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VeedCleanVideoAudioNode)

[LTX Video: увеличение разрешения](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoUpscale)[VEED Fabric 1.0](https://docs.comfy.org/ru/built-in-nodes/VeedFabricNode)
