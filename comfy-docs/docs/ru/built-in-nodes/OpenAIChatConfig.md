---
url: https://docs.comfy.org/ru/built-in-nodes/OpenAIChatConfig/
title: \u0420\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u043d\u044b\u0435 \u043d\u0430\u0441\u0442\u0440\u043e\u0439\u043a\u0438 OpenAI ChatGPT - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.237940+00:00
---

# Расширенные настройки OpenAI ChatGPT - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/OpenAIChatConfig/

Openai

# Расширенные настройки OpenAI ChatGPT - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел OpenAIChatConfig определяет расширенные параметры, которые управляют тем, как узел OpenAI Chat генерирует ответы.

Копировать страницуКопировать страницу

Узел OpenAIChatConfig определяет расширенные параметры, которые управляют тем, как узел OpenAI Chat генерирует ответы. Он позволяет задать стратегию усечения, ограничить количество выходных токенов, предоставить пользовательские инструкции и выбрать, сколько усилий на рассуждение должна приложить модель перед ответом. **Примечание:** В исходном коде этот узел помечен как устаревший.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`усечение`| Стратегия усечения, используемая для ответа модели. auto: если контекст этого ответа и предыдущих превышает размер контекстного окна модели, модель усечёт ответ, чтобы уложиться в контекстное окно, удаляя входные элементы из середины разговора. disabled: если ответ модели превысит размер контекстного окна для модели, запрос завершится ошибкой 400 (по умолчанию: “auto”)| COMBO| Да| ”auto"  
"disabled”  
`макс_выходные_токены`| Верхняя граница количества токенов, которые могут быть сгенерированы для ответа, включая видимые выходные токены и токены рассуждений (по умолчанию: 4096)| INT| Нет| 16 до 16384  
`инструкции`| Инструкции для модели о том, как генерировать ответ (поддерживается многострочный ввод)| STRING| Нет| -  
`reasoning_effort`| Насколько модель рассуждает перед ответом. “default” оставляет выбор модели. Поддерживаемые уровни различаются в зависимости от модели: GPT-6 Astra low-max, GPT-6.1 Sol low-max, GPT-6.1 Terra none-max, GPT-6 Sol/Luna и GPT-5.6 none-max (без minimal), GPT-5.5 none-xhigh, GPT-5.5 Pro medium-xhigh, GPT-5 minimal-high, o-series low-high; GPT-4.1 не поддерживает рассуждения. Неподдерживаемые уровни отклоняются до отправки запроса. (по умолчанию: “default”)| COMBO| Нет| ”default"  
"none"  
"minimal"  
"low"  
"medium"  
"high"  
"xhigh"  
"max”  
  
Примечание. Хотя `top_p` и `temperature` указаны как свойства в спецификации API, они поддерживаются не всеми моделями и поэтому не представлены как входы.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`OPENAI_CHAT_CONFIG`| Объект конфигурации, содержащий указанные расширенные настройки, для использования с узлами OpenAI Chat| OPENAI_CHAT_CONFIG  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/OpenAIChatConfig/ru.md)

* * *

**Source fingerprint (SHA-256):** `ddb2821b1ca54d6a3a701f93c9845e2f08268ab004c8368b98227b408813a7e6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/OpenAIChatConfig.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/OpenAIChatConfig)

[Google Gemini](https://docs.comfy.org/ru/built-in-nodes/GeminiNodeV3)[OpenAI ChatGPT](https://docs.comfy.org/ru/built-in-nodes/OpenAIChatNode)
