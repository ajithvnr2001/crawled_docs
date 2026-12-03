---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image-quality/
title: Grok Imagine Image Quality \u0432 ComfyUI: \u0432\u044b\u0432\u0435\u0434\u0435\u043d\u043d\u0430\u044f \u0438\u0437 \u044d\u043a\u0441\u043f\u043b\u0443\u0430\u0442\u0430\u0446\u0438\u0438 \u043c\u043e\u0434\u0435\u043b\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:33.818965+00:00
---

# Grok Imagine Image Quality в ComfyUI: выведенная из эксплуатации модель изображений - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image-quality/

## На этой странице

Наверх

  * Для чего подходит Grok Imagine Image Quality
  * Примеры выходов
  * Grok Imagine Image Quality: генерация
    * Обзор рабочего процесса
    * Как запустить



Grok

# Grok Imagine Image Quality в ComfyUI: выведенная из эксплуатации модель изображений

Копировать страницуКопировать страницу

Как теперь работает выведенная из эксплуатации Grok Imagine Image Quality в ComfyUI и какую модель использовать вместо неё.

Копировать страницуКопировать страницу

**Снято с поддержки** : xAI сняла `grok-imagine-image-quality` с поддержки. Этот вариант остаётся в списке моделей узла, а запуски теперь идут в `grok-imagine-image-2.0` с низким качеством. Для новых задач используйте [Grok Imagine Image 2.0](https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image-2-0): управление качеством доступно там напрямую.

Grok Imagine Image Quality была более точной моделью изображений от xAI, доступной в ComfyUI через партнёрские узлы Grok. По сравнению со стандартной моделью изображений Grok она давала улучшенную детализацию, лучший рендеринг текста и более широкий творческий контроль.

## Для чего подходит Grok Imagine Image Quality

  * **Улучшенная детализация** : более точный результат, чем у стандартной модели изображений Grok
  * **Улучшенный рендеринг текста** : справляется с промптами, содержащими текст, который вы хотите видеть на изображении
  * **Более широкий творческий контроль** : больше контроля над сгенерированным результатом по сравнению со стандартной моделью
  * **Варианты разрешения** : результат в 1K или 2K



## Примеры выходов

Пример выхода из шаблона: ![Выход генерации Grok Imagine Image Quality](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_quality_image_generation.png)

Чтобы использовать Партнёрские узлы, убедитесь, что вы правильно авторизованы и находитесь в разрешённой сетевой среде. Обратитесь к разделу [Обзор партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/overview) документации, чтобы узнать конкретные требования к использованию Партнёрских узлов.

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

## Grok Imagine Image Quality: генерация

Этот шаблон по-прежнему выбирает `grok-imagine-image-quality`. Запуски обслуживает `grok-imagine-image-2.0` с низким качеством. ![Предпросмотр рабочего процесса генерации Grok Imagine Image Quality](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_image_quality_image_generation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «Grok Imagine Image Quality» в Библиотеке шаблонов

![Выход генерации Grok Imagine Image Quality](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_quality_image_generation.png)

### Обзор рабочего процесса

Этот рабочий процесс использует два узла:

  * **GrokImageNode** : основной узел, настроенный на модель `grok-imagine-image-quality`
  * **SaveImage** : сохраняет сгенерированное изображение



### Как запустить

  1. **Введите промпт** : опишите сцену и текст, который хотите видеть на изображении, в узле **GrokImageNode**
  2. **Выберите соотношение сторон** : выберите из доступных вариантов
  3. **Установите разрешение** : `1K` или `2K`
  4. **Нажмите Queue** : нажмите `Ctrl+Enter`, чтобы сгенерировать



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/grok/grok-image-quality.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/grok/grok-image-quality)

[Grok Image 2 0](https://docs.comfy.org/ru/tutorials/partner-nodes/grok/grok-image-2-0)[HitPaw](https://docs.comfy.org/ru/tutorials/partner-nodes/hitpaw/overview)
