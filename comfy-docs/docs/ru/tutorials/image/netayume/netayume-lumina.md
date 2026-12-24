---
url: https://docs.comfy.org/ru/tutorials/image/netayume/netayume-lumina/
title: NetaYume Lumina \u0432 ComfyUI: \u0430\u043d\u0438\u043c\u0435-\u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u043f\u043e \u0442\u0435\u043a\u0441\u0442\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:48.213811+00:00
---

# NetaYume Lumina в ComfyUI: аниме-изображения по тексту - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/netayume/netayume-lumina/

## На этой странице

Наверх

  * Рабочий процесс NetaYume Lumina: текст в изображение
    * NetaYume Lumina: текст в изображение
  * Загрузки моделей



NetaYume

# NetaYume Lumina в ComfyUI: аниме-изображения по тексту

Копировать страницуКопировать страницу

Запустите NetaYume Lumina в ComfyUI: аниме-модель для генерации по тексту на базе Neta Lumina, Apache 2.0, с тегами Danbooru из одного чекпойнта.

Копировать страницуКопировать страницу

**NetaYume Lumina** : открытая модель «текст в изображение» для аниме-изображений. Это дообученная сообществом версия [Neta Lumina](https://huggingface.co/neta-art/Neta-Lumina), построенная на [Lumina-Image-2.0](https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0) и обученная на арте с тегами Danbooru, поэтому в промптах можно напрямую указывать персонажей и художников. Модель поставляется одним универсальным чекпойнтом: основа изображения, текстовый энкодер Gemma-2-2B и FLUX VAE загружаются из одного файла. **Особенности модели:**

  * Чёткие контуры, яркие цвета и сглаженная штриховка для аниме-персонажей и сцен
  * Промпты с тегами Danbooru, включая теги `@name` для стилей художников, например `@comfyanonymous`
  * Более проработанные аксессуары, текстуры одежды, причёски и фон у детализированных персонажей
  * Один файл чекпойнта охватывает весь pipeline, отдельно скачивать текстовый энкодер или VAE не нужно
  * Лучший результат при 1024x1024; большие размеры, например 1024x1536, тоже работают

**Лицензия** : [Apache 2.0](https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0) **Откуда берутся веса** : дообученная версия опубликована на Hugging Face как [duongve/NetaYume-Lumina-Image-2.0](https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0), а шаблон загружает её чекпойнт `NetaYumev35_pretrained_all_in_one.safetensors`. Шаблон использует подграф, для которого требуется версия фронтенда ComfyUI 1.24.3 или новее. Используйте ComfyUI 0.3.51 или новее, где применяется фронтенд 1.25.9.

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

## Рабочий процесс NetaYume Lumina: текст в изображение

### NetaYume Lumina: текст в изображение

Сгенерируйте изображение в стиле аниме по промпту с тегами Danbooru. Рабочий процесс выполняется как подграф, который предоставляет доступ к промпту, размеру холста, seed и чекпойнту. Шаблон автоматически добавляет префикс `You are an assistant designed to generate high quality anime images based on textual prompts. <Prompt Start> ` через внутренний узел System prompt, поэтому введите в поле Prompt только описание и теги. ![Предпросмотр рабочего процесса NetaYume Lumina: текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_netayume_lumina_t2i-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или выполнить поиск «NetaYume Lumina Text to Image» в библиотеке шаблонов

**Пример вывода** ![Пример вывода NetaYume Lumina](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_netayume_lumina_t2i.png)

## Загрузки моделей

## Чекпойнт: NetaYumev35_pretrained_all_in_one.safetensors

Поместите в `ComfyUI/models/checkpoints/`

Последнее изменение 24 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/netayume/netayume-lumina.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/netayume/netayume-lumina)

[NewBie-image-Exp0.1](https://docs.comfy.org/ru/tutorials/image/newbie-image/newbie-image-exp-0-1)[ERNIE-Image](https://docs.comfy.org/ru/tutorials/image/ernie-image/ernie-image)
