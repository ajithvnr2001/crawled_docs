---
url: https://docs.comfy.org/ru/built-in-nodes/LumaVideoNode/
title: LumaVideoNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:39.120973+00:00
---

# LumaVideoNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaVideoNode/

Luma

# LumaVideoNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует видео синхронно на основе текстового запроса и настроек вывода.

Копировать страницуКопировать страницу

Генерирует видео синхронно на основе текстового запроса и настроек вывода. Этот узел создает видеоконтент, используя текстовые описания и различные параметры генерации, и выдает готовый видеофайл после завершения процесса генерации. **Примечание:** В исходном коде этот узел помечен как устаревший. Luma удаляет эндпоинты, вызываемые этим узлом, 24 октября 2026 года, поэтому вместо него используйте узлы Luma Ray 3.2.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Запрос для генерации видео (по умолчанию: пустая строка). Должен содержать не менее 3 символов.| STRING| Да| -  
`model`| Модель генерации видео для использования.| COMBO| Да| `"ray-1-6"`  
`"ray-2"`  
`aspect_ratio`| Соотношение сторон для генерируемого видео (по умолчанию: “16:9”).| COMBO| Да| `"16:9"`  
`"9:16"`  
`"1:1"`  
`"4:3"`  
`"3:4"`  
`"21:9"`  
`"9:21"`  
`resolution`| Разрешение выходного видео (по умолчанию: “540p”). Этот параметр игнорируется при использовании модели `ray-1-6`.| COMBO| Да| `"540p"`  
`"720p"`  
`"1080p"`  
`duration`| Длительность генерируемого видео. Этот параметр игнорируется при использовании модели `ray-1-6`.| COMBO| Да| `"5s"`  
`"9s"`  
`loop`| Должно ли видео зацикливаться (по умолчанию: False).| BOOLEAN| Да| -  
`seed`| Сид для определения необходимости повторного запуска узла; фактические результаты недетерминированы независимо от сида (по умолчанию: 0).| INT| Да| от 0 до 18446744073709551615  
`luma_concepts`| Необязательные концепции камеры для управления движением камеры через узел Luma Concepts.| CUSTOM| Нет| -  
  
**Примечание:** При использовании модели `ray-1-6` параметры `duration` и `resolution` автоматически игнорируются и не влияют на генерацию.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `86ebb2d035d35f142709546566d1041b66765ae3e0c2751e71c05df138a5ecf2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaVideoNode)

[Luma Ray 3.2 Видео Переформатирование](https://docs.comfy.org/ru/built-in-nodes/LumaRay32VideoReframeNode)[MiniMax H3 Context IR (Улучшение промпта)](https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03ContextIRNode)
