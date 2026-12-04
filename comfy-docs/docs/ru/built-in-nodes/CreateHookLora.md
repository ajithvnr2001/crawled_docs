---
url: https://docs.comfy.org/ru/built-in-nodes/CreateHookLora/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u0445\u0443\u043a LoRA - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:16.515693+00:00
---

# Создать хук LoRA - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreateHookLora/

Create

# Создать хук LoRA - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Create Hook LoRA создает объекты-хуки для применения модификаций LoRA (Low-Rank Adaptation) к моделям.

Копировать страницуКопировать страницу

Узел Create Hook LoRA создает объекты-хуки для применения модификаций LoRA (Low-Rank Adaptation) к моделям. Он загружает указанный LoRA-файл и создает хуки, которые могут настраивать силу воздействия на модель и CLIP, а затем объединяет эти хуки с любыми существующими хуками, переданными в узел. Узел эффективно управляет загрузкой LoRA, кэшируя ранее загруженные LoRA-файлы, чтобы избежать повторных операций.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название_lora`| Имя LoRA-файла для загрузки из каталога loras| STRING| Да| Доступно несколько опций  
`сила_модели`| Множитель силы для модификаций модели (по умолчанию: 1.0)| FLOAT| Да| -20.0 до 20.0  
`сила_клипа`| Множитель силы для модификаций CLIP (по умолчанию: 1.0)| FLOAT| Да| -20.0 до 20.0  
`предыдущие_хуки`| Необязательная существующая группа хуков для объединения с новыми LoRA-хуками| HOOKS| Нет| N/A  
  
**Ограничения параметров:**

  * Если оба параметра `strength_model` и `strength_clip` установлены в 0, узел пропустит создание новых LoRA-хуков и вернет существующие хуки без изменений
  * Узел кэширует последний загруженный LoRA-файл для оптимизации производительности при повторном использовании одного и того же LoRA



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`HOOKS`| Группа хуков, содержащая объединенные LoRA-хуки и все предыдущие хуки| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateHookLora/ru.md)

* * *

**Source fingerprint (SHA-256):** `42d5d776bfc9b239191952e2bce23513d183f904fc3c15039469381a547486f8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreateHookLora.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreateHookLora)

[Установить свойства кондиционирования и объединить](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetPropertiesAndCombine)[Создать хук LoRA (Только модель)](https://docs.comfy.org/ru/built-in-nodes/CreateHookLoraModelOnly)
