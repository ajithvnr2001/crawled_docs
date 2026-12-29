---
url: https://docs.comfy.org/ru/cloud/import-models/
title: \u0418\u043c\u043f\u043e\u0440\u0442 \u043c\u043e\u0434\u0435\u043b\u0435\u0439 \u0432 Comfy Cloud - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:02.883823+00:00
---

# Импорт моделей в Comfy Cloud - ComfyUI

> Source: https://docs.comfy.org/ru/cloud/import-models/

## На этой странице

Наверх

  * Обзор
  * Требования
  * Как импортировать модели
    * 1\. Откройте функцию импорта
    * 2\. Вставьте ссылку
    * 3\. Загрузите файл модели
  * Как просмотреть импортированные модели
  * Как переименовать импортированную модель
  * Как получить ссылки для импорта модели
    * 1\. Получить ссылку с Civitai
    * 2\. Получить ссылку с Hugging Face
  * Импортировать приватные модели
    * 1\. Сгенерировать API-ключи
    * 2\. Сохранить API-ключи
    * 3\. Импортировать приватную модель
  * Часто задаваемые вопросы



Только в облаке

# Импорт моделей в Comfy Cloud

Копировать страницуКопировать страницу

Импортируйте модели в Comfy Cloud с Civitai, Hugging Face или из локального файла .safetensors на тарифе Creator и выше.

Копировать страницуКопировать страницу

Это функция **Comfy Cloud** , и она доступна только в версии облака. Чтобы узнать больше о Comfy Cloud, см. [Comfy Cloud](https://docs.comfy.org/ru/get_started/cloud).

## Обзор

Comfy Cloud позволяет импортировать модели из Civitai и Hugging Face или загрузить файл `.safetensors` со своего компьютера. Эта функция доступна пользователям с подпиской **Creator** или выше.

## Требования

  * **Подписка** : тариф Creator или выше
  * **Поддерживаемые источники** : ссылки на Civitai и Hugging Face или локальный файл `.safetensors`
  * **Формат файла** : только `.safetensors`



## Как импортировать модели

### 1\. Откройте функцию импорта

![Import](https://mintcdn.com/dripart/-QDp41xfxDglkAeZ/images/cloud/import_model/import_model.png?fit=max&auto=format&n=-QDp41xfxDglkAeZ&q=85&s=0621b50c1cc510ddcdd5bb69f96625b7)

  1. Нажмите кнопку **Модели** в левой боковой панели, чтобы открыть Библиотеку моделей.
  2. В Библиотеке моделей нажмите кнопку **Импортировать**.



### 2\. Вставьте ссылку

  1. Вставьте ссылку на модель, полученную с Hugging Face или Civitai. ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-1.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=077d3bf113f8139db1ce9f94e3c42202)
  2. Если ссылка корректна, появится индикатор подтверждения, и вы сможете нажать кнопку `Продолжить`, чтобы продолжить. ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-2.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=3b35abf880dc14c6d0186e1e6a104f92)
  3. Выберите тип модели и папку назначения. ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-3.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=10c28ec6293b6d2658d2899ebbae072f)
  4. Дождитесь завершения загрузки модели. ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-4.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=d80d9bb488937b1b2493dfc4929b7a17)
  5. После загрузки модель появится в вашей Библиотеке моделей.



### 3\. Загрузите файл модели

  1. В диалоговом окне импорта перетащите файл `.safetensors` в область перетаскивания или нажмите **Выберите файл** , чтобы выбрать его.
  2. Выберите тип модели, например **LoRA** , затем нажмите **Загрузить**.

