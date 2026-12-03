---
url: https://docs.comfy.org/ru/tutorials/image/hidream/hidream-e1/
title: HiDream-E1 \u0438 E1.1 \u0432 ComfyUI: \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u043f\u043e \u0438\u043d\u0441\u0442\u0440\u0443\u043a\u0446\u0438\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.905052+00:00
---

# HiDream-E1 и E1.1 в ComfyUI: редактирование изображений по инструкции - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/hidream/hidream-e1/

## На этой странице

Наверх

  * Модели для рабочих процессов HiDream E1 и E1.1
  * Пример нативного рабочего процесса HiDream E1.1 в ComfyUI
    * Редактирование изображений с HiDream E1.1
    * 1\. Рабочий процесс HiDream E1.1 и связанные материалы
    * 2\. Пошаговое руководство по запуску рабочего процесса HiDream-e1
    * 3\. Дополнительные примечания к рабочему процессу
  * Пример нативного рабочего процесса HiDream E1 в ComfyUI
    * Редактирование изображений HiDream E1
    * 1\. Рабочий процесс HiDream-e1
    * 2\. Выполнить рабочий процесс HiDream-e1 по шагам
    * Дополнительные замечания о рабочем процессе ComfyUI HiDream-e1



HiDream

# HiDream-E1 и E1.1 в ComfyUI: редактирование изображений по инструкции

Копировать страницуКопировать страницу

Редактируйте изображения с помощью HiDream-E1 и E1.1 в ComfyUI. Обновление E1.1 повышает качество и работает с генерацией текст в изображение HiDream-I1.

Копировать страницуКопировать страницу

