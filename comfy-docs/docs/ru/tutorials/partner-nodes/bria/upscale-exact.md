---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/bria/upscale-exact/
title: Bria Upscale Exact \u0432 ComfyUI: \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u0434\u043e 4x - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:30.815171+00:00
---

# Bria Upscale Exact в ComfyUI: увеличение изображения до 4x - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/bria/upscale-exact/

## На этой странице

Наверх

  * Bria Upscale Exact
  * Что важно знать



Bria

# Bria Upscale Exact в ComfyUI: увеличение изображения до 4x

Копировать страницуКопировать страницу

Увеличивайте изображение до 4x с партнёрским узлом Bria Upscale Exact в ComfyUI, сохраняя исходные детали при лимите вывода в 70 мегапикселей.

Копировать страницуКопировать страницу

Bria Upscale Exact увеличивает изображение в выбранное вами число раз, от 1x до 4x, и попутно восстанавливает мелкую текстуру и чёткие рёбра. Узел не перегенерирует картинку, поэтому увеличенный кадр остаётся верным источнику. Текстового промпта нет: узел реконструирует детали, а не рисует новое содержимое.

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

## Bria Upscale Exact

Шаблон увеличивает фотографию товара 512x512 в 4 раза до 2048x2048 и размещает вход и результат рядом друг с другом в узле **Image Compare**. ![Предпросмотр рабочего процесса Bria Upscale Exact](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact-1.webp)

## Скачать рабочий процесс

Скачайте JSON или найдите «Image Upscale: Bria Upscale Exact» в библиотеке шаблонов

**Входной материал**

## pocket_watch_on_linen.png

Загрузите в узел `LoadImage`. Источник 512x512, увеличенный в шаблоне в 4 раза

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pocket_watch_on_linen.png)![Результат Bria Upscale Exact](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_upscale_exact.png)

## Что важно знать

  * **Коэффициент** : `upscale_factor` принимает любое значение от 1.0 до 4.0 с шагом 0.1 и умножает обе стороны. Результат ограничен 70 мегапикселями.
  * **Превышение лимита** : при выключенном `auto_downscale` изображение, которое превысило бы лимит, останавливается с ошибкой, где указан наибольший поддерживаемый коэффициент. Включите его, чтобы узел сам выбрал этот коэффициент или сначала уменьшил вход размером более 16,777,216 пикселей (4096x4096).
  * **Ограничения входа** : не менее 256x256, не более 16,777,216 пикселей (4096x4096), соотношение сторон не более 15.9:1.
  * **Сид** : меняет только мелкие детали, которые добавляет модель. Один и тот же сид и одно и то же изображение дают одинаковый результат.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/bria/upscale-exact.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/bria/upscale-exact)

[Beeble Switchx](https://docs.comfy.org/ru/tutorials/partner-nodes/beeble/beeble-switchx)[Примерка продукта](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/product-compositing)
