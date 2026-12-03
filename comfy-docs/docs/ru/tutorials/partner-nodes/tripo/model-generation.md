---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/tripo/model-generation/
title: Tripo \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f 3D-\u043c\u043e\u0434\u0435\u043b\u0435\u0439 \u043f\u043e \u0442\u0435\u043a\u0441\u0442\u0443, \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f\u043c \u0438 \u043d\u0435\u0441\u043a\u043e\u043b\u044c\u043a\u0438\u043c \u0432\u0438\u0434\u0430\u043c - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:40.610242+00:00
---

# Tripo в ComfyUI: генерация 3D-моделей по тексту, изображениям и нескольким видам - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/tripo/model-generation/

## На этой странице

Наверх

  * Что умеет Tripo Model Generation
  * Рабочий процесс Text-to-Model
    * 2\. Выполните рабочий процесс по шагам
  * Рабочий процесс Image-to-Model
    * 2\. Выполните рабочий процесс шаг за шагом
  * Рабочий процесс генерации модели по нескольким видам
    * 2\. Выполните рабочий процесс по шагам
  * Последующая обработка той же задачи



Tripo

# Tripo в ComfyUI: генерация 3D-моделей по тексту, изображениям и нескольким видам

Копировать страницуКопировать страницу

Генерируйте 3D-модели в ComfyUI из текста, изображений или нескольких видов с помощью партнёрских узлов Tripo и запускайте задачи по тому же ID.

Копировать страницуКопировать страницу

Tripo AI специализируется на генеративном 3D-моделировании с помощью ИИ. Компания предоставляет удобные платформы и сервисы API, которые позволяют быстро преобразовывать текстовые промпты или 2D-изображения (одно или несколько) в высококачественные 3D-модели. В ComfyUI теперь нативно интегрирован соответствующий API Tripo, что позволяет удобно использовать связанные с ним узлы в ComfyUI для генерации моделей.

## Что умеет Tripo Model Generation

Сейчас партнёрские узлы ComfyUI поддерживают следующие возможности генерации моделей Tripo:

  * Текст в модель
  * Изображение в модель
  * Генерация модели по нескольким ракурсам
  * Создание риг-модели
  * Ретаргетинг риг-модели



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

## Рабочий процесс Text-to-Model

Сгенерируйте 3D-модель по текстовому промпту с помощью возможностей Tripo «текст в модель». ![Предпросмотр рабочего процесса Tripo Text-to-Model](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_text_to_model-1.webp)

## Запустить Text-to-Model в облаке

Попробуйте рабочий процесс Text-to-Model сразу в Comfy Cloud.

## Скачать рабочий процесс Text-to-Model

Скачайте JSON, чтобы запустить его локально в ComfyUI.

### 2\. Выполните рабочий процесс по шагам

![Пошаговое руководство по ComfyUI Tripo Text to Model](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/api_nodes/tripo/tripo_text_to_model_step_guide.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=b25199fbdd5c00f3fd8a1b587586bbed) Ориентируйтесь на номера на изображении, чтобы выполнить базовый рабочий процесс «текст в модель»:

  1. В узле `Tripo: Text to Model` введите промпт в поле `prompt`
     * model: можно выбрать разные модели
     * style: можно задать разные стили
     * texture_quality: можно задать разное качество текстуры
  2. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию модели. После завершения рабочего процесса соответствующая модель автоматически сохранится в каталог `ComfyUI/output/`
  3. В узле `Preview 3D` нажмите, чтобы развернуть меню
  4. Выберите `Export`, чтобы сразу экспортировать соответствующую модель



## Рабочий процесс Image-to-Model

Генерируйте 3D-модель по одному входному изображению. ![Предпросмотр рабочего процесса Tripo Image-to-Model](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_image_to_model-1.webp)

## Запустить Image-to-Model в облаке

Попробуйте рабочий процесс Image-to-Model прямо сейчас в Comfy Cloud.

## Скачать рабочий процесс Image-to-Model

