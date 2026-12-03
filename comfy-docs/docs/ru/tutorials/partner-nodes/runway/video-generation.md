---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/runway/video-generation/
title: Runway Gen4 Turbo \u0432 ComfyUI: \u0440\u0430\u0431\u043e\u0447\u0438\u0439 \u043f\u0440\u043e\u0446\u0435\u0441\u0441 \u00ab\u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e\u00bb - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:39.679067+00:00
---

# Runway Gen4 Turbo в ComfyUI: рабочий процесс «изображение в видео» - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/runway/video-generation/

## На этой странице

Наверх

  * В чём сильные стороны Runway Video Generation
    * Устаревшие рабочие процессы и замены
  * Рабочий процесс Gen4 turbo Image-to-Video
    * 1\. Скачивание файла рабочего процесса
    * 2\. Выполните рабочий процесс шаг за шагом



Runway

# Runway Gen4 Turbo в ComfyUI: рабочий процесс «изображение в видео»

Копировать страницуКопировать страницу

Создайте видео из неподвижного изображения в ComfyUI с помощью партнёрского узла Runway Gen4 Turbo, настраивая длительность и соотношение сторон.

Копировать страницуКопировать страницу

Runway: компания, специализирующаяся на генеративном ИИ и предоставляющая мощные возможности генерации видео. Сейчас ComfyUI интегрировал API Runway, поэтому вы можете напрямую использовать соответствующие узлы в ComfyUI для генерации видео. Сейчас ComfyUI нативно поддерживает следующие модели генерации видео Runway:

  * Runway Gen4 turbo



**End of life (EOL)** : **Runway Gen3a Turbo** и **Runway First-Last-Frame to Video** достигли конца жизненного цикла **30 июля 2026 года**. В этот день Runway вывела Gen-3 Alpha Turbo из эксплуатации. Связанные Партнёрские узлы (`RunwayImageToVideoNodeGen3a`, `RunwayFirstLastFrameNode`) и шаблоны рабочих процессов устарели и больше не поддерживаются.

## В чём сильные стороны Runway Video Generation

  * **Генерация видео из изображения** : узел `Runway Gen4 turbo` создаёт видео из входного изображения и текстового промпта, описывающего содержимое видео
  * **Настраиваемая длительность видео** : измените параметр `duration`, чтобы задать длительность видео
  * **Настраиваемое соотношение сторон** : измените параметр `ratio`, чтобы задать соотношение сторон видео



**Прекращение поддержки (EOL)** : **Runway Gen3a Turbo** и **Runway First-Last-Frame to Video** были сняты с поддержки **30 июля 2026 года**. В этот день Runway прекратила поддержку Gen-3 Alpha Turbo. Соответствующие партнёрские узлы (`RunwayImageToVideoNodeGen3a`, `RunwayFirstLastFrameNode`) и шаблоны рабочих процессов устарели и больше не поддерживаются.

### Устаревшие рабочие процессы и замены

Удалённый шаблон| Рекомендуемая замена  
---|---  
`api_runway_gen3a_turbo_image_to_video`| [`api_runway_gen4_turbo_image_to_video`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_runway_gen4_turbo_image_to_video.json) (Gen4 Turbo)  
`api_runway_first_last_frame`| [Kling 3.0 FLF2V](https://docs.comfy.org/ru/tutorials/partner-nodes/kling/kling-3-0) (`api_kling_v3_flf2v`) или другие шаблоны для генерации по первому и последнему кадру  
  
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

## Рабочий процесс Gen4 turbo Image-to-Video

### 1\. Скачивание файла рабочего процесса

Видео ниже содержит информацию о рабочем процессе в своих `metadata`. Скачайте его и перетащите в ComfyUI, чтобы загрузить соответствующий рабочий процесс. [Скачать файл рабочего процесса в формате Json](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/gen4_turbo_image_to_video/runway_gen4_turo_image_to_video.json) Скачайте изображение ниже и используйте его как входное изображение ![ComfyUI Runway gen4 turbo image to video Input Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/gen4_turbo_image_to_video/godfather.jpg)

### 2\. Выполните рабочий процесс шаг за шагом

![ComfyUI Runway gen4 turbo image to video Step Guide](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/runway/runway_gen4_turbo_image_to_video_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=1c2df6f00cd1a0fc221a058621cd1449) Можете ориентироваться на номера на изображении, чтобы выполнить базовый рабочий процесс «изображение в видео»:

  1. В узле `Load Image` загрузите предоставленное входное изображение
  2. В узле `Runway Gen4 turbo` задайте `prompt` с описанием содержимого видео, измените параметр `duration`, чтобы задать длительность видео, и параметр `ratio`, чтобы задать соотношение сторон видео
  3. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию видео.
  4. После того как API вернёт результаты, вы сможете просмотреть сгенерированное видео в узле `Save Video` (правый клик для сохранения). Соответствующее видео также будет сохранено в каталог `ComfyUI/output/`.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/runway/video-generation.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/runway/video-generation)

[Pruna P-Video Upscale](https://docs.comfy.org/ru/tutorials/partner-nodes/pruna/p-video-upscale)[MAGI-2](https://docs.comfy.org/ru/tutorials/partner-nodes/sandbase/magi-2)
