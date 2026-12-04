---
url: https://docs.comfy.org/ru/built-in-nodes/QuiverTextToSVGNode/
title: \u041f\u0440\u0435\u043e\u0431\u0440\u0430\u0437\u043e\u0432\u0430\u043d\u0438\u0435 \u0442\u0435\u043a\u0441\u0442\u0430 \u0432 SVG \u0441 Quiver (\u0443\u0441\u0442\u0430\u0440\u0435\u0432\u0448\u0430\u044f \u0432\u0435\u0440\u0441\u0438\u044f) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:51.099954+00:00
---

# Преобразование текста в SVG с Quiver (устаревшая версия) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/QuiverTextToSVGNode/

Quiver

# Преобразование текста в SVG с Quiver (устаревшая версия) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Quiver Text to SVG создаёт изображение Scalable Vector Graphic (SVG) из текстового описания с использованием моделей Quiver AI.

Копировать страницуКопировать страницу

Узел Quiver Text to SVG создаёт изображение Scalable Vector Graphic (SVG) из текстового описания с использованием моделей Quiver AI. При необходимости можно предоставить эталонные изображения и инструкции по стилю, чтобы управлять процессом генерации. **Примечание:** В исходном коде этот узел помечен как устаревший.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовое описание желаемого выходного SVG. Это основная инструкция для того, что нужно сгенерировать.| STRING| Да| N/A  
`instructions`| Дополнительные указания по стилю или форматированию. Это необязательный расширенный параметр.| STRING| Нет| N/A  
`reference_images`| До 4 эталонных изображений для управления генерацией. Это необязательный вход.| IMAGE| Нет| от 0 до 4 изображений  
`model`| Модель для генерации SVG. При выборе модели отображаются дополнительные параметры, относящиеся к этой модели: `temperature`, `top_p` и `presence_penalty`.| DYNAMIC_COMBO| Да| `"arrow-2"`  
`"arrow-2-telos"`  
`seed`| `seed` для определения, следует ли перезапускать узел; фактические результаты недетерминированы независимо от `seed`. По умолчанию: 0.| INT| Да| от 0 до 2147483647  
`reasoning_effort`| Сколько рассуждений модель выполняет перед отрисовкой. Более высокие уровни повышают детализацию и требуют больше токенов. Используется только моделями Arrow 2 (по умолчанию: “high”).| COMBO| Нет| `"low"`  
`"medium"`  
`"high"`  
`"xhigh"`  
  
**Примечание:** Вход `reference_images` принимает максимум 4 изображения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`SVG`| Сгенерированное изображение Scalable Vector Graphic (SVG).| SVG  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QuiverTextToSVGNode/ru.md)

* * *

* * *

**Source fingerprint (SHA-256):** `9c85e3be6047e8621f4682aee2be43eee7d6a93d2851ef99ce7adb5ead1fec5e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/QuiverTextToSVGNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/QuiverTextToSVGNode)

[Quiver: изображение в SVG](https://docs.comfy.org/ru/built-in-nodes/QuiverImageToSVGNodeV2)[Преобразование текста в SVG с Quiver](https://docs.comfy.org/ru/built-in-nodes/QuiverTextToSVGNodeV2)
