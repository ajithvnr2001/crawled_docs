---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodePixArtAlpha/
title: CLIPTextEncodePixArtAlpha - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.878223+00:00
---

# CLIPTextEncodePixArtAlpha - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodePixArtAlpha/

Pixart

# CLIPTextEncodePixArtAlpha - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Кодирует текст и задаёт conditioning разрешения для PixArt Alpha.

Копировать страницуКопировать страницу

Кодирует текст и задаёт conditioning разрешения для PixArt Alpha. Этот узел обрабатывает текстовый ввод и добавляет информацию о ширине и высоте для создания данных conditioning, предназначенных специально для моделей PixArt Alpha. Не применяется к моделям PixArt Sigma.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`ширина`| Ширина для conditioning разрешения (по умолчанию: 1024)| INT| Да| от 0 до MAX_RESOLUTION  
`высота`| Высота для conditioning разрешения (по умолчанию: 1024)| INT| Да| от 0 до MAX_RESOLUTION  
`текст`| Текстовый ввод для кодирования. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| -  
`clip`| Модель CLIP, используемая для токенизации и кодирования| CLIP| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Закодированные данные conditioning с текстовыми токенами и информацией о разрешении| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodePixArtAlpha/ru.md)

* * *

**Source fingerprint (SHA-256):** `d25a4117d39e3528cd0f64bc34462cd7b4076c67cb4e454c77fcc66490f89be6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPTextEncodePixArtAlpha.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPTextEncodePixArtAlpha)

[Кодирование PhotoMaker](https://docs.comfy.org/ru/built-in-nodes/PhotoMakerEncode)[Кэш Qwen Image 2.1](https://docs.comfy.org/ru/built-in-nodes/QwenImage21Cache)
