---
url: https://docs.comfy.org/ru/built-in-nodes/LatentInterpolate/
title: \u0418\u043d\u0442\u0435\u0440\u043f\u043e\u043b\u044f\u0446\u0438\u044f \u043b\u0430\u0442\u0435\u043d\u0442\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.295224+00:00
---

# Интерполяция латента - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentInterpolate/

Advanced

# Интерполяция латента - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentInterpolate предназначен для выполнения интерполяции между двумя наборами латентных (скрытых) выборок на основе заданного коэффициента

Копировать страницуКопировать страницу

Узел `LatentInterpolate` предназначен для выполнения интерполяции между двумя наборами латентных (скрытых) выборок на основе заданного коэффициента, смешивая характеристики обоих наборов для получения нового, промежуточного набора латентных выборок.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`образцы1`| Первый набор латентных выборок для интерполяции. Служит начальной точкой процесса интерполяции.| `LATENT`  
`образцы2`| Второй набор латентных выборок для интерполяции. Служит конечной точкой процесса интерполяции.| `LATENT`  
`соотношение`| Число с плавающей точкой, определяющее вес каждого набора выборок в интерполированном результате. Коэффициент 0 создает копию первого набора, а коэффициент 1 — копию второго набора.| `FLOAT`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`latent`| Результатом является новый набор латентных выборок, представляющий интерполированное состояние между двумя входными наборами на основе заданного коэффициента.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentInterpolate/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentInterpolate.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentInterpolate)

[LatentCutToBatch](https://docs.comfy.org/ru/built-in-nodes/LatentCutToBatch)[Умножить латент](https://docs.comfy.org/ru/built-in-nodes/LatentMultiply)
