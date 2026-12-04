---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyFlux2LatentImage/
title: \u041f\u0443\u0441\u0442\u043e\u0439 Flux 2 latent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.264000+00:00
---

# Пустой Flux 2 latent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyFlux2LatentImage/

FLUX

# Пустой Flux 2 latent - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Empty Flux 2 Latent создаёт пустое латентное представление, заполненное нулями.

Копировать страницуКопировать страницу

Узел Empty Flux 2 Latent создаёт пустое латентное представление, заполненное нулями. Оно используется как начальная точка для процесса удаления шума моделью Flux. Размеры латентного представления берутся из входных значений ширины и высоты, каждое из которых делится на 16.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина итогового изображения для генерации. Ширина латентного представления будет равна этому значению, разделённому на 16. Значение по умолчанию — 1024.| INT| Да| 16–16384  
`высота`| Высота итогового изображения для генерации. Высота латентного представления будет равна этому значению, разделённому на 16. Значение по умолчанию — 1024.| INT| Да| 16–16384  
`размер_пакета`| Количество латентных образцов для генерации в одном пакете. Значение по умолчанию — 1.| INT| Нет| 1–4096  
  
**Примечание:** Входы `width` и `height` используют шаг 16, поэтому они должны быть кратны 16. Это связано с тем, что узел делит их на этот коэффициент для создания размеров латентного представления.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Латентный тензор, заполненный нулями. Форма — `[batch_size, 128, height // 16, width // 16]`.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyFlux2LatentImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `f8356568f0ab521a3f246d1f672492e74f9a2f449694961b913bd14a5f0f3878`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyFlux2LatentImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyFlux2LatentImage)

[Пустое латентное видео Cosmos](https://docs.comfy.org/ru/built-in-nodes/EmptyCosmosLatentVideo)[Пустое HiDream-O1 латентное изображение](https://docs.comfy.org/ru/built-in-nodes/EmptyHiDreamO1LatentImage)
