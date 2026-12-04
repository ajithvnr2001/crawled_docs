---
url: https://docs.comfy.org/ru/built-in-nodes/AudioMerge/
title: \u0410\u0443\u0434\u0438\u043e - \u0421\u043b\u0438\u044f\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.662234+00:00
---

# Аудио - Слияние - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AudioMerge/

аудио

# Аудио - Слияние - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел AudioMerge объединяет две аудиодорожки путем наложения их波形.

Копировать страницуКопировать страницу

Узел AudioMerge объединяет две аудиодорожки путем наложения их波形. Он автоматически согласовывает частоты дискретизации обоих аудиовходов и выравнивает их длину перед объединением. Узел предоставляет несколько математических методов для комбинирования аудиосигналов и гарантирует, что выходной сигнал остается в пределах допустимого уровня громкости.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio1`| Первый аудиовход для объединения| AUDIO| Да| -  
`audio2`| Второй аудиовход для объединения| AUDIO| Да| -  
`метод_слияния`| Метод, используемый для комбинирования аудиоволн.| COMBO| Да| `"add"`  
`"mean"`  
`"subtract"`  
`"multiply"`  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Выходной объединенный аудиосигнал, содержащий комбинированную форму волны и частоту дискретизации| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AudioMerge/ru.md)

* * *

**Source fingerprint (SHA-256):** `2a4a7da42835efd03cc67002e617a70c0514524a0ac0ed61d57e499c1283be95`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AudioMerge.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AudioMerge)

[Эквалайзер (3-полосный)](https://docs.comfy.org/ru/built-in-nodes/AudioEqualizer3Band)[Пустой аудио](https://docs.comfy.org/ru/built-in-nodes/EmptyAudio)
