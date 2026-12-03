---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/image/overview/
title: \u041c\u043e\u0434\u0435\u043b\u0438 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435, \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438 \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:35.067257+00:00
---

# Модели изображений в ComfyUI: текст в изображение, редактирование и увеличение разрешения - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/image/overview/

## На этой странице

Наверх

  * Просмотреть модели изображений
  * Что можно делать с моделями изображений
  * Выбор модели по задаче
    * Универсальная генерация текст в изображение
    * Редактирование изображений и инпейтинг
    * Удаление фона и утилиты
    * Скорость и бюджет
  * Все партнёры по изображениям



Изображения

# Модели изображений в ComfyUI: текст в изображение, редактирование и увеличение разрешения

Копировать страницуКопировать страницу

Хостинговые модели изображений в ComfyUI от Google, OpenAI, Qwen, ByteDance, Ideogram и Bria: текст в изображение, правка, апскейл и удаление фона.

Копировать страницуКопировать страницу

Партнёрские узлы ComfyUI дают доступ к облачным моделям изображений от таких провайдеров, как Black Forest Labs, ByteDance, Google, Ideogram, OpenAI, Qwen, Recraft и Topaz, поэтому вы можете генерировать и редактировать изображения без локального GPU. Эта страница поможет выбрать подходящую модель для задач «текст в изображение», редактирования изображений, увеличения разрешения или удаления фона.

## Просмотреть модели изображений

## FLUX 1.1 Pro Ultra

Премиальная генерация текст в изображение в семействе FLUX

## FLUX.1 Kontext

Генерация на уровне лучших решений: точное следование промпту и контекст из нескольких изображений

## Beeble SwitchX

Генерация изображений с помощью узла SwitchX от Beeble

## Bria Background Removal

Аккуратное удаление фона на изображениях

## Bria Fibo

Утилиты редактирования и восстановления от Bria

## Bria Image Editing

Редактирование изображений и генеративная заливка от Bria

## Seedream 5.0 Pro

Быстрая генерация высокого качества от ByteDance

## Seedream 5.0 Lite

Более лёгкий и быстрый вариант от ByteDance

## Nano Banana Pro

Редактирование и генерация изображений на основе Gemini

## Nano Banana 2

Редактирование и генерация изображений с последующими правками

## Nano Banana 2 Lite

Более лёгкий и быстрый вариант Nano Banana

## Grok Image

Генерация текст в изображение от xAI

## Grok Image 2.0

Новейшая модель генерации изображений от xAI

## Grok Image Quality

Генерация изображений Grok с упором на качество

## Ideogram 4.0

Уверенно справляется с текстом на изображениях; поддерживает редактирование

## Ideogram P-Image

Модель редактирования изображений от Ideogram

## Krea 2 T2I

Генерация текст в изображение от Krea

## Luma Image-to-Image

Преобразование изображений с помощью инструкций на естественном языке

## Luma Text-to-Image

Создание изображений по текстовым промптам

## Luma Uni-1

Создание и изменение изображений на естественном языке

## Muse Image 1.0

Агентная генерация и редактирование от Meta со встроенным веб-поиском

## GPT-Image-1

Генерация и редактирование изображений от OpenAI

## GPT-Image-2

Новейшая модель изображений от OpenAI

## Qwen Image 3.0 Pro

Быстрая генерация высокого качества от Qwen

## Recraft V4

Генерация для дизайна с управлением стилем

## Recraft Text-to-Image

Генерация текст в изображение с контролем дизайна

## Reve Image

Генерация изображений от Reve

## Runway Image Generation

Текст в изображение и изображение по референсу от Runway

## Topaz Image Enhance Bloom 2

Творческое увеличение разрешения, добавляющее новые детали и текстуру

## Topaz Image Enhance Wonder 3.5

Увеличение разрешения и восстановление качества изображения

## Что можно делать с моделями изображений

  * **Текст в изображение** : генерировать изображения по текстовому промпту
  * **Редактирование изображений** : изменять существующее изображение: менять содержимое, изменять стиль или ориентироваться на референс
  * **Изображение в изображение** : преобразовывать входное изображение в новую версию, сохраняя его структуру
  * **Увеличение разрешения и улучшение** : повышать разрешение или улучшать качество
  * **Вспомогательные рабочие процессы** : удаление фона, изменение освещения и другое



## Выбор модели по задаче

### Универсальная генерация текст в изображение

Если вам нужно лучшее общее качество при простом текстовом промпте, начните с одного из этих:

  * **FLUX.1 Kontext** (Black Forest Labs): передовая генерация с точным следованием промпту; поддерживает несколько входных изображений для редактирования с учётом контекста
  * **FLUX 1.1 Pro Ultra** (Black Forest Labs): высококлассная генерация в семействе FLUX
  * **GPT-Image-2 / GPT-Image-1.5** (OpenAI): мощная генерация по тексту и редактирование изображений через единый API
  * **Qwen Image 3.0 Pro** (Qwen): быстрая и качественная генерация из семейства Qwen от Alibaba



