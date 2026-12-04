---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3RealisticImage/
title: Recraft Style - \u0420\u0435\u0430\u043b\u0438\u0441\u0442\u0438\u0447\u043d\u043e\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.643108+00:00
---

# Recraft Style - Реалистичное изображение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3RealisticImage/

Recraft

# Recraft Style - Реалистичное изображение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт конфигурацию стиля для генерации реалистичных изображений с использованием API Recraft.

Копировать страницуКопировать страницу

Этот узел создаёт конфигурацию стиля для генерации реалистичных изображений с использованием API Recraft. Он выбирает стиль `realistic_image` и позволяет задать необязательный подстиль для точной настройки внешнего вида выходного изображения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`подстиль`| Конкретный подстиль, применяемый к стилю realistic_image. Если установлено значение “None”, подстиль применяться не будет.| STRING| Да| Доступно несколько вариантов (определяется API Recraft)  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`recraft_style`| Объект конфигурации стиля Recraft, содержащий стиль `realistic_image` и выбранные настройки подстиля. Этот выходной параметр можно подключить к другим узлам Recraft, которые принимают стиль на входе.| STYLEV3  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3RealisticImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `23eafae0a00f1806052a6583db791a5c1fd418ea940ed6463824dffe843ed0d7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftStyleV3RealisticImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftStyleV3RealisticImage)

[Recraft Style - Логотип Растр](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3LogoRaster)[Recraft: текст в изображение](https://docs.comfy.org/ru/built-in-nodes/RecraftTextToImageNode)
