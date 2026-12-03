---
url: https://docs.comfy.org/ru/tutorials/controlnet/depth-controlnet/
title: Depth ControlNet \u0432 ComfyUI: \u0443\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0441\u0442\u0440\u0443\u043a\u0442\u0443\u0440\u043e\u0439 \u0441\u0446\u0435\u043d\u044b - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.651224+00:00
---

# Depth ControlNet в ComfyUI: управление структурой сцены - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/controlnet/depth-controlnet/

## На этой странице

Наверх

  * Введение в карты глубины и Depth ControlNet
    * Сценарии применения карт глубины с ControlNet
  * Пример рабочего процесса ControlNet в ComfyUI
    * 1\. Ассеты рабочего процесса ControlNet
    * 2\. Установка моделей
    * 3\. Пошаговое выполнение рабочего процесса
  * Объединение Depth Control с другими техниками



ControlNet

# Depth ControlNet в ComfyUI: управление структурой сцены

Копировать страницуКопировать страницу

Считывайте карту глубины, подключайте её к ControlNet и сохраняйте заданную пространственную компоновку в архитектуре, портретах и предметной съёмке.

Копировать страницуКопировать страницу

## Введение в карты глубины и Depth ControlNet

Карта глубины представляет собой особый тип изображения, в котором значения в оттенках серого обозначают расстояние между объектами сцены и наблюдателем или камерой. В карте глубины значение яркости обратно пропорционально расстоянию: более светлые области (ближе к белому) указывают на более близкие объекты, а более тёмные (ближе к чёрному) указывают на более удалённые. ![Изображение глубины](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth_input.png) Depth ControlNet представляет собой модель ControlNet, специально обученную понимать и использовать информацию карт глубины. Она помогает ИИ правильно интерпретировать пространственные отношения, благодаря чему сгенерированные изображения соответствуют пространственной структуре, заданной картой глубины, что позволяет точно управлять трёхмерной пространственной компоновкой.

### Сценарии применения карт глубины с ControlNet

Карты глубины находят множество применений в различных сценариях:

  1. **Портретные сцены** : контролируйте пространственное соотношение между объектами и фоном, избегая искажений в таких важных областях, как лица.
  2. **Пейзажные сцены** : контролируйте соотношение переднего, среднего и заднего планов.
  3. **Архитектурные сцены** : контролируйте пространственную структуру и перспективу зданий.
  4. **Презентация продукта** : контролируйте, как продукт отделён от фона и расположен в пространстве.

В этом примере мы будем использовать карту глубины для создания сцены архитектурной визуализации.

## Пример рабочего процесса ControlNet в ComfyUI

### 1\. Ассеты рабочего процесса ControlNet

Скачайте изображение рабочего процесса ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс: ![Depth Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth_controlnet.png)

Изображения, содержащие в метаданных JSON рабочего процесса, можно напрямую перетаскивать в ComfyUI или загружать через меню `Workflows` -> `Open (ctrl+o)`. В это изображение уже включены ссылки для скачивания соответствующих моделей, и при перетаскивании в ComfyUI автоматически появится запрос на скачивание.

Скачайте изображение ниже, которое мы будем использовать в качестве входа: ![Depth Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth_input.png)

### 2\. Установка моделей

Если ваша сеть не позволяет успешно завершить автоматическую загрузку соответствующих моделей, попробуйте скачать модели ниже вручную и поместить их в указанные каталоги:

  * [architecturerealmix_v11.safetensors](https://civitai.com/api/download/models/431755?type=Model&format=SafeTensor&size=full&fp=fp16)
  * [control_v11f1p_sd15_depth_fp16.safetensors](https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/blob/main/control_v11f1p_sd15_depth_fp16.safetensors?download=true)


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── architecturerealmix_v11.safetensors
    │   └── controlnet/
    │       └── control_v11f1p_sd15_depth_fp16.safetensors
    

### 3\. Пошаговое выполнение рабочего процесса

![ComfyUI Workflow - Depth ControlNet Flow Diagram](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/controlnet/flow_diagram_depth.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=7bcb7a518e96e88c6ccb73c1a7eb7087)

  1. Убедитесь, что `Load Checkpoint` может загрузить **architecturerealmix_v11.safetensors**
  2. Убедитесь, что `Load ControlNet` может загрузить **control_v11f1p_sd15_depth_fp16.safetensors**
  3. Нажмите `Upload` в узле `Load Image`, чтобы загрузить изображение глубины, предоставленное ранее
  4. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию изображения



## Объединение Depth Control с другими техниками

В зависимости от творческих потребностей вы можете объединять Depth ControlNet с другими типами ControlNet для получения лучших результатов:

  1. **Глубина + линейный арт** : сохранение пространственных соотношений с усилением контуров; подходит для архитектуры, продуктов и дизайна персонажей.
  2. **Глубина + поза** : управление позой персонажа при сохранении правильных пространственных соотношений; подходит для сцен с персонажами.

Подробнее о совместном использовании нескольких моделей ControlNet см. в примере [Смешивание ControlNet](https://docs.comfy.org/ru/tutorials/controlnet/mixing-controlnets).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/controlnet/depth-controlnet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/controlnet/depth-controlnet)

[Pose ControlNet](https://docs.comfy.org/ru/tutorials/controlnet/pose-controlnet-2-pass)[Depth T2I Adapter](https://docs.comfy.org/ru/tutorials/controlnet/depth-t2i-adapter)
