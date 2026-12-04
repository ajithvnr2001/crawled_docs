---
url: https://docs.comfy.org/ru/built-in-nodes/CreatifyAurora2AvatarNode/
title: Creatify Aurora 2.0 \u0410\u0432\u0430\u0442\u0430\u0440 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:16.938822+00:00
---

# Creatify Aurora 2.0 Аватар - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreatifyAurora2AvatarNode/

Video

# Creatify Aurora 2.0 Аватар - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Creatify Aurora 2.0 Avatar превращает одну фотографию вместе с речевым или музыкальным фрагментом в видео с говорящим или поющим человеком.

Копировать страницуКопировать страницу

Creatify Aurora 2.0 Avatar превращает одну фотографию вместе с речевым или музыкальным фрагментом в видео с говорящим или поющим человеком. Длительность видео совпадает с длительностью подключённого аудио, и это аудио остаётся неизменным.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Фотография человека для анимации. Не менее 256 пикселей по каждой стороне и соотношение сторон от 1:4 до 4:1; видео сохраняет соотношение сторон фотографии.| IMAGE| Да| -  
`аудио`| Речь или песня, которые управляют движением рта и длительностью видео. До 60 секунд или 14 секунд при `"2k"`; оплата взимается за каждую начатую секунду.| AUDIO| Да| До 60 секунд  
`разрешение`| Разрешение выходного видео (по умолчанию: `"720p"`).| COMBO| Да| `"480p"`  
`"720p"`  
`"1080p"`  
`"2k"`  
`text_prompt`| Сцена, камера, освещение, выражение лица или движение для кадра. Пустое значение оставляет фотографию без изменений (по умолчанию: пустая строка).| STRING| Да| Любой текст  
`сид`| Параметр `seed` управляет тем, будет ли узел запускаться повторно. Результаты недетерминированы независимо от `seed` (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Ограничения:** если фотография меньше 256 пикселей по любой стороне или её соотношение сторон выходит за пределы от 1:4 до 4:1, возникает ошибка. Аудио длиннее лимита для выбранного разрешения отклоняется: 60 секунд в обычном режиме и 14 секунд при `"2k"`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Видео с говорящим или поющим человеком вместе с подключённым аудио.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreatifyAurora2AvatarNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `29c83246ebed4bc7a9f3daf3612cd6f34bf2d5a2f1fde7612614a2da6a5010be`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreatifyAurora2AvatarNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreatifyAurora2AvatarNode)

[Дубляж VEED](https://docs.comfy.org/ru/built-in-nodes/VeedDubbingNode)[Creatify Boreal-H3: референс в видео](https://docs.comfy.org/ru/built-in-nodes/CreatifyBorealH3ReferenceVideoNode)
