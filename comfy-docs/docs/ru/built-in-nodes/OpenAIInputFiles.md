---
url: https://docs.comfy.org/ru/built-in-nodes/OpenAIInputFiles/
title: \u0424\u0430\u0439\u043b\u044b \u0432\u0432\u043e\u0434\u0430 OpenAI ChatGPT - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.461664+00:00
---

# Файлы ввода OpenAI ChatGPT - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/OpenAIInputFiles/

Openai

# Файлы ввода OpenAI ChatGPT - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает и форматирует входные файлы для API OpenAI.

Копировать страницуКопировать страницу

Загружает и форматирует входные файлы для API OpenAI. Этот узел подготавливает текстовые (.txt) и PDF (.pdf) файлы для включения в качестве контекстных входных данных для узла OpenAI Chat Node. Файлы будут прочитаны моделью OpenAI при генерации ответа. Несколько узлов OpenAI Input Files можно объединить в цепочку, чтобы включить несколько файлов в одно сообщение.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`файл`| Входные файлы для включения в качестве контекста для модели. На данный момент принимаются только текстовые (.txt) и PDF (.pdf) файлы. Размер файлов не должен превышать 32 МБ.| COMBO| Да| Доступно несколько опций (все файлы .txt и .pdf в папке input размером менее 32 МБ)  
`OPENAI_INPUT_FILES`| Дополнительный файл(ы) для объединения в пакет с файлом, загруженным из этого узла. Позволяет объединять входные файлы в цепочку, чтобы одно сообщение могло содержать несколько входных файлов.| OPENAI_INPUT_FILES| Нет| Н/Д  
  
**Ограничения по файлам:**

  * Поддерживаются только файлы .txt и .pdf
  * Максимальный размер файла: 32 МБ
  * Файлы загружаются из папки input ComfyUI



## Выходные данные

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`OPENAI_INPUT_FILES`| Отформатированные входные файлы, готовые к использованию в качестве контекста для вызовов API OpenAI.| OPENAI_INPUT_FILES  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/OpenAIInputFiles/ru.md)

* * *

**Source fingerprint (SHA-256):** `e5e92f6628072da9af787867e38c89dde3db853b7289ef6c607a066cd04c1cc9`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/OpenAIInputFiles.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/OpenAIInputFiles)

[OpenAI ChatGPT](https://docs.comfy.org/ru/built-in-nodes/OpenAIChatNode)[OpenRouter LLM](https://docs.comfy.org/ru/built-in-nodes/OpenRouterLLMNode)
