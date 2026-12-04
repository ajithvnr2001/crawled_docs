---
url: https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionPickImage/
title: Google Gemini: \u0440\u0435\u0448\u0435\u043d\u0438\u0435 (\u0432\u044b\u0431\u043e\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:23.175305+00:00
---

# Google Gemini: решение (выбор изображения) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionPickImage/

Text

# Google Gemini: решение (выбор изображения) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Выберите лучшее изображение из пакета. Подключите index к Get Image from Batch, чтобы сохранить выбранное изображение

Копировать страницуКопировать страницу

Выберите лучшее изображение из пакета. Подключите `index` к Get Image from Batch, чтобы сохранить выбранное изображение, тогда остальная часть рабочего процесса будет выполняться только для выбранного варианта.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель для использования (по умолчанию: `"gemini-decision-1"`).| COMBO| Да| `"gemini-decision-1"`  
`вопрос`| Какое изображение выбрать (по умолчанию: “Which image best matches the prompt in text? If there is no text, which image has the best quality?”).| STRING| Да| от 1 до 5000 символов  
`изображения`| Изображения для выбора в виде пакета или одного пакета кадров.| IMAGE| Да| от 2 до 64 изображений  
`текст`| Текст, к которому относится вопрос, например промпт, по которому были созданы изображения, до 20000 символов.| STRING| Нет| До 20000 символов  
  
Узлу требуется от 2 до 64 изображений, и он выдаёт ошибку при одном изображении. Подключите `text`, если выбор должен основываться на промпте, а не только на качестве изображения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`index`| Позиция выбранного изображения в пакете, начиная с 0.| INT  
`confidence`| Уверенность в выборе, от 0 до 1.| FLOAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GeminiDecisionPickImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `55eb604923cb66b42f23f37d0c710a97033cc2c5d95880d45397bba10e44dab0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GeminiDecisionPickImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GeminiDecisionPickImage)

[Google Gemini: решение (выбор)](https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionChoice)[Google Gemini: решение (оценка)](https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionScore)
