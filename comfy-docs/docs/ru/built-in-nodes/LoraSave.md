---
url: https://docs.comfy.org/ru/built-in-nodes/LoraSave/
title: \u0418\u0437\u0432\u043b\u0435\u0447\u044c \u0438 \u0441\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c LoRA - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.102065+00:00
---

# Извлечь и сохранить LoRA - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoraSave/

Experimental

# Извлечь и сохранить LoRA - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoraSave извлекает и сохраняет файлы LoRA (Low-Rank Adaptation) из разностей моделей.

Копировать страницуКопировать страницу

Узел LoraSave извлекает и сохраняет файлы LoRA (Low-Rank Adaptation) из разностей моделей. Он может обрабатывать разности диффузионных моделей, разности текстовых энкодеров или обе одновременно, преобразуя их в формат LoRA с указанным рангом и типом. Полученный файл LoRA сохраняется в выходной каталог для последующего использования.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`префикс_названия_файла`| Префикс для имени выходного файла (по умолчанию: “loras/ComfyUI_extracted_lora”)| STRING| Да| -  
`ранг`| Значение ранга для LoRA, определяющее размер и сложность (по умолчанию: 8)| INT| Да| 1-4096  
`тип_lora`| Тип создаваемой LoRA (по умолчанию: “standard”)| COMBO| Да| `"standard"`  
`"locon"`  
`"loha"`  
`"lokr"`  
`"dylora"`  
`разница_смещения`| Включать ли разности смещений в расчет LoRA (по умолчанию: True)| BOOLEAN| Да| -  
`разница_модели`| Выходные данные ModelSubtract для преобразования в LoRA| MODEL| Нет| -  
`разница_текстового_кодировщика`| Выходные данные CLIPSubtract для преобразования в LoRA| CLIP| Нет| -  
  
**Примечание:** Для работы узла необходимо указать хотя бы один из параметров `model_diff` или `text_encoder_diff`. Если оба параметра опущены, узел не будет выдавать результат.

## Выходные данные

Имя выходного параметра| Описание| Тип данных  
---|---|---  
-| Этот узел сохраняет файл LoRA в выходной каталог, но не возвращает никаких данных через рабочий процесс| -  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoraSave/ru.md)

* * *

**Source fingerprint (SHA-256):** `fdf020915ee233cf68250dcdcf87e7862d13ccc4fa73d8da8245727fdac46015`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoraSave.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoraSave)

[Смешивание латентов](https://docs.comfy.org/ru/built-in-nodes/LatentBlend)[Mahiro настолько мила, что заслуживает лучшей функции руководства!! (。・ω・。)](https://docs.comfy.org/ru/built-in-nodes/Mahiro)
