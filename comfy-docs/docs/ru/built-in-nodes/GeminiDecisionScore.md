---
url: https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionScore/
title: Google Gemini: \u0440\u0435\u0448\u0435\u043d\u0438\u0435 (\u043e\u0446\u0435\u043d\u043a\u0430) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:23.235058+00:00
---

# Google Gemini: решение (оценка) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionScore/

Text

# Google Gemini: решение (оценка) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Оценивайте текст, изображения, аудио или видео, которые вы подключаете, по шкале от 1 до 10 и получайте оценку плюс логическое значение

Копировать страницуКопировать страницу

Оценивайте текст, изображения, аудио или видео, которые вы подключаете, по шкале от 1 до 10 и получайте оценку плюс логическое значение, которое переключается при заданном вами пороге. Используйте это для фильтрации или сортировки выходов, например чтобы оставлять только изображения с оценкой не ниже 7, и подключайте `result` к узлу If/Else Switch, чтобы действовать по результату. За один запуск оценивается всё, что вы подключили, как единое целое, поэтому для фильтрации отдельных изображений их нужно оценивать по одному.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель для использования (по умолчанию: `"gemini-decision-1"`).| COMBO| Да| `"gemini-decision-1"`  
`вопрос`| Что оценивать, с пояснением, что означают 1 и 10 (по умолчанию: “Rate the technical quality of the image from 1 (worst) to 10 (best).”).| STRING| Да| от 1 до 5000 символов  
`порог`| `result` имеет значение true, когда оценка не меньше этого значения. Чистые, резкие изображения получают оценку примерно от 7 до 8, сильно повреждённые — примерно от 3 до 5 (по умолчанию: 6.0).| FLOAT| Да| от 1.0 до 10.0 (шаг 0.1)  
`изображения`| Изображения для оценки, до 16 в расширяемых слотах (`image_1` … `image_16`). Изображение в пакете учитывается отдельно для каждого изображения.| IMAGE| Нет| До 16 изображений  
`аудио`| Аудиоклип для оценки.| AUDIO| Нет| -  
`видео`| Видеоклип для оценки.| VIDEO| Нет| -  
`текст`| Текст, к которому относится вопрос, например промпт или ответ LLM, до 20000 символов.| STRING| Нет| До 20000 символов  
  
Подключите хотя бы один из параметров `text`, `images`, `audio` или `video`; узел выдаёт ошибку, если нечего оценивать. При использовании нескольких изображений называйте их `image_1`, `image_2` и так далее внутри вопроса.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`result`| True, когда оценка не меньше `threshold`, иначе false.| BOOLEAN  
`score`| Оценка от 1 до 10.| FLOAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GeminiDecisionScore/ru.md)

* * *

**Source fingerprint (SHA-256):** `9b0a68cc7f29b1d4d23e23e051a008f34932aac6d1fe1a16e45a0e70b4df412f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GeminiDecisionScore.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GeminiDecisionScore)

[Google Gemini: решение (выбор изображения)](https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionPickImage)[Google Gemini: решение (Да/Нет)](https://docs.comfy.org/ru/built-in-nodes/GeminiDecisionYesNo)
