---
url: https://docs.comfy.org/ru/built-in-nodes/VSRDecode/
title: \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 VSR - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.578190+00:00
---

# Декодирование VSR - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VSRDecode/

латентный

# Декодирование VSR - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

VSR Decode превращает латентные представления ключевых кадров из RelayVSR Conditioning обратно в полноценное видео с помощью декодера RelayVSR Flash.

Копировать страницуКопировать страницу

VSR Decode превращает латентные представления ключевых кадров из RelayVSR Conditioning обратно в полноценное видео с помощью декодера RelayVSR Flash. Декодер добавляет свою детализацию поверх бикубического увеличения кадров низкого качества, которые вы передаёте, с коэффициентом x2 или x4, заданным декодером. Количество кадров остаётся неизменным.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`vae`| Декодер RelayVSR Flash, загруженный через Load VAE: `relayvsr_flash_vae_x2_fp32.safetensors` или `relayvsr_flash_vae_x4_fp32.safetensors`. Метаданные файла задают коэффициент увеличения, поэтому файл должен соответствовать модели.| VAE| Да| Н/Д  
`образцы`| Латент, возвращённый сэмплером, содержащий по одному кадру на каждый ключевой кадр.| LATENT| Да| Н/Д  
`изображения`| То же видео низкого качества, которое передаётся в RelayVSR Conditioning.| IMAGE| Да| Н/Д  
`детализация`| Насколько детализация декодера сохраняется поверх бикубического увеличения: 1 — полный вывод модели, 0 — только бикубическое увеличение. (по умолчанию: 1.0)| FLOAT| Да| от 0.0 до 1.0 (шаг: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Увеличенное видео с восстановленными кадрами.| IMAGE  
  
## Примечания

  * Передавайте одно и то же видео низкого качества в оба узла. Декодер читает его покадрово, поэтому несовпадение длины или разрешения приведёт к неверному или нарушенному результату.
  * Уменьшение `detail` смягчает восстановленную детализацию и приближает выход к обычному бикубическому увеличению, что может помочь при очень зашумлённых источниках.



> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VSRDecode/ru.md)

* * *

**Source fingerprint (SHA-256):** `946ac04bc9f205fd6d1088554caaa16238086e570f212e747b166e3fb0d9b3c5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VSRDecode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VSRDecode)

[Получить размер latent изображения/видео](https://docs.comfy.org/ru/built-in-nodes/GetLatentSize)[Загрузить модель ControlNet](https://docs.comfy.org/ru/built-in-nodes/ControlNetLoader)
