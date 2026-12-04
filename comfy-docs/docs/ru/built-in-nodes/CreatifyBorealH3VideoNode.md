---
url: https://docs.comfy.org/ru/built-in-nodes/CreatifyBorealH3VideoNode/
title: Creatify Boreal-H3 \u0412\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.153290+00:00
---

# Creatify Boreal-H3 Видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreatifyBorealH3VideoNode/

Video

# Creatify Boreal-H3 Видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Creatify Boreal-H3 Video преобразует текстовый промпт в видео со звуком, используя дообученную H3-модель Creatify, созданную для видеорекламы.

Копировать страницуКопировать страницу

Creatify Boreal-H3 Video преобразует текстовый промпт в видео со звуком, используя дообученную H3-модель Creatify, созданную для видеорекламы. Подключите первый кадр, чтобы анимировать неподвижное изображение, и при необходимости последний кадр, чтобы завершить ролик на выбранном изображении.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`запрос`| Текстовый промпт, описывающий видео. Должен содержать хотя бы один непробельный символ.| STRING| Да| Любой непустой текст  
`первый кадр`| Изображение, с которого начинается видео. Если оно подключено, оставляйте `aspect_ratio` в значении `"auto"`, чтобы видео соответствовало изображению.| IMAGE| Нет| -  
`последний кадр`| Изображение, на котором заканчивается видео. Требует подключенного `first_frame`.| IMAGE| Нет| -  
`разрешение`| Разрешение выходного видео (по умолчанию: `"768p"`).| COMBO| Да| `"768p"`  
`"1088p"`  
`"2k"`  
`aspect_ratio`| Соотношение сторон выходного видео. `"auto"` соответствует первому кадру, если он подключен; в этом случае оставляйте значение `"auto"` (по умолчанию: `"auto"`).| COMBO| Да| `"auto"`  
`"16:9"`  
`"9:16"`  
`"1:1"`  
`"4:3"`  
`"3:4"`  
`длительность`| Длительность видео в секундах (по умолчанию: 5). При `"2k"` максимум составляет 14 секунд.| INT| Да| от 1 до 15 (шаг 1)  
`улучшение промпта`| Как Creatify переписывает промпт перед рендерингом: `"auto"` и `"ads"` превращают его в промпт для видеорекламы и могут добавлять озвучиваемые реплики, `"general"` переписывает его для любого другого видео, `"none"` рендерит его как есть (по умолчанию: `"auto"`).| COMBO| Да| `"auto"`  
`"ads"`  
`"general"`  
`"none"`  
`сид`| Сид определяет, будет ли узел выполняться повторно. В Boreal-H3 сид не передается, поэтому повторный запуск с теми же входными данными может создать другое видео (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Ограничения:** при наличии `first_frame` соотношение сторон всегда берется из изображения, поэтому любое другое значение `aspect_ratio` вызывает ошибку. `last_frame` без `first_frame` отклоняется, а `duration` больше 14 секунд отклоняется при `"2k"`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Сгенерированное видео со звуком.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreatifyBorealH3VideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `535bcbeced69cffd4d0edca04f30dd00dac4ec728cd8eb638b4f9d9af8448336`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreatifyBorealH3VideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreatifyBorealH3VideoNode)

[Creatify Boreal-H3: референс в видео](https://docs.comfy.org/ru/built-in-nodes/CreatifyBorealH3ReferenceVideoNode)[Pruna P-Video-2 Pro Avatar](https://docs.comfy.org/ru/built-in-nodes/PrunaAvatarNode)