Скачайте JSON, чтобы запустить его локально в ComfyUI.

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/tripo/image_to_model/panda.jpg)

### 2\. Выполните рабочий процесс шаг за шагом

![Пошаговое руководство по Tripo Text to Model в ComfyUI](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/tripo/tripo_image_to_model_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=302a46095bbb73ea478f441fa489b763) Ориентируйтесь на номера на изображении, чтобы выполнить базовый рабочий процесс image-to-model:

  1. В узле `Load Image` загрузите предоставленное входное изображение
  2. В узле `Tripo: Image to Model` измените соответствующие настройки параметров 
     * model: можно выбрать разные модели
     * style: можно задать разные стили
     * texture_quality: можно задать разное качество текстуры
  3. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию модели. После завершения рабочего процесса соответствующая модель будет автоматически сохранена в каталог `ComfyUI/output/`
  4. Инструкции по скачиванию модели см. в разделе text-to-model



## Рабочий процесс генерации модели по нескольким видам

Генерируйте 3D-модель по изображениям нескольких видов для повышенной точности. ![Предпросмотр рабочего процесса Tripo по генерации модели из нескольких видов](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_multiview_to_model-1.webp)

## Запустить Multiview-to-Model в облаке

Попробуйте рабочий процесс Multiview-to-Model сразу в Comfy Cloud.

## Скачать рабочий процесс Multiview-to-Model

Скачайте JSON, чтобы запустить его локально в ComfyUI.

![Вид спереди](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/tripo/multiview_to_image/front.jpg) ![Вид сзади](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/tripo/multiview_to_image/back.jpg)

### 2\. Выполните рабочий процесс по шагам

![Пошаговое руководство Tripo Text to Model в ComfyUI](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/api_nodes/tripo/tripo_multiview_to_model_step_guide.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=5c4abf93f36e2ea96202c7cdb92d9917) Можно ориентироваться на номера на изображении, чтобы выполнить базовый рабочий процесс генерации модели по нескольким видам:

  1. В узлах `Load Image` загрузите предоставленные входные изображения соответственно
  2. В узле `Tripo: Image to Model` измените соответствующие настройки параметров 
     * model: можно выбрать разные модели
     * style: можно задать разные стили
     * texture_quality: можно задать разное качество текстуры
  3. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию модели. После завершения рабочего процесса соответствующая модель будет автоматически сохранена в каталог `ComfyUI/output/`
  4. Для других входных видов можно обратиться к схеме шагов и установить соответствующий режим узла в `Always`, чтобы включить его
  5. О том, как скачать модель, см. инструкции в разделе генерации модели по тексту



## Последующая обработка той же задачи

Соответствующие узлы Tripo обеспечивают последующую обработку для одной и той же задачи. Вам достаточно указать соответствующий `model_task_id` в нужных узлах. Мы также предусмотрели соответствующие узлы в соответствующих шаблонах. Кроме того, при необходимости вы можете изменить режим соответствующего узла, чтобы включить его. ![Tripo Task Processing](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/tripo/other_nodes.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ad7966d458e1d327c98d2b21eccdd7a4)

Сгенерированные модели скачиваются в ваш выходной каталог сразу после завершения задачи, поэтому файл модели сохраняется независимо от Tripo. А идентификаторы задач не сохраняются. Tripo хранит запись о задаче в течение 7 дней после её завершения (действует с 1 декабря 2026 года), поэтому повторный запуск сохранённого рабочего процесса более чем через 7 дней со старым `model_task_id` завершится ошибкой в узле последующей обработки. Чтобы продолжить, подключите `Tripo: Import Model` к файлу модели в вашем выходном каталоге и используйте его новый `model_task_id`.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/tripo/model-generation.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/tripo/model-generation)

[Tripo 3.1](https://docs.comfy.org/ru/tutorials/partner-nodes/tripo/tripo-3-1)[Обзор](https://docs.comfy.org/ru/tutorials/partner-nodes/audio/overview)
