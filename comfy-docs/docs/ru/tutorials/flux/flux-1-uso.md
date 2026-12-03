---
url: https://docs.comfy.org/ru/tutorials/flux/flux-1-uso/
title: ByteDance USO \u0432 ComfyUI: \u0440\u0430\u0431\u043e\u0447\u0438\u0435 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u044b \u0441\u043e \u0441\u0442\u0438\u043b\u0435\u0432\u044b\u043c\u0438 \u0438 \u0441\u0443\u0431\u044a\u0435\u043a\u0442\u043d\u044b\u043c\u0438 \u0440\u0435\u0444\u0435\u0440\u0435\u043d\u0441\u0430\u043c\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:26.616235+00:00
---

# ByteDance USO в ComfyUI: рабочие процессы со стилевыми и субъектными референсами - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux-1-uso/

## На этой странице

Наверх

  * Нативный рабочий процесс ByteDance USO в ComfyUI
    * Генерация по референсным изображениям FLUX.1 Dev USO
    * 1\. Рабочий процесс и входные данные
    * 2\. Ссылки на модели
    * 3\. Инструкции по рабочему процессу
    * 4\. Дополнительные примечания



FLUX

# ByteDance USO в ComfyUI: рабочие процессы со стилевыми и субъектными референсами

Копировать страницуКопировать страницу

Запустите ByteDance USO на FLUX.1-dev в ComfyUI, чтобы сохранить идентичность субъекта, перенести художественный стиль или объединить оба подхода.

Копировать страницуКопировать страницу

**USO (Unified Style-Subject Optimized)** : модель, разработанная командой UXO компании ByteDance, которая объединяет задачи генерации по стилю и по субъекту. Построенная на архитектуре FLUX.1-dev, модель достигает как сходства стиля, так и согласованности субъекта благодаря разделённому обучению (disentangled learning) и обучению со стилевым вознаграждением (SRL). USO поддерживает три основных подхода:

  * **Subject-Driven** : помещает субъектов в новые сцены, сохраняя согласованность идентичности
  * **Style-Driven** : применяет художественные стили к новому содержимому на основе референсных изображений
  * **Combined** : использует референсы субъекта и стиля одновременно

**Полезные ссылки**

  * [Страница проекта](https://bytedance.github.io/USO/)
  * [GitHub](https://github.com/bytedance/USO)
  * [Веса модели](https://huggingface.co/bytedance-research/USO)



## Нативный рабочий процесс ByteDance USO в ComfyUI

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

### Генерация по референсным изображениям FLUX.1 Dev USO

Используйте референсные изображения, чтобы управлять и стилем, и субъектом. Сохраните лицо персонажа, меняя художественный стиль, или применяйте художественные стили к новым сценам. ![Превью рабочего процесса с референсным изображением FLUX.1 Dev USO](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux1_dev_uso_reference_image_gen-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON рабочего процесса и перетащите его в ComfyUI

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flux1_dev_uso_reference_image_gen_input_image.png

узел `LoadImage` 47 · `flux1_dev_uso_reference_image_gen_input_image.png`

![flux1_dev_uso_reference_image_gen_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux1_dev_uso_reference_image_gen_input_image.png)

**Пример вывода**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux1_dev_uso_reference_image_gen_input_image.png)![Пример вывода FLUX.1 Dev USO](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux1_dev_uso_reference_image_gen.png)

### 1\. Рабочий процесс и входные данные

### 2\. Ссылки на модели

**чекпойнты**

  * [flux1-dev-fp8.safetensors](https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev-fp8.safetensors)

**loras**

  * [uso-flux1-dit-lora-v1.safetensors](https://huggingface.co/Comfy-Org/USO_1.0_Repackaged/blob/main/split_files/loras/uso-flux1-dit-lora-v1.safetensors)

**model_patches**

  * [uso-flux1-projector-v1.safetensors](https://huggingface.co/Comfy-Org/USO_1.0_Repackaged/blob/main/split_files/model_patches/uso-flux1-projector-v1.safetensors)

**clip_visions**

  * [sigclip_vision_patch14_384.safetensors](https://huggingface.co/Comfy-Org/sigclip_vision_384/blob/main/sigclip_vision_patch14_384.safetensors)

Скачайте все модели и поместите их в следующие каталоги:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── flux1-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   └── uso-flux1-dit-lora-v1.safetensors
    │   ├── 📂 model_patches/
    │   │   └── uso-flux1-projector-v1.safetensors
    │   ├── 📂 clip_visions/
    │   │   └── sigclip_vision_patch14_384.safetensors
    

### 3\. Инструкции по рабочему процессу

![Инструкции по рабочему процессу](https://mintcdn.com/dripart/3zBG7o3F8mQK7Rdk/images/tutorial/flux/flux1_uso_reference_image_gen.jpg?fit=max&auto=format&n=3zBG7o3F8mQK7Rdk&q=85&s=60e1dc7cccd4b732ff2a6e24767d7630)

  1. Загрузите модели: 
     * 1.1 Убедитесь, что в узле `Load Checkpoint` загружен `flux1-dev-fp8.safetensors`
     * 1.2 Убедитесь, что в узле `LoraLoaderModelOnly` загружен `dit_lora.safetensors`
     * 1.3 Убедитесь, что в узле `ModelPatchLoader` загружен `projector.safetensors`
     * 1.4 Убедитесь, что в узле `Load CLIP Vision` загружен `sigclip_vision_patch14_384.safetensors`
  2. Референс содержимого: 
     * 2.1 Нажмите `Upload`, чтобы загрузить предоставленное нами входное изображение
     * 2.2 Узел `ImageScaleToMaxDimension` масштабирует входное изображение для референса содержимого: 512px лучше сохраняет черты персонажа, но если вы подаёте на вход только голову персонажа, на итоговом изображении персонаж часто занимает слишком много места. Значение 1024px даёт заметно лучшие результаты.
  3. В примере мы используем только входное изображение `content reference`. Если вы хотите использовать входное изображение `style reference`, нажмите `Ctrl-B`, чтобы обойти отмеченную группу узлов.
  4. Напишите свой промпт или оставьте значение по умолчанию
  5. При необходимости задайте размер изображения
  6. Узел EasyCache служит для ускорения вывода, но при этом он жертвует частью качества и деталей. Если он вам не нужен, его можно обойти (Ctrl+B).
  7. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(Cmd) + Enter`, чтобы запустить рабочий процесс



### 4\. Дополнительные примечания

  1. Только референс стиля:

Мы также включили в предоставленный рабочий процесс вариант, использующий только референс стиля. ![Рабочий процесс](https://mintcdn.com/dripart/6BfRVG5RoFiMLPEQ/images/tutorial/flux/flux1_uso_reference_image_gen_style_reference_only.jpg?fit=max&auto=format&n=6BfRVG5RoFiMLPEQ&q=85&s=d5f16dbe97ac74b1bf01587aaabe12b8) Единственное отличие: мы заменили узел `content reference` и используем только узел `Empty Latent Image`.

  2. Вы также можете обойти всю группу `Style Reference` и использовать рабочий процесс как рабочий процесс «текст в изображение»; таким образом, у этого рабочего процесса есть 4 варианта:


  * Только референс содержимого (субъекта)
  * Только референс стиля
  * Смешанный референс содержимого и стиля
  * Как рабочий процесс «текст в изображение»



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux-1-uso.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux-1-uso)

[Flux.1 текст в изображение](https://docs.comfy.org/ru/tutorials/flux/flux-1-text-to-image)[Flux.1 fill dev](https://docs.comfy.org/ru/tutorials/flux/flux-1-fill-dev)
