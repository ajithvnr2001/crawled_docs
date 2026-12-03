---
url: https://docs.comfy.org/ru/tutorials/video/cosmos/cosmos-predict2-video2world/
title: Cosmos Predict2 Video2World \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0438\u0437 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:43.446817+00:00
---

# Cosmos Predict2 Video2World в ComfyUI: генерация видео из изображения - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/cosmos/cosmos-predict2-video2world/

## На этой странице

Наверх

  * Рабочий процесс Cosmos Predict2 Video2World
    * 1\. Файл рабочего процесса
    * 2\. Ручная установка моделей
    * 3\. Выполнить рабочий процесс по шагам



Cosmos

# Cosmos Predict2 Video2World в ComfyUI: генерация видео из изображения

Копировать страницуКопировать страницу

Генерируйте физически достоверное видео из изображения в ComfyUI с рабочим процессом NVIDIA Cosmos-Predict2 Video2World, включая ручную установку.

Копировать страницуКопировать страницу

Cosmos-Predict2 это фундаментальная модель физического мира нового поколения от NVIDIA, специально разработанная для задач высококачественной визуальной генерации и предсказания в сценариях физического ИИ. Модель обладает исключительной физической точностью, интерактивностью с окружающей средой и способностью воспроизводить детали, что позволяет реалистично симулировать сложные физические явления и динамичные сцены. Cosmos-Predict2 поддерживает различные методы генерации, включая текст в изображение (Text2Image) и видео в мир (Video2World), и широко используется в промышленном моделировании, автономном вождении, городском планировании, научных исследованиях и других областях. Она служит важнейшим базовым инструментом для глубокой интеграции интеллектуального зрения и физического мира.

## GitHub

Исходный код и документация Cosmos-Predict2

## Hugging Face

Коллекция моделей Cosmos-Predict2

Это руководство поможет вам выполнить генерацию **Video2World** в ComfyUI. Раздел о генерации изображений по тексту см. здесь:

## Cosmos Predict2: текст в изображение

Использование Cosmos-Predict2 для генерации изображений по тексту

## Запустить в Comfy Cloud

Запускайте рабочие процессы Cosmos-Predict2 в Comfy Cloud на мощных GPU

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

## Рабочий процесс Cosmos Predict2 Video2World

При тестировании версии 2B требуется около 16 ГБ видеопамяти.

### 1\. Файл рабочего процесса

Скачайте видео ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс. В рабочий процесс уже встроены ссылки на скачивание моделей.

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud с предустановленными моделями

## Скачать файл рабочего процесса

Скачайте файл рабочего процесса в формате JSON

Скачайте следующее изображение для входа: ![Input Image](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/video/cosmos/predict2/input.png)

### 2\. Ручная установка моделей

Если скачивание модели не удалось, в этом разделе вы можете попробовать скачать их вручную. **Модель диффузии**

## Модель диффузии

cosmos_predict2_2B_video2world_480p_16fps.safetensors

Другие веса можно скачать на странице [Cosmos_Predict2_repackaged](https://huggingface.co/Comfy-Org/Cosmos_Predict2_repackaged). **Текстовый энкодер**

## Текстовый энкодер

oldt5_xxl_fp8_e4m3fn_scaled.safetensors

**VAE**

## VAE

wan_2.1_vae.safetensors

Расположение файлов
    
    
    📂 ComfyUI/
    ├──📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └─── cosmos_predict2_2B_video2world_480p_16fps.safetensors
    │   ├── 📂 text_encoders/
    │   │   └─── oldt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   └── 📂 vae/
    │       └──  wan_2.1_vae.safetensors
    

### 3\. Выполнить рабочий процесс по шагам

![Workflow Step Guide](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/cosmos/cosmos_predict2_2B_video2world_480p_16fps_step_guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=ea0b6deafa617381a38a57ccb3c92014) Выполните шаги на изображении, чтобы запустить рабочий процесс:

  1. Убедитесь, что узел `Load Diffusion Model` загрузил `cosmos_predict2_2B_video2world_480p_16fps.safetensors`
  2. Убедитесь, что узел `Load CLIP` загрузил `oldt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что узел `Load VAE` загрузил `wan_2.1_vae.safetensors`
  4. Загрузите предоставленное входное изображение в узле `Load Image`
  5. (Необязательно) Если нужен контроль первого и последнего кадра, используйте сочетание `Ctrl(cmd) + B`, чтобы включить ввод последнего кадра
  6. (Необязательно) Вы можете изменить промпты в узле `ClipTextEncode`
  7. (Необязательно) Измените размер и количество кадров в узле `CosmosPredict2ImageToVideoLatent`
  8. Нажмите кнопку `Run` или используйте сочетание `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс
  9. После завершения генерации видео автоматически сохранится в каталог `ComfyUI/output/`, вы также можете просмотреть его в узле `save video`



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/cosmos/cosmos-predict2-video2world.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/cosmos/cosmos-predict2-video2world)

[HunyuanVideo 1.5](https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video-1-5)[Kandinsky 5.0](https://docs.comfy.org/ru/tutorials/video/kandinsky/kandinsky-5)
