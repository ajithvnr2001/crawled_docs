---
url: https://docs.comfy.org/ru/built-in-nodes/VAEDecodeTripoSplat/
title: TripoSplat \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:17.583083+00:00
---

# TripoSplat Декодирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VAEDecodeTripoSplat/

Triposplat

# TripoSplat Декодирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Декодирование скрытого представления TripoSplat в 3D-гауссов сплэт.

Копировать страницуКопировать страницу

Декодирование скрытого представления TripoSplat в 3D-гауссов сплэт. Этот узел принимает сэмплированное скрытое представление из модели TripoSplat и восстанавливает его в виде набора 3D-гауссианов, плотность которых можно регулировать, изменяя количество создаваемых гауссианов.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`samples`| Скрытые сэмплы для декодирования. Если сэмплы содержат вложенный поток камеры наряду со скрытым представлением, декодируется только поток скрытого представления.| LATENT| Да| -  
`vae`| Декодер VAE TripoSplat| VAE| Да| -  
`num_gaussians`| Количество генерируемых гауссианов (округляется до числа, кратного 32). Значение 262144 соответствует плотности точек октодерева; большее значение приводит к избыточной выборке тех же точек (плотнее, но без новых деталей) и требует пропорционально больше видеопамяти/времени. По умолчанию: 262144| INT| Да| 32 до 1048576 (step: 32)  
`seed`| Задает зерно для сэмплера точек октодерева (глобальный ГПСЧ) для детерминированного декодирования. По умолчанию: 0| INT| Да| 0 до 18446744073709551615  
  
**Примечание:** Значение `num_gaussians` автоматически ограничивается допустимым диапазоном и округляется до числа, кратного настройке декодера VAE (количество гауссианов на точку). Фактическое используемое число может незначительно отличаться от введённого значения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`splat`| Декодированный 3D-гауссов сплэт, содержащий положения, масштабы, вращения, непрозрачности и коэффициенты сферических гармоник.| SPLAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEDecodeTripoSplat/ru.md)

* * *

**Source fingerprint (SHA-256):** `5c2b21cee31c68a6440ab4c7156e0d5c041ce7264f6467a508dc41e2eb0dc598`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VAEDecodeTripoSplat.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VAEDecodeTripoSplat)

[TripoSplat Предпросмотр Сэмплирования](https://docs.comfy.org/ru/built-in-nodes/TripoSplatSamplingPreview)[VOIDWarpedNoise](https://docs.comfy.org/ru/built-in-nodes/VOIDWarpedNoise)
