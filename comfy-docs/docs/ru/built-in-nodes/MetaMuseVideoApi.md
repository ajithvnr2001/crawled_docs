---
url: https://docs.comfy.org/ru/built-in-nodes/MetaMuseVideoApi/
title: Meta Muse Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:22.155216+00:00
---

# Meta Muse Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MetaMuseVideoApi/

Meta

# Meta Muse Video - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Meta Muse Video генерирует видео со звуком по текстовому запросу с использованием модели Meta Muse Video.

Копировать страницуКопировать страницу

Meta Muse Video генерирует видео со звуком по текстовому запросу с использованием модели Meta Muse Video. Эталонные изображения и аудиоклипы необязательны: одно эталонное изображение используется как первый кадр, а в запросе можно ссылаться на подключенные входы как @Image1, @Audio1 и т. д.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`модель`| Используемая модель.| DYNAMIC_COMBO| Да| `"muse-video-2.0"`  
  
Выбор модели в списке отображает поддерживаемые ею настройки. Доступна только модель `muse-video-2.0`; ее настройки перечислены ниже.

### Входы muse-video-2.0

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`reference_images`| До 20 эталонных изображений. Одно изображение используется как первый кадр. Расширяемый слот: подключайте изображения с `image_1` по `image_20`.| AUTOGROW| Да| До 20 изображений  
`reference_audios`| До 5 эталонных аудиоклипов. Расширяемый слот: подключайте аудиоклипы с `audio_1` по `audio_5`.| AUTOGROW| Да| До 5 аудиоклипов  
`prompt`| Описывает видео. Ссылайтесь на подключенные входы как @Image1, @Audio1, …, которые нумеруются в порядке входов (не менее 1 символа).| STRING| Да| Многострочный текст (не менее 1 символа)  
`ratio`| Соотношение сторон выходного видео.| COMBO| Да| `"16:9"`  
`"9:16"`  
`"4:3"`  
`"3:4"`  
`"1:1"`  
`"21:9"`  
`duration`| Длина выходного видео в секундах (по умолчанию: 10).| INT| Да| от 4 до 30  
`seed`| Сид, определяющий, должен ли узел перезапуститься; в API сид отсутствует, поэтому фактические результаты недетерминированы независимо от этого значения (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Примечание:** Запрос должен содержать хотя бы один символ. Параметр `seed` управляет только тем, когда узел перезапускается; он не отправляется в API, поэтому сгенерированные результаты недетерминированы.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Сгенерированное видео со звуком.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MetaMuseVideoApi/ru.md)

* * *

**Source fingerprint (SHA-256):** `a5a4706c27a9c39f4441c0017a294efdf8ee9354b6becf3234aa7964f8e6eda8`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MetaMuseVideoApi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MetaMuseVideoApi)

[Viggle Remake](https://docs.comfy.org/ru/built-in-nodes/ViggleRemakeNode)[Редактирование видео Meta Muse](https://docs.comfy.org/ru/built-in-nodes/MetaMuseVideoEditApi)