![Choose the file and model type](https://mintcdn.com/dripart/c3NHMfNKu93v3dO_/images/cloud/import_model/import_model_local_upload.webp?fit=max&auto=format&n=c3NHMfNKu93v3dO_&q=85&s=9907809ad55f01471b9bcd16fa402bc9)

  3. Дождитесь завершения загрузки. Модель появится в вашей Библиотеке моделей. Для загрузки локальных файлов не нужны ключи API Hugging Face или Civitai.



## Как просмотреть импортированные модели

В Библиотеке моделей выберите **Импортировано** в списке фильтров слева, чтобы отобразить только те модели, которые вы импортировали. ![Импортированные модели](https://mintcdn.com/dripart/c3NHMfNKu93v3dO_/images/cloud/import_model/imported_model.png?fit=max&auto=format&n=c3NHMfNKu93v3dO_&q=85&s=99713ec57cb350420ca01e1588b52b03)

## Как переименовать импортированную модель

  1. В библиотеке моделей наведите указатель на карточку модели и нажмите значок **Информация о модели** в правом верхнем углу.
  2. В разделе **Основная информация** дважды щёлкните по текущему имени под надписью **Отображаемое имя** или наведите указатель на имя и нажмите значок карандаша.
  3. Введите новое имя и нажмите **Enter** , чтобы сохранить его.

Меняется только отображаемое имя. Исходное имя файла (**Имя файла**) остаётся прежним. Если при наведении указателя карандаш не появляется, модель доступна только для чтения или у вас нет прав на редактирование.

## Как получить ссылки для импорта модели

### 1\. Получить ссылку с Civitai

  1. Перейдите на [Civitai](https://civitai.com/) и найдите модель, которую хотите импортировать.
  2. Нажмите правой кнопкой мыши на кнопку скачивания и выберите «Копировать адрес ссылки», чтобы получить ссылку на скачивание модели.

![Копирование ссылки с Civitai](https://mintcdn.com/dripart/-QDp41xfxDglkAeZ/images/cloud/import_model/copy_civitai_link.png?fit=max&auto=format&n=-QDp41xfxDglkAeZ&q=85&s=48e3791d2dda7a9df235b1b4e73b0942)

### 2\. Получить ссылку с Hugging Face

  1. Перейдите на [Hugging Face](https://huggingface.co/) и найдите репозиторий модели, который хотите импортировать.
  2. Перейдите на страницу файлов модели. Поддерживаемый формат: `.safetensors`. Нажмите на название нужной модели, чтобы открыть страницу с подробностями.

![Копирование ссылки на модель Hugging Face](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/copy_huggingface_link-1.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=786214df669fd53613b295e6bd6e8cef)

  3. На странице с подробностями нажмите кнопку `Copy Download Link`, чтобы получить ссылку на скачивание модели.

![Копирование ссылки на модель Hugging Face](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/copy_huggingface_link-2.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=4681f3e56576eb36ad4e26287bebc65b)

## Импортировать приватные модели

Если вы хотите импортировать приватные модели из Hugging Face или Civitai, сначала нужно настроить API-ключи.

### 1\. Сгенерировать API-ключи

Сначала нужно сгенерировать API-ключи на соответствующих платформах:

  * Civitai

  * Hugging Face




  1. Войдите в Civitai и перейдите по адресу <https://civitai.com/user/account>.
  2. Сгенерируйте API-ключ в настройках аккаунта. ![API-ключ Civitai](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/civitai_key-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=50e93b8937fe90a70f7aec140db65d30)



  1. Перейдите на <https://huggingface.co/settings/tokens>.
  2. Сгенерируйте свой API-токен. ![API-ключ Hugging Face](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/huggingface_key-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=32729b7a20a9ebe16d546c4836b92b49)
  3. Убедитесь, что у вашего токена есть доступ на чтение к репозиториям с приватными моделями, которые вы хотите импортировать. ![Разрешения токена Hugging Face](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/huggingface_key-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=2ae808aa8052e3cc98e8d91b5fde551c)



### 2\. Сохранить API-ключи

  1. Перейдите в [Настройки Comfy Cloud](https://cloud.comfy.org) и откройте раздел **Секреты**.

![Настройки, раздел «Секреты»](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=15ea8a8aeeb50da9bedc00429c9c05b1)

  2. Нажмите, чтобы добавить API-ключи (назвать ключ можно как угодно):

![Добавить секрет](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=b87a3c87203a4e3929ae41295281a823)

  3. Убедитесь, что у ваших API-ключей есть разрешения на доступ к приватным моделям, которые вы хотите импортировать.



### 3\. Импортировать приватную модель

Когда API-ключи настроены, вы можете импортировать приватные модели так же, как публичные:

  1. Получите ссылку на модель из Hugging Face или Civitai.
  2. Вставьте ссылку в модальном окне импорта.
  3. Система автоматически использует ваши сохранённые API-ключи для доступа к приватной модели.



Убедитесь, что у вашего API-ключа есть необходимые разрешения на доступ к конкретной приватной модели, которую вы хотите импортировать.

## Часто задаваемые вопросы

Есть ли ограничения на модели, которые можно загрузить?

Да. Поддерживаются только файлы **safetensors**. Фактически ограничения на размер файла нет (до 100GB).

Загруженные модели приватны или доступны всем?

Импортированные или загруженные модели **приватны для вас**. Только вы видите модели в своей библиотеке.

Можно ли загрузить собственные пользовательские модели с локального жёсткого диска?

Да. Откройте **Импортировать** в Библиотеке моделей, затем перетащите файл `.safetensors` в область перетаскивания или нажмите **Выберите файл**. Предварительно загружать модель в Hugging Face или Civitai не нужно.

Можно ли загружать файлы моделей, разбитые на части?

Нет. Перед импортом или загрузкой нужно объединить файлы модели, разбитые на части, в один файл `.safetensors`.

Включена ли эта функция в мою текущую облачную подписку?

Эта функция доступна только в планах **Creator** и **Pro**.

Доступна ли эта функция в Desktop-версии или портативной версии Comfy?

Нет. Эта функция доступна **только в Comfy Cloud**.

Можно ли удалить загруженную модель?

Да. Вы можете удалять импортированные модели. Обратите внимание: модели, загруженные внутренней командой Comfy, удалить нельзя.

Какие типы моделей можно импортировать (BYOM)?

Не только примеры ниже. BYOM поддерживает любую папку моделей, которую Comfy Cloud показывает в **import type selector** при импорте. Этот список формируется из поддерживаемых Comfy Cloud папок моделей ComfyUI и является источником истины.На практике, если ComfyUI считает файл весами модели (чекпойнт, LoRA, VAE, ControlNet, embedding, upscaler, IP-Adapter, SAM, аудиокодер и подобное), вы можете импортировать его при условии, что эта папка есть в указанном селекторе.Типичные примеры:

  * **Чекпойнты и UNet** : `checkpoints`, `diffusion_models`
  * **LoRA и адаптеры** : `loras`, `animatediff_motion_lora`, `cogvideox_loras` и аналогичные папки адаптеров
  * **VAE** : `vae`, `vae_approx`
  * **ControlNet** : `controlnet`
  * **CLIP и текстовые энкодеры** : `clip_vision`, `text_encoders`
  * **embedding / textual inversion** : `embeddings` (ссылка в промптах `CLIPTextEncode` через `embedding:my-embedding-name`)
  * **Апскейлеры** : `upscale_models`, `latent_upscale_models`
  * **Vision / сегментация / удаление фона** : `ipadapter`, `gligen`, `sams`, `sam3`, `rmbg`, `ultralytics_bbox`, `ultralytics_segm`
  * **Другие папки в селекторе** : `audio_encoders`, `model_patches`, `style_models`, `photomaker`, `LLM`, `CogVideo` и другие

На самом деле импорт ограничивает не категория модели, а следующие правила:

  * **Формат файла** : только `.safetensors` (даже если локальный ComfyUI поддерживает `.ckpt`, `.pth` или `.onnx` для этой папки)
  * **Источник** : ссылки на скачивание с Civitai или Hugging Face либо локальный файл `.safetensors`, загруженный с вашего компьютера
  * **Заблокированная папка** : модели `nlf` импортировать нельзя



Последнее изменение 29 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/cloud/import-models.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/cloud/import-models)

[Опубликовать рабочие процессы](https://docs.comfy.org/ru/cloud/publish-workflow)[Текст в изображение](https://docs.comfy.org/ru/tutorials/basic/text-to-image)
