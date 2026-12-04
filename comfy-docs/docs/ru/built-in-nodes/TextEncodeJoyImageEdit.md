---
url: https://docs.comfy.org/ru/built-in-nodes/TextEncodeJoyImageEdit/
title: TextEncodeJoyImageEdit - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:11.746473+00:00
---

# TextEncodeJoyImageEdit - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TextEncodeJoyImageEdit/

Joyimage

# TextEncodeJoyImageEdit - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел кодирует текстовый запрос и опциональные изображения в данные кондиционирования для использования с моделями JoyImage.

Копировать страницуКопировать страницу

Этот узел кодирует текстовый запрос и опциональные изображения в данные кондиционирования для использования с моделями JoyImage. Он объединяет текстовый энкодер CLIP с опциональными входными изображениями для создания расширенного кондиционирования, которое может направлять задачи генерации или редактирования изображений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, используемая для кодирования текстового запроса| CLIP| Да| -  
`prompt`| Текстовый запрос для кодирования, поддерживающий многострочный ввод и динамические запросы| STRING| Да| -  
`vae`| Модель VAE для кодирования изображений в скрытое пространство| VAE| Нет| -  
`изображения`| Дополнительные изображения для включения в кондиционирование, до 6 изображений. Каждое изображение подключается как отдельный вход (image_0 – image_5)| IMAGE| Нет| от 0 до 6 изображений  
  
## Выходы

Вход `images` — это группа автодополнения, принимающая от 0 до 6 изображений. Если изображения не подключены, кондиционирование строится только на текстовом запросе.

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Закодированные данные кондиционирования, объединяющие текстовый запрос и любые предоставленные изображения| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TextEncodeJoyImageEdit/ru.md)

* * *

**Source fingerprint (SHA-256):** `ef48523aa9fc990b2839d755cef272bcdfbacef5af8d961736fde5200c6f082d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TextEncodeJoyImageEdit.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TextEncodeJoyImageEdit)

[Кондиционирование PixToPix](https://docs.comfy.org/ru/built-in-nodes/InstructPixToPixConditioning)[CLIPTextEncodeKandinsky5](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeKandinsky5)
