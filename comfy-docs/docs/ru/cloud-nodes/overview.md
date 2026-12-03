---
url: https://docs.comfy.org/ru/cloud-nodes/overview/
title: \u0423\u0437\u043b\u044b Comfy Cloud - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:23.388064+00:00
---

# Узлы Comfy Cloud - ComfyUI

> Source: https://docs.comfy.org/ru/cloud-nodes/overview/

## На этой странице

Наверх

  * Что это
  * Начало работы
  * Доступные узлы
  * Выставление счетов
  * Ограничения
  * См. также



Узлы Comfy Cloud

# Узлы Comfy Cloud

Копировать страницуКопировать страницу

Запускайте готовые рабочие процессы на GPU Comfy Cloud из локального ComfyUI, без подписки

Копировать страницуКопировать страницу

Узел Comfy Cloud это обычный узел ComfyUI, который отправляет свою задачу на выполнение на собственные GPU Comfy вместо локальной машины. Добавьте его в граф, как любой другой узел. Подписка не требуется: достаточно аккаунта и кредитов, как и для любого другого партнёрского узла.

Узлы Comfy Cloud запускают модели с открытым исходным кодом в облаке. Не путать с партнёрскими узлами.

## Что это

Каждый узел Comfy Cloud запускает один фиксированный рабочий процесс на закреплённой версии модели, поэтому сохранённый граф со временем выдаёт тот же результат. Ваш граф, промпты и входы остаются на вашей машине, кроме того, что узел отправляет для выполнения задачи.

## Начало работы

Узлы Comfy Cloud поставляются с ComfyUI **v0.34.5 или позднее**. Они входят в ядро ComfyUI, поэтому отдельно устанавливать ничего не нужно.

1

Обновить ComfyUI

Обновитесь до v0.34.5 или более поздней версии. Способы обновления для портативной, десктопной и ручной установки описаны в разделе [Как обновить ComfyUI](https://docs.comfy.org/ru/installation/update_comfyui).

2

Перезапустить ComfyUI

Узлы регистрируются только при запуске, поэтому не появятся, пока вы не перезапустите ComfyUI.

3

Найти узел

Найдите в библиотеке узлов **Comfy Cloud** и подключите узел к графу, как любой другой. Каждый узел имеет суффикс `[BETA]` в отображаемом имени.

## Доступные узлы

Восемь узлов на старте: изображения, видео и аудио:

Узел| Модальность  
---|---  
Comfy Cloud Flux 2 Text to Image| Изображение  
Comfy Cloud Mage Flow Text to Image| Изображение  
Comfy Cloud Mage Flow Turbo Text to Image| Изображение  
Comfy Cloud Z-Image Turbo Text to Image| Изображение  
Comfy Cloud MiniMax H3 Text to Video| Видео  
Comfy Cloud MiniMax H3 Image to Video| Видео  
Comfy Cloud MiniMax H3 First-Last Frame to Video| Видео  
Comfy Cloud MiniMax Music 3 Text to Audio| Аудио  
  
## Выставление счетов

Узлы Comfy Cloud оплачиваются покредитно за каждую GPU-секунду, стоимость показывается на узле до запуска. Подписки нет, как нет и ежемесячной минимальной платы.

## Ограничения

  * Собственные LoRA или чекпойнт пока использовать нельзя. Каждый узел предоставляет фиксированный набор размещённых весов. Прямая загрузка запланирована на следующем этапе и недоступна в этом выпуске.



## См. также

  * [Цены Comfy Cloud](https://comfy.org/pricing)
  * [Обзор партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/overview) (отдельный каталог узлов сторонних API)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/cloud-nodes/overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/cloud-nodes/overview)

[Инпейтинг видео с VOID](https://docs.comfy.org/ru/tutorials/utility/void-video-inpainting)[Обзор](https://docs.comfy.org/ru/tutorials/partner-nodes/overview)
