---
url: https://docs.comfy.org/ru/tutorials/basic/multiple-loras/
title: \u041d\u0435\u0441\u043a\u043e\u043b\u044c\u043a\u043e LoRA \u0432 ComfyUI: \u0446\u0435\u043f\u043e\u0447\u043a\u0430 \u0437\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a\u043e\u0432 \u0434\u043b\u044f \u0441\u043c\u0435\u0448\u0430\u043d\u043d\u044b\u0445 \u0441\u0442\u0438\u043b\u0435\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.471945+00:00
---

# Несколько LoRA в ComfyUI: цепочка загрузчиков для смешанных стилей - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/basic/multiple-loras/

## На этой странице

Наверх

  * Установка моделей
  * Рабочий процесс с несколькими LoRA
  * Завершить рабочий процесс по шагам
  * Попробуйте сами



Базовые примеры

# Несколько LoRA в ComfyUI: цепочка загрузчиков для смешанных стилей

Копировать страницуКопировать страницу

Подключайте две и более LoRA в ComfyUI цепочкой узлов Load LoRA, смешивая стили и персонажей в одной генерации.

Копировать страницуКопировать страницу

В [примере с LoRA в ComfyUI](https://docs.comfy.org/ru/tutorials/basic/lora) мы рассказали, как загрузить и использовать одну LoRA-модель, и упомянули возможность соединять узлы в цепочку. ![Соединение узлов LoRA в цепочку](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/chain_link.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=905ee3b2883bf67bd986989f57f62caf) В этом учебнике показано, как соединить несколько узлов `Load LoRA` в цепочку, чтобы применить две LoRA-модели одновременно: [blindbox_V1Mix](https://civitai.com/models/25995?modelVersionId=32988) и [MoXinV1](https://civitai.com/models/12597?modelVersionId=14856). На сравнении ниже показано, как каждая из этих LoRA влияет по отдельности при одинаковых параметрах: ![Сравнение эффектов отдельных LoRA](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/compare.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=3f26ac1b06c82aa86bf13062a1409131) Соединяя несколько LoRA-моделей в цепочку, мы получаем смешанный стиль в итоговом результате: ![Результат совместного применения нескольких LoRA](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/multiple_loras.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=f96d5ad3564a7ce69c8acc643eab0776)

## Установка моделей

Скачайте файл [dreamshaper_8.safetensors](https://civitai.com/api/download/models/128713?type=Model&format=SafeTensor&size=pruned&fp=fp16) и поместите его в папку `ComfyUI/models/checkpoints`. Скачайте файл [blindbox_V1Mix.safetensors](https://civitai.com/api/download/models/32988?type=Model&format=SafeTensor&size=full&fp=fp16) и поместите его в папку `ComfyUI/models/loras`. Скачайте файл [MoXinV1.safetensors](https://civitai.com/api/download/models/14856?type=Model&format=SafeTensor&size=full&fp=fp16) и поместите его в папку `ComfyUI/models/loras`.

## Рабочий процесс с несколькими LoRA

Скачайте изображение ниже и **перетащите его в ComfyUI** , чтобы загрузить рабочий процесс: ![Рабочий процесс ComfyUI - несколько LoRA](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/multiple_loras.png)

Изображения, содержащие JSON рабочего процесса в метаданных, можно напрямую перетащить в ComfyUI или загрузить через меню `Workflows` -> `Open (ctrl+o)`.

## Завершить рабочий процесс по шагам

Выполните шаги на схеме ниже, чтобы рабочий процесс запустился корректно. ![Схема рабочего процесса с несколькими LoRA](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/flow_diagram.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=daa5ef546221542dfe0b2ec8b408f689)

  1. Убедитесь, что `Load Checkpoint` загружает **dreamshaper_8.safetensors**
  2. Убедитесь, что первый `Load LoRA` загружает **blindbox_V1Mix.safetensors**
  3. Убедитесь, что второй `Load LoRA` загружает **MoXinV1.safetensors**
  4. Нажмите `Queue` или `Ctrl/Cmd + Enter`, чтобы сгенерировать



## Попробуйте сами

  1. Настройте значения `strength_model` в обоих узлах `Load LoRA`, чтобы управлять влиянием каждой LoRA
  2. Поищите дополнительные LoRA на [CivitAI](https://civitai.com/models) и создавайте собственные комбинации



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/basic/multiple-loras.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/basic/multiple-loras)

[LoRA](https://docs.comfy.org/ru/tutorials/basic/lora)[Пакетная генерация](https://docs.comfy.org/ru/tutorials/basic/batch-generation)
