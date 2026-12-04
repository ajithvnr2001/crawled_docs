---
url: https://docs.comfy.org/ru/built-in-nodes/CreateHookModelAsLoraModelOnly/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u0445\u0443\u043a \u043c\u043e\u0434\u0435\u043b\u0438 \u043a\u0430\u043a LoRA (\u0422\u043e\u043b\u044c\u043a\u043e \u043c\u043e\u0434\u0435\u043b\u044c) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:16.709350+00:00
---

# Создать хук модели как LoRA (Только модель) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreateHookModelAsLoraModelOnly/

Create

# Создать хук модели как LoRA (Только модель) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт хук, который применяет модель LoRA (Low-Rank Adaptation) для изменения только компонента модели нейронной сети.

Копировать страницуКопировать страницу

Этот узел создаёт хук, который применяет модель LoRA (Low-Rank Adaptation) для изменения только компонента модели нейронной сети. Он загружает файл контрольной точки и применяет его с заданной силой к модели, оставляя компонент CLIP без изменений. Это экспериментальный узел, расширяющий функциональность базового класса CreateHookModelAsLora.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название_ckpt`| Файл контрольной точки для загрузки в качестве модели LoRA. Доступные варианты зависят от содержимого папки с контрольными точками.| STRING| Да| Доступно несколько вариантов  
`сила_модели`| Множитель силы применения LoRA к компоненту модели (по умолчанию: 1.0)| FLOAT| Да| от -20.0 до 20.0  
`предыдущие_хуки`| Опциональные предыдущие хуки для объединения в цепочку с этим хуком| HOOKS| Нет| -  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`hooks`| Созданная группа хуков, содержащая модификацию модели LoRA| HOOKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateHookModelAsLoraModelOnly/ru.md)

* * *

**Source fingerprint (SHA-256):** `adbeaede65aa89d48c59225ca1c8edc4c9394a364f93a00dae4a83a2270f093b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreateHookModelAsLoraModelOnly.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreateHookModelAsLoraModelOnly)

[Создать хук модели как LoRA](https://docs.comfy.org/ru/built-in-nodes/CreateHookModelAsLora)[Создать ключевой кадр хука](https://docs.comfy.org/ru/built-in-nodes/CreateHookKeyframe)