![Демонстрация HiDream-E1](https://raw.githubusercontent.com/HiDream-ai/HiDream-E1/refs/heads/main/assets/demo.jpg) HiDream-E1 представляет собой интерактивную большую модель редактирования изображений, официально открытую HiDream-ai и построенную на основе HiDream-I1. Она позволяет редактировать изображения с помощью естественного языка. Модель распространяется по [лицензии MIT](https://github.com/HiDream-ai/HiDream-E1?tab=MIT-1-ov-file) и поддерживает использование в личных проектах, научных исследованиях и коммерческих приложениях. В сочетании с ранее выпущенной [HiDream-I1](https://docs.comfy.org/ru/tutorials/image/hidream/hidream-i1) она открывает **творческие возможности от генерации изображений до их редактирования**.

Название| Дата обновления| Шаги вывода| Разрешение| Репозиторий HuggingFace  
---|---|---|---|---  
HiDream-E1-Full| 2025-4-28| 28| 768x768| 🤗 [HiDream-E1-Full](https://huggingface.co/HiDream-ai/HiDream-E1-Full)  
HiDream-E1.1| 2025-7-16| 28| Динамическое (1 мегапиксель)| 🤗 [HiDream-E1.1](https://huggingface.co/HiDream-ai/HiDream-E1-1)  
  
[HiDream E1 на GitHub](https://github.com/HiDream-ai/HiDream-E1)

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

## Модели для рабочих процессов HiDream E1 и E1.1

Все модели из этого руководства собраны [здесь](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/tree/main/split_files). Кроме модели диффузии, E1 и E1.1 используют одинаковые модели. Файлы рабочих процессов тоже содержат информацию о моделях. Можно скачать и сохранить модели вручную или следовать подсказкам рабочего процесса после его загрузки. Рекомендуется использовать E1.1. Для запуска этой модели требуется много видеопамяти. Конкретные требования смотрите в соответствующих разделах. **Модель диффузии** Скачивать обе модели не нужно. Поскольку E1.1 это итерационная версия на основе E1, наши тесты показывают заметно лучшее качество и производительность по сравнению с E1.

  * [hidream_e1_1_bf16.safetensors (рекомендуется)](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/diffusion_models/hidream_e1_1_bf16.safetensors) 34.2GB
  * [hidream_e1_full_bf16.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/diffusion_models/hidream_e1_full_bf16.safetensors) 34.2GB

**Текстовый энкодер** :

  * [clip_l_hidream.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/clip_l_hidream.safetensors) 236.12MB
  * [clip_g_hidream.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/clip_g_hidream.safetensors) 1.29GB
  * [t5xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/t5xxl_fp8_e4m3fn_scaled.safetensors) 4.8GB
  * [llama_3.1_8b_instruct_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/llama_3.1_8b_instruct_fp8_scaled.safetensors) 8.46GB

**VAE**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/vae/ae.safetensors) 319.77MB



> Это VAE модели FLUX. Если вы уже работали с рабочим процессом FLUX, возможно, этот файл у вас уже есть.

Куда сохранить модели
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │   ├─── clip_l_hidream.safetensors
    │   │   ├─── clip_g_hidream.safetensors
    │   │   ├─── t5xxl_fp8_e4m3fn_scaled.safetensors
    │   │   └─── llama_3.1_8b_instruct_fp8_scaled.safetensors
    │   └── 📂 vae/
    │   │   └── ae.safetensors
    │   └── 📂 diffusion_models/
    │       ├── hidream_e1_1_bf16.safetensors
    │       └── hidream_e1_full_bf16.safetensors
    

## Пример нативного рабочего процесса HiDream E1.1 в ComfyUI

### Редактирование изображений с HiDream E1.1

Редактируйте изображения с помощью HiDream E1.1. Более высокое качество изображений и точность редактирования по сравнению с HiDream-E1-Full. ![Предпросмотр рабочего процесса редактирования изображений HiDream E1.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/hidream_e1_1-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «HiDream E1.1» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## hidream_e1_1_input_image.jpg

Узел `LoadImage` 13 · `hidream_e1_1_input_image.jpg`

![hidream_e1_1_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/hidream_e1_1_input_image.jpg)

### 1\. Рабочий процесс HiDream E1.1 и связанные материалы

Скачайте изображение ниже и перетащите его в ComfyUI, предварительно загрузив соответствующий рабочий процесс и модели: ![Рабочий процесс HiDream E1.1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/hidream/e1.1/hidream_e1_1.png) Скачайте изображение ниже как вход: ![Вход рабочего процесса HiDream E1.1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/hidream/e1.1/input.webp)

### 2\. Пошаговое руководство по запуску рабочего процесса HiDream-e1

![hidream_e1_1_guide](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/hidream/hidream-e1-1-guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=7cb0e9f7bd4629121f484f14e68e2841) Выполните следующие шаги, чтобы запустить рабочий процесс:

  1. Убедитесь, что узел `Load Diffusion Model` загружает модель `hidream_e1_1_bf16.safetensors`.
  2. Убедитесь, что четыре соответствующих текстовых энкодера в `QuadrupleCLIPLoader` загружены правильно: 
     * clip_l_hidream.safetensors
     * clip_g_hidream.safetensors
     * t5xxl_fp8_e4m3fn_scaled.safetensors
     * llama_3.1_8b_instruct_fp8_scaled.safetensors
  3. Убедитесь, что узел `Load VAE` использует файл `ae.safetensors`.
  4. В узле `Load Image` загрузите предоставленное входное изображение или изображение на ваш выбор.
  5. В узле `Empty Text Encoder(Positive)` введите **изменения, которые вы хотите внести в изображение**.
  6. В узле `Empty Text Encoder(Negative)` введите **содержимое, которое не должно присутствовать на изображении**.
  7. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию изображения.



### 3\. Дополнительные примечания к рабочему процессу

  * Поскольку HiDream E1.1 поддерживает динамический ввод с общим количеством до 1 миллиона пикселей, в рабочем процессе используется `Scale Image to Total Pixels` для обработки и преобразования всех входных изображений, из-за чего соотношение сторон может отличаться от исходного входного изображения.
  * При использовании версии модели fp16 в реальных тестах полной версии не хватало памяти как на A100 40GB, так и на 4090D 24GB, поэтому рабочий процесс по умолчанию настроен на использование `fp8_e4m3fn_fast` для вывода.



## Пример нативного рабочего процесса HiDream E1 в ComfyUI

### Редактирование изображений HiDream E1

Редактируйте изображения с помощью HiDream E1. Профессиональная модель редактирования изображений с помощью естественного языка. ![Предпросмотр рабочего процесса редактирования изображений HiDream E1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/hidream_e1_full-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «HiDream E1 Full» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## hidream_e1_full_input_image.jpg

Узел `LoadImage` 13 · `hidream_e1_full_input_image.jpg`

![hidream_e1_full_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/hidream_e1_full_input_image.jpg)

**Пример выходного результата**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/hidream_e1_full_input_image.jpg)![Пример вывода HiDream E1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/hidream_e1_full.png)

E1: модель, выпущенная 28 апреля 2025 года.

Для справки: этот рабочий процесс занимает около 500 с при первом запуске и 370 с при втором запуске с 28 шагами выборки на Google Colab L4 с 22.5 ГБ видеопамяти.

### 1\. Рабочий процесс HiDream-e1

Скачайте изображение ниже и перетащите его в ComfyUI. Рабочий процесс уже содержит информацию о загрузке моделей, и после загрузки появится запрос на скачивание соответствующих моделей. ![ComfyUI Native HiDream-e1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hidream_e1/hidream_e1_full.png) Скачайте это изображение ниже как входные данные: ![ComfyUI Native HiDream-e1 Workflow Input](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hidream_e1/input.webp)

### 2\. Выполнить рабочий процесс HiDream-e1 по шагам

![hidream_e1_full_step_guide](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/advanced/hidream/hidream_e1_full_step_guide.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=c218858bea510e5fd5ab71f7885cd7db) Чтобы завершить рабочий процесс, выполните следующие шаги:

  1. Убедитесь, что в узле `Load Diffusion Model` загружена модель `hidream_e1_full_bf16.safetensors`
  2. Убедитесь, что в `QuadrupleCLIPLoader` правильно загружены четыре соответствующих текстовых энкодера: 
     * clip_l_hidream.safetensors
     * clip_g_hidream.safetensors
     * t5xxl_fp8_e4m3fn_scaled.safetensors
     * llama_3.1_8b_instruct_fp8_scaled.safetensors
  3. Убедитесь, что узел `Load VAE` использует файл `ae.safetensors`
  4. Загрузите входное изображение, скачанное ранее, в узле `Load Image`
  5. (Важно) Введите **промпт, описывающий, как вы хотите изменить изображение** , в узле `Empty Text Encoder(Positive)`
  6. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы сгенерировать изображение



### Дополнительные замечания о рабочем процессе ComfyUI HiDream-e1

  * Возможно, вам придётся несколько раз изменять промпт или выполнять генерацию несколько раз, чтобы получить лучшие результаты.
  * Эта модель плохо сохраняет согласованность при изменении стиля изображения, поэтому старайтесь делать промпты как можно более полными.
  * Поскольку модель поддерживает разрешение 768*768, при тестировании с другими размерами качество изображения низкое, а при других размерах результат может даже заметно отличаться.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/hidream/hidream-e1.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/hidream/hidream-e1)

[HiDream-I1](https://docs.comfy.org/ru/tutorials/image/hidream/hidream-i1)[HiDream-O1-Image](https://docs.comfy.org/ru/tutorials/image/hidream/hidream-o1)
