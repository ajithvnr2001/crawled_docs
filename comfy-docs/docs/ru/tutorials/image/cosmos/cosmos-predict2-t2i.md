---
url: https://docs.comfy.org/ru/tutorials/image/cosmos/cosmos-predict2-t2i/
title: Cosmos Predict2 \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043f\u043e \u0442\u0435\u043a\u0441\u0442\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.328135+00:00
---

# Cosmos Predict2 в ComfyUI: генерация изображений по тексту - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/cosmos/cosmos-predict2-t2i/

Изображения

# Cosmos Predict2 в ComfyUI: генерация изображений по тексту

Копировать страницуКопировать страницу

Запустите генерацию изображений по тексту с NVIDIA Cosmos-Predict2 в ComfyUI: установите модели и выполните рабочий процесс по промпту.

Копировать страницуКопировать страницу

Cosmos-Predict2 — это фундаментальная модель физического мира нового поколения от NVIDIA, специально разработанная для задач высококачественной визуальной генерации и прогнозирования в сценариях физического ИИ. Модель обладает исключительной физической точностью, интерактивностью с окружающей средой и способностью воспроизводить детали, что позволяет реалистично моделировать сложные физические явления и динамические сцены. Cosmos-Predict2 поддерживает различные методы генерации, включая текст в изображение (Text2Image) и видео в мир (Video2World), и широко применяется в промышленном моделировании, автономном вождении, городском планировании, научных исследованиях и других областях. GitHub:[Cosmos-predict2](https://github.com/nvidia-cosmos/cosmos-predict2) huggingface: [Cosmos-Predict2](https://huggingface.co/collections/nvidia/cosmos-predict2-68028efc052239369a0f2959) В этом руководстве вы шаг за шагом выполните рабочий процесс **текст в изображение** в ComfyUI. Раздел о генерации видео смотрите в следующей части:

## Генерация видео с Cosmos Predict2

Использование Cosmos-Predict2 для генерации видео

  * Локальные пользователи

  * Пользователи Cloud




Убедитесь, что ваш ComfyUI обновлён.

  * [Скачать ComfyUI](https://www.comfy.org/download)
  * [Руководство по обновлению](https://docs.comfy.org/ru/installation/update_comfyui)

Рабочие процессы из этого руководства можно найти в [шаблонах рабочих процессов](https://docs.comfy.org/ru/interface/features/template). Если вы не можете найти их в шаблонах, возможно, ваш ComfyUI устарел.Если при загрузке рабочего процесса отсутствуют узлы, возможные причины:

  1. Вы используете не последнюю версию ComfyUI (ночную версию)
  2. Некоторые узлы не удалось импортировать при запуске



  * [Cloud](https://cloud.comfy.org) обновляется ПОСЛЕ выпуска стабильной версии ComfyUI.

Поэтому, если в этом документе отсутствует какой-либо встроенный узел, это может быть связано с тем, что новые встроенные узлы ещё не выпущены в последней стабильной версии. Пожалуйста, дождитесь следующего стабильного релиза.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/cosmos/cosmos-predict2-t2i.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/cosmos/cosmos-predict2-t2i)

[Ming Image 0.2](https://docs.comfy.org/ru/tutorials/image/ming-image/ming-image-0-1-design)[OmniGen2](https://docs.comfy.org/ru/tutorials/image/omnigen/omnigen2)