### Редактирование изображений и инпейтинг

Эти модели предназначены для изменения существующих изображений:

  * **Nano Banana Pro / Nano Banana 2 / Nano Banana 2 Lite** (Google): редактирование и генерация изображений на основе Gemini от Google, отлично подходит для последующих правок в диалоге
  * **Luma Uni-1** (Luma): создание и изменение изображений с помощью инструкций на естественном языке
  * **Muse Image 1.0** (Meta): редактирование на основе инструкций, которое объединяет до 10 референсных изображений в одной правке
  * **Ideogram 4.0** (Ideogram): хорошо справляется с отрисовкой текста на изображениях; поддерживает редактирование с входным изображением



### Удаление фона и утилиты

  * **Bria Background Removal** (Bria): чистое удаление фона на изображениях
  * **Bria Fibo / Bria Image Editing** (Bria): утилиты редактирования и восстановления
  * **Topaz Image Enhance Wonder 3.5 / Bloom 2** (Topaz): upscale и восстановление качества изображения



### Скорость и бюджет

  * **Nano Banana 2 Lite** (Google): более лёгкий и быстрый вариант семейства Nano Banana
  * **Recraft V4 / Recraft Text-to-Image** (Recraft): генерация с ориентацией на дизайн и управлением стилем
  * **Seedream 5.0 Pro / Lite** (ByteDance): быстрая генерация от ByteDance



## Все партнёры по изображениям

Партнёр| Модели  
---|---  
Black Forest Labs| [FLUX 1.1 Pro Ultra](https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image), [FLUX.1 Kontext](https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-1-kontext)  
Beeble| [Beeble SwitchX](https://docs.comfy.org/ru/tutorials/partner-nodes/beeble/beeble-switchx)  
Bria| [Background Removal](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/background-removal), [Fibo](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/fibo), [Image Editing](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/image-editing)  
ByteDance| [Seedream 5.0 Pro](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seedream-5-pro), [Seedream 5.0 Lite](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seedream-5-lite)  
Google| [Nano Banana Pro](https://docs.comfy.org/ru/tutorials/partner-nodes/google/nano-banana-pro), [Nano Banana 2](https://docs.comfy.org/ru/tutorials/partner-nodes/google/nano-banana-2), [Nano Banana 2 Lite](https://docs.comfy.org/ru/tutorials/partner-nodes/google/nano-banana-2-lite)  
Grok| [Grok Image](https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image), [Grok Image 2.0](https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image-2-0), [Grok Image Quality](https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image-quality)  
Ideogram| [Ideogram 4.0](https://docs.comfy.org/ru/tutorials/partner-nodes/ideogram/ideogram-v4), [Ideogram P-Image](https://docs.comfy.org/ru/tutorials/partner-nodes/ideogram/ideogram-p-image)  
Krea| [Krea 2 Text-to-Image](https://docs.comfy.org/ru/tutorials/partner-nodes/krea/krea-2-t2i)  
Luma| [Luma Uni-1](https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-uni-1), [Luma Text-to-Image](https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-text-to-image), [Luma Image-to-Image](https://docs.comfy.org/ru/tutorials/partner-nodes/luma/luma-image-to-image)  
Meta| [Muse Image 1.0](https://docs.comfy.org/ru/tutorials/partner-nodes/meta/muse-image)  
OpenAI| [GPT-Image-2](https://docs.comfy.org/ru/tutorials/partner-nodes/openai/gpt-image-2), [GPT-Image-1.5](https://docs.comfy.org/ru/tutorials/partner-nodes/openai/gpt-image-1)  
Qwen| [Qwen Image 3.0 Pro](https://docs.comfy.org/ru/tutorials/partner-nodes/qwen/qwen-image-3-0-pro)  
Recraft| [Recraft V4](https://docs.comfy.org/ru/tutorials/partner-nodes/recraft/recraft-v4), [Recraft Text-to-Image](https://docs.comfy.org/ru/tutorials/partner-nodes/recraft/recraft-text-to-image)  
Reve| [Reve Image](https://docs.comfy.org/ru/tutorials/partner-nodes/reve/reve-image)  
Runway| [Image Generation](https://docs.comfy.org/ru/tutorials/partner-nodes/runway/image-generation)  
Topaz| [Image Enhance Wonder 3.5](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5), [Image Enhance Bloom 2](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/image-enhance-bloom-2)  
  
Стоимость для каждой модели смотрите на странице [Цены](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing), а ограничения по использованию описаны на странице [Ограничения параллелизма](https://docs.comfy.org/ru/tutorials/partner-nodes/concurrency-limits).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/image/overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/image/overview)

[Провайдеры моделей](https://docs.comfy.org/ru/tutorials/partner-nodes/model-providers)[FLUX 3 Image](https://docs.comfy.org/ru/tutorials/partner-nodes/black-forest-labs/flux-3-image)
