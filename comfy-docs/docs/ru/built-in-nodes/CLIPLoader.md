---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.009995+00:00
---

# Загрузить CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPLoader/

Loaders

# Загрузить CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CLIPLoader загружает модель текстового кодировщика (CLIP, T5 или аналогичную) из файла, делая её доступной для использования в других узлах

Копировать страницуКопировать страницу

Узел CLIPLoader загружает модель текстового кодировщика (CLIP, T5 или аналогичную) из файла, делая её доступной для использования в других узлах, которым требуется преобразовывать текстовые подсказки в числовые представления. Он поддерживает множество архитектур моделей, каждая из которых требует определённого типа кодировщика.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название_clip`| Имя файла модели текстового кодировщика для загрузки. Это должен быть файл, расположенный в каталоге `ComfyUI/models/text_encoders/`.| STRING| Да| Список файлов, найденных в папке `text_encoders`  
`тип`| Тип архитектуры загружаемой модели. Определяет, какой именно вариант кодировщика использовать (по умолчанию: `"stable_diffusion"`).| COMBO| Да| `"stable_diffusion"`  
`"stable_cascade"`  
`"sd3"`  
`"stable_audio"`  
`"mochi"`  
`"ltxv"`  
`"pixart"`  
`"cosmos"`  
`"lumina2"`  
`"wan"`  
`"hidream"`  
`"chroma"`  
`"ace"`  
`"omnigen2"`  
`"qwen_image"`  
`"hunyuan_image"`  
`"flux2"`  
`"ovis"`  
`"longcat_image"`  
`"cogvideox"`  
`"lens"`  
`"pixeldit"`  
`"ideogram4"`  
`"boogu"`  
`"krea2"`  
`"joyimage"`  
`"mage"`  
`"minimax"`  
`"yue2"`  
`"flux3"`  
`"moss_image"`  
`"fibo2"`  
`"pan2"`  
`устройство`| Устройство, на которое загружается модель. `"default"` использует GPU, если он доступен, а `"cpu"` принудительно загружает на CPU. Это расширенная опция (по умолчанию: `"default"`).| COMBO| Нет| `"default"`  
`"cpu"`  
  
### Поддерживаемые соответствия типов и кодировщиков

Параметр `type` выбирает подходящий кодировщик для заданной архитектуры модели. Ниже приведены распространённые соответствия:

Тип| Кодировщик  
---|---  
stable_diffusion| clip-l  
stable_cascade| clip-g  
sd3| t5 xxl / clip-g / clip-l  
stable_audio| t5 base  
mochi| t5 xxl  
cogvideox| t5 xxl (заполнение 226 токенов)  
cosmos| old t5 xxl  
lumina2| gemma 2 2B  
wan| umt5 xxl  
hidream| llama-3.1 (рекомендуется) или t5  
omnigen2| qwen vl 2.5 3B  
joyimage| qwen3-vl 8B  
lens| gpt-oss-20b  
pixeldit| gemma 2 2B elm  
minimax| MiniMax H3 Qwen3-VL или Music3 Qwen/RVQ  
flux3| qwen3-vl 4B  
fibo2| qwen3-vl 4B  
pan2| qwen3.5 9B  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CLIP`| Загруженная модель текстового кодировщика, готовая к подключению к другим узлам для кодирования текста и кондиционирования.| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `b9fe5d613610d8532c3b6b7428d6548da63e739c27fd58cc66389153824dc617`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPLoader)

[Загрузить сheckpoint](https://docs.comfy.org/ru/built-in-nodes/CheckpointLoaderSimple)[Загрузить видение CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPVisionLoader)
