---
url: https://docs.comfy.org/ru/tutorials/video/wan/fun-inp/
title: Wan2.1 Fun InP \u0432 ComfyUI: \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u043f\u0435\u0440\u0432\u043e\u043c\u0443 \u0438 \u043f\u043e\u0441\u043b\u0435\u0434\u043d\u0435\u043c\u0443 \u043a\u0430\u0434\u0440\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.523355+00:00
---

# Wan2.1 Fun InP в ComfyUI: видео по первому и последнему кадру - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/fun-inp/

## На этой странице

Наверх

  * О Wan2.1-Fun-InP
  * Рабочий процесс Wan2.1 Fun InP
    * 1\. Скачать рабочий процесс
    * 2\. Ручная установка моделей
    * 3\. Выполнить рабочий процесс по шагам
    * 4\. Примечания к рабочему процессу
  * Другие пользовательские узлы для Wan2.1 Fun InP и видео



Wan2.1

# Wan2.1 Fun InP в ComfyUI: видео по первому и последнему кадру

Копировать страницуКопировать страницу

Запустите рабочий процесс Wan2.1 Fun InP в ComfyUI, чтобы генерировать видео между начальным и конечным кадром: модели 1.3B и 14B и полная настройка.

Копировать страницуКопировать страницу

**Wan2.1 Fun InP** представляет собой модель генерации видео с открытым исходным кодом из серии Wan2.1-Fun от Alibaba. Вы предоставляете изображения первого и последнего кадра, и модель генерирует видео перехода между ними со стабильным и связным движением. В этом руководстве описан официальный рабочий процесс ComfyUI для Wan2.1 Fun InP. Доступны облегчённая версия 1.3B и высокопроизводительная версия 14B; также приведены загрузки моделей и пошаговые инструкции по генерации.

## О Wan2.1-Fun-InP

**Wan-Fun InP** : это открытая модель генерации видео, выпущенная Alibaba в составе серии Wan2.1-Fun. Она предназначена для генерации видео из изображений с управлением первым и последним кадром. **Ключевые особенности** :

  * **Управление первым и последним кадром** : поддерживается ввод изображений первого и последнего кадра для генерации переходного видео между ними, что повышает связность видео и свободу творчества. По сравнению с более ранними версиями от сообщества официальная модель Alibaba дает более стабильные и значительно более качественные результаты.
  * **Поддержка нескольких разрешений** : поддерживается генерация видео в разрешениях 512x512, 768x768, 1024x1024 и других, что позволяет учитывать требования разных сценариев.

**Версии модели** :

  * **1.3B** облегченная: подходит для локального развёртывания и быстрого вывода с **более низкими требованиями к видеопамяти**
  * **14B** высокопроизводительная: размер модели достигает 32 ГБ и более, результаты лучше, но требуются **более высокие требования к видеопамяти**

Ниже приведены соответствующие веса моделей и репозитории с кодом:

  * [Wan2.1-Fun-1.3B-Input](https://huggingface.co/alibaba-pai/Wan2.1-Fun-1.3B-Input)
  * [Wan2.1-Fun-14B-Input](https://huggingface.co/alibaba-pai/Wan2.1-Fun-14B-Input)
  * Репозиторий с кодом: [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)



Сейчас ComfyUI нативно поддерживает модель Wan2.1 Fun InP. Перед началом работы с этим руководством обновите ComfyUI, чтобы ваша версия была ПОСЛЕ [этого коммита](https://github.com/Comfy-Org/ComfyUI/commit/0a1f8869c9998bbfcfeb2e97aa96a6d3e0a2b5df).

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

## Рабочий процесс Wan2.1 Fun InP

### 1\. Скачать рабочий процесс

Скачайте изображение ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс: ![Wan2.1 Fun InP Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/wan2.1_fun_inp-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan 2.1 Inpainting» в библиотеке шаблонов

## Начальное изображение

Первый кадр для генерации видео. Скачайте и используйте это изображение или замените его своим.

## Конечное изображение

Последний кадр для генерации видео. Скачайте и используйте это изображение или замените его своим.

### 2\. Ручная установка моделей

Если автоматическая загрузка моделей не работает, скачайте модели вручную и сохраните их в соответствующие папки. Все модели, упомянутые в этом руководстве, можно найти в [Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged) и [Wan2.1-Fun](https://huggingface.co/collections/alibaba-pai/wan21-fun-67e4fb3b76ca01241eb7e334). **Модели диффузии** : выберите 1.3B или 14B. Версия 14B имеет больший размер файла (32GB) и более высокие требования к видеопамяти:

## Модель диффузии: Wan2.1 Fun InP 1.3B

`models/diffusion_models/wan2.1_fun_inp_1.3B_bf16.safetensors`

## Модель диффузии: Wan2.1 Fun InP 14B

`models/diffusion_models/Wan2.1-Fun-14B-InP.safetensors` (переименуйте после скачивания)

**Текстовые энкодеры** : выберите одну из следующих моделей (точность fp16 занимает больше места и предъявляет более высокие требования к производительности):

## Текстовый энкодер: umt5_xxl_fp16

`models/text_encoders/umt5_xxl_fp16.safetensors`

## Текстовый энкодер: umt5_xxl_fp8

`models/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors`

**VAE**

## VAE: wan_2.1_vae

`models/vae/wan_2.1_vae.safetensors`

**CLIP Vision**

## CLIP Vision: clip_vision_h

`models/clip_vision/clip_vision_h.safetensors`

Расположение файлов:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── wan2.1_fun_inp_1.3B_bf16.safetensors
    │   │   └── Wan2.1-Fun-14B-InP.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── umt5_xxl_fp16.safetensors
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── wan_2.1_vae.safetensors
    │   └── 📂 clip_vision/
    │       └── clip_vision_h.safetensors
    

### 3\. Выполнить рабочий процесс по шагам

![ComfyUI Wan2.1 Fun InP Video Generation Workflow Diagram](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/fun_inp_flow_diagram.png?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=421176e8ecfb5b00bfc56979f396e249)

  1. Убедитесь, что в узле `Load Diffusion Model` загружена модель `wan2.1_fun_inp_1.3B_bf16.safetensors`
  2. Убедитесь, что в узле `Load CLIP` загружена модель `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что в узле `Load VAE` загружена модель `wan_2.1_vae.safetensors`
  4. Убедитесь, что в узле `Load CLIP Vision` загружена модель `clip_vision_h.safetensors`
  5. Загрузите начальный кадр в узел `Load Image` (переименованный в `Start_image`)
  6. Загрузите конечный кадр во второй узел `Load Image`
  7. (Необязательно) Измените промпт (поддерживаются английский и китайский языки)
  8. (Необязательно) Настройте размер видео в `WanFunInpaintToVideo`, избегая слишком больших размеров
  9. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию видео



### 4\. Примечания к рабочему процессу

Обязательно используйте правильную модель: `wan2.1_fun_inp_1.3B_bf16.safetensors` и `wan2.1_fun_control_1.3B_bf16.safetensors` хранятся в одной папке и имеют очень похожие названия. Убедитесь, что вы используете нужную модель.

  * При использовании Wan Fun InP может потребоваться часто изменять промпты, чтобы обеспечить точность соответствующих переходов между сценами.



## Другие пользовательские узлы для Wan2.1 Fun InP и видео

  * [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)
  * [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)
  * [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/fun-inp.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/fun-inp)

[Wan2.1 Fun Camera](https://docs.comfy.org/ru/tutorials/video/wan/fun-camera)[Wan2.1 FLF2V](https://docs.comfy.org/ru/tutorials/video/wan/wan-flf)
