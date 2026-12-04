---
url: https://docs.comfy.org/ru/built-in-nodes/BriaRestorePhoto/
title: Bria: \u0432\u043e\u0441\u0441\u0442\u0430\u043d\u043e\u0432\u043b\u0435\u043d\u0438\u0435 \u0444\u043e\u0442\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:08.782734+00:00
---

# Bria: восстановление фото - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaRestorePhoto/

Bria

# Bria: восстановление фото - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел восстанавливает старые или повреждённые фотографии через API Bria.

Копировать страницуКопировать страницу

Этот узел восстанавливает старые или повреждённые фотографии через API Bria. Он удаляет зерно, царапины и размытие, нейтрализует возрастные цветовые искажения, может обрезать картонные подложки и студийные рамки, а также перерисовывает лица. Результат повторно рендерится с разрешением около 1 мегапикселя, поэтому он не выравнивается попиксельно с входным изображением.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Фотография для восстановления. Альфа-канал отбрасывается перед загрузкой.| IMAGE| Да| -  
`модерация`| Настройки модерации для запроса. Выбор `"true"` открывает два дополнительных булевых переключателя; выбор `"false"` не отправляет флаги модерации. По умолчанию: `"false"`.| DYNAMIC_COMBO| Да| `"false"`  
`"true"`  
  
### Входы модерации

Эти входы появляются только когда для `moderation` установлено значение `"true"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`visual_input_moderation`| Включает модерацию визуального содержимого входного изображения. По умолчанию: false.| BOOLEAN| Нет| true  
false  
`visual_output_moderation`| Включает модерацию визуального содержимого выходного изображения. По умолчанию: false.| BOOLEAN| Нет| true  
false  
  
**Примечание:** Узел повторно рендерит весь кадр примерно в 1 мегапиксель, поэтому результат не выравнивается попиксельно с входным изображением. Чтобы увеличить изображение, используйте узел Bria Increase Resolution вместо этого узла.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Восстановленная фотография, возвращённая Bria.| IMAGE  
`structured_prompt`| Структурированное описание отредактированного изображения для последующего редактирования с помощью Bria FIBO Image Edit.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaRestorePhoto/ru.md)

* * *

**Source fingerprint (SHA-256):** `387ec3e049464f185e27f79d160ade2a4170ab238853064c008892d84523fa68`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaRestorePhoto.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaRestorePhoto)

[Bria: смена сезона](https://docs.comfy.org/ru/built-in-nodes/BriaReseason)[ByteDance Создать Изображение-Актив](https://docs.comfy.org/ru/built-in-nodes/ByteDanceCreateImageAsset)
