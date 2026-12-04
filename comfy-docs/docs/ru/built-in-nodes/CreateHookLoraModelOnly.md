---
url: https://docs.comfy.org/ru/built-in-nodes/CreateHookLoraModelOnly/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u0445\u0443\u043a LoRA (\u0422\u043e\u043b\u044c\u043a\u043e \u043c\u043e\u0434\u0435\u043b\u044c) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.032747+00:00
---

# Создать хук LoRA (Только модель) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreateHookLoraModelOnly/

Create

# Создать хук LoRA (Только модель) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт хук LoRA (Low-Rank Adaptation), который применяется только к компоненту модели, полностью оставляя компонент CLIP без изменений.

Копировать страницуКопировать страницу

Этот узел создаёт хук LoRA (Low-Rank Adaptation), который применяется только к компоненту модели, полностью оставляя компонент CLIP без изменений. Он загружает файл LoRA и применяет его с указанной силой к модели, устанавливая силу воздействия на CLIP равной нулю. Узел может объединяться в цепочку с предыдущими хуками для создания сложных конвейеров модификации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название_lora`| Имя файла LoRA для загрузки из папки loras| STRING| Да| Доступно несколько опций  
`сила_модели`| Множитель силы применения LoRA к компоненту модели (по умолчанию: 1.0)| FLOAT| Да| от -20.0 до 20.0  
`предыдущие_хуки`| Опциональные предыдущие хуки для объединения в цепочку с этим хуком| HOOKS| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`hooks`| Созданный хук LoRA, который может быть применён к обработке модели| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateHookLoraModelOnly/ru.md)

* * *

**Source fingerprint (SHA-256):** `10adbdfc2e37fcf317e93130f87d9a7038d00b091cb6d1b45f4658c81632ef80`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreateHookLoraModelOnly.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreateHookLoraModelOnly)

[Создать хук LoRA](https://docs.comfy.org/ru/built-in-nodes/CreateHookLora)[Создать хук модели как LoRA](https://docs.comfy.org/ru/built-in-nodes/CreateHookModelAsLora)
