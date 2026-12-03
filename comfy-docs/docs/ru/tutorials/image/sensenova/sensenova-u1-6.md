---
url: https://docs.comfy.org/ru/tutorials/image/sensenova/sensenova-u1-6/
title: SenseNova U1.6 \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0438 \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:29.516071+00:00
---

# SenseNova U1.6 в ComfyUI: текст в изображение и редактирование изображений - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/sensenova/sensenova-u1-6/

## На этой странице

Наверх

  * Примеры
    * Фотография, иллюстрация и постеры
  * Самокоррекция на практике
  * Рабочий процесс «текст в изображение»
    * SenseNova U1.6: текст в изображение
    * Файл рабочего процесса
    * Скачать модели
    * Настройки выборки
    * Советы по промптам
  * Рабочий процесс редактирования изображения
    * SenseNova U1.6: Image Edit
    * Файл рабочего процесса
    * Скачать модель
    * Настройки выборки
    * Советы по промптам
    * Многоходовое редактирование
  * О промпт-энхансере



Sensenova

# SenseNova U1.6 в ComfyUI: текст в изображение и редактирование изображений

Копировать страницуКопировать страницу

SenseNova U1.6 в ComfyUI: текст в изображение и правка по референсу, один мультимодальный бэкбон 8B, Turbo за 8 шагов или Quality за 50.

Копировать страницуКопировать страницу

![Демонстрация SenseNova U1.6: портрет с размытием движения, нарисованная улица, иллюстрированный постер, макроснимок, иллюстрация персонажа](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/showcase-hero.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=4a6ff8eeed454dc97fa18eb383115758) **SenseNova-U1.6** представляет собой унифицированную мультимодальную модель. Визуальное понимание и генерация изображений работают в одном 8B-бэкбоне `mot`, поэтому одна и та же модель читает промпт или исходное изображение и возвращает результат. Она рассчитана на задачи, где важны и точность, и внешний вид: портреты, постеры, иллюстрации и инфографику. Кроме того, она выполняет автономный проход самокоррекции. После получения результата модель сравнивает собственный вывод с промптом и перегенерирует его, если что-то не совпадает, до 5 проходов. **Ключевые особенности** :

  * **Один бэкбон, два направления** : одна и та же 8B-модель `mot` отвечает и за интерпретацию, и за рендеринг, как для текста в изображение, так и для правок по исходному изображению.
  * **Автономная самокоррекция** : модель сравнивает собственный вывод с промптом и перегенерирует его, до 5 проходов.
  * **Два режима выборки** : Turbo с 8-шаговой LoRA при 8 шагах и CFG 1.0 либо Quality без LoRA при 50 шагах и CFG 4.0.
  * **Утончённая эстетика, более богатая выразительность** : **улучшение общего эстетического качества на 10% по сравнению с U1.5** в субъективных пользовательских оценках, при этом модели эстетического вознаграждения отдельно настроены для портретов и фотореалистичных сцен, для художественных работ и для инфографики.
  * **Автономная рефлексия** : на насыщенных задачах инфографики в UltraTextBench цикл самокоррекции даёт **среднее относительное улучшение на 7% по сравнению с однопроходной генерацией**.
  * **Необязательный PE-переписыватель промптов** : текстовый кодировщик Qwen Image 2.1 PE разворачивает короткий промпт в полноценное визуальное описание и вписывает точный текст, который должен быть на изображении.

**Официальные ссылки** :

  * [Hugging Face: Comfy-Org/SenseNova-U1](https://huggingface.co/Comfy-Org/SenseNova-U1) (чекпойнт и 8-шаговая LoRA)
  * [GitHub: OpenSenseNova/SenseNova-U1](https://github.com/OpenSenseNova/SenseNova-U1)
  * [Hugging Face: sensenova/SenseNova-U1.6-8B-MoT](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT) (официальные веса модели)
  * [Hugging Face: sensenova/SenseNova-U1.6-8B-MoT-LoRAs](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-LoRAs) (официальная 8-шаговая LoRA)

Оба шаблона требуют ComfyUI 0.46.0 или новее.

## Примеры

Шесть официальных примеров от SenseNova, охватывающих творческие направления, на которые ориентирована модель: они опубликованы командой SenseNova, а не получены с помощью этих рабочих процессов. Команда рассматривает модель через две цели одновременно: творческое визуальное выражение и встроенную самокоррекцию, поэтому точность и красота должны идти рука об руку.

### Фотография, иллюстрация и постеры

![Длинная выдержка: объект остаётся резким, а толпа размывается.](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/case-slow-shutter.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=e3f928499b6cdfb6b866f3fbe5042c3b)

Длинная выдержка: объект остаётся резким, а толпа размывается.

![Высокоскоростная предметная съёмка: стеклянная кружка застыла в воздухе вместе с брызгами.](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/case-glass-mug.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=6a5960442733eb4c41a825c47660f02d)

Высокоскоростная предметная съёмка: стеклянная кружка застыла в воздухе вместе с брызгами.

![Иллюстрация: девушка в синем среди цветов и кошек.](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/case-blue-girl.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=2c0eeb7171e1d772fbb8470a6e0f35a0)

Иллюстрация: девушка в синем среди цветов и кошек.

![Иллюстрация: туманные горы в оранжевом свете.](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/case-orange-mountains.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=b83c457b55cb66443204095befbe1bd4)

Иллюстрация: туманные горы в оранжевом свете.

![Постер с типографикой заголовка: «Tasty ideas. Fresh design.»](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/case-tasty-ideas.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=f11375c552eb2f3809903573d6fb9e8f)

Постер с типографикой заголовка: «Tasty ideas. Fresh design.»

![Постер: фестиваль моды Y2K, блочная пиксельная типографика на фоне плоской студийной сцены.](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/case-y2k-poster.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=04d9d37c49b5ae4f26df7e03be574460)

Постер: фестиваль моды Y2K, блочная пиксельная типографика на фоне плоской студийной сцены.

## Самокоррекция на практике

В каждой паре ниже используются один и тот же промпт и seed: сначала один проход, затем цикл generate / review / refine. Третье изображение: увеличенный фрагмент текста, который исправил цикл.

![Красный постер с питомцем ДО](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/sc-dog-before.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=cf19620f9370a12a275f5eefba2bf153)

Красный постер с питомцем · ДО

![Красный постер с питомцем ПОСЛЕ](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/sc-dog-after.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=4d5965dd66c9f0cfa39ba30cbbdc6005)

Красный постер с питомцем · ПОСЛЕ

![Красный постер с питомцем Сравнение деталей](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/sc-dog-detail.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=5a5e91bac9dd061fde4df0479cb0eefe)

Красный постер с питомцем · Сравнение деталей

![Постер напитка эпохи Сёва ДО](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/sc-showa-before.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=618dbcc6375f447473d77d0634b3f5a6)

Постер напитка эпохи Сёва · ДО

![Постер напитка эпохи Сёва ПОСЛЕ](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/sc-showa-after.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=dd85dad132bb973158f18b158bb6dcc7)

Постер напитка эпохи Сёва · ПОСЛЕ

![Постер напитка эпохи Сёва Сравнение деталей](https://mintcdn.com/dripart/0MQZqNdYRIECbRVF/images/tutorial/image/sensenova/sensenova-u1-6/sc-showa-detail.webp?fit=max&auto=format&n=0MQZqNdYRIECbRVF&q=85&s=df3fbcfda4dda66ccdf0cccfc1f9955c)

Постер напитка эпохи Сёва · Сравнение деталей

## Рабочий процесс «текст в изображение»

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

### SenseNova U1.6: текст в изображение

Превратите описание сцены в готовое изображение. Модель читает промпт, достраивает визуальные детали и возвращает изображение на 4 мегапикселя в выбранном вами соотношении сторон. ![Предпросмотр рабочего процесса SenseNova U1.6 текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_sensenova_u16_t2i-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “SenseNova U1.6: Text to Image” в Библиотеке шаблонов

**Пример результата** ![Пример результата SenseNova U1.6 текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_sensenova_u16_t2i.png)

#### Файл рабочего процесса

После обновления ComfyUI найдите шаблон в Библиотеке шаблонов или перетащите предпросмотр выше в ComfyUI, чтобы загрузить его. Рабочий процесс содержит два pipeline:

  * **Base pipeline** : один проход генерации, для портретов, фотографии, постеров и общей иллюстрации.
  * **Self-correction pipeline** : генерация, проверка и доработка, до 5 проходов, затем декодирование. Лучше всего подходит для инфографики, плотного текста, диаграмм и пошаговых схем.

Переключатели на холсте выбирают pipeline, LoRA Turbo, а также значения шагов и CFG.

#### Скачать модели

**Чекпойнт**

  * [sensenova_u1.6_8b_mot_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors)

**LoRA (режим Turbo)**

  * [sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors)

**Текстовый энкодер (опциональный PE)**

  * [qwen3.5_9b_qwen_image_2.1_pe_t2i.int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3.5_9b_qwen_image_2.1_pe_t2i.int8_convrot.safetensors) (8.82 GB)

**Место хранения моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── sensenova_u1.6_8b_mot_int8_convrot.safetensors
    │   ├── 📂 loras/
    │   │   └── sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen3.5_9b_qwen_image_2.1_pe_t2i.int8_convrot.safetensors
    

#### Настройки выборки

Режим| Шаги| CFG  
---|---|---  
**Turbo** (LoRA на 8 шагов)| 8| 1.0  
**Quality** (без LoRA)| 50| 4.0  
  
  * **Turbo Mode?** загружает или пропускает LoRA на 8 шагов. Оставляйте его включённым, пока ведёте итерации, и отключайте для максимальной точности текста и мелких деталей.
  * **Self-Correction** добавляет цикл генерации, проверки и доработки. Включайте его для макетов с большим объёмом текста и отключайте для простых портретов, поскольку каждый проход это ещё один запуск выборки.
  * **Enable PE** подключает описанный выше переписыватель промпта.
  * **Resolution** задаёт общий бюджет в мегапикселях с пресетами от 1:1 до 21:9. По умолчанию используется 4:3 (Standard) при 4 мегапикселях, то есть 2368 × 1760.



#### Советы по промптам

  * Заключайте в кавычки каждое слово, которое должно появиться на изображении. Текст в кавычках отрисовывается дословно, а ошибки возникают именно в тексте без кавычек.
  * При отключённом PE вы сами пишете полное визуальное описание. Запрос в одну строку не раскрывает сильные стороны модели в типографике и компоновке.



## Рабочий процесс редактирования изображения

### SenseNova U1.6: Image Edit

Отредактируйте фотографию, прикрепив её как референс и описав изменение. Тот же 8B-бэкбон читает источник, перерабатывает его и возвращает результат редактирования в исходном разрешении и с исходным соотношением сторон. ![Предпросмотр рабочего процесса редактирования изображения SenseNova U1.6](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_sensenova_u16_image_edit-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «SenseNova U1.6: Image Edit» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## sensenova_u16_edit_women_in_car.png

Узел `LoadImage` 79 · `sensenova_u16_edit_women_in_car.png`

![sensenova_u16_edit_women_in_car.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/sensenova_u16_edit_women_in_car.png)

**Пример результата**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/sensenova_u16_edit_women_in_car.png)![Пример результата редактирования изображения SenseNova U1.6](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_sensenova_u16_image_edit.png)

#### Файл рабочего процесса

После обновления ComfyUI найдите шаблон в Библиотеке шаблонов или перетащите предпросмотр выше в ComfyUI, чтобы загрузить его. Исходное изображение масштабируется до 4 мегапикселей, то есть до диапазона, на котором обучалась модель, а затем дополняется до значения, кратного 32. Выходные данные соответствуют разрешению и соотношению сторон источника, поэтому при редактировании сохраняется исходное кадрирование. Модель принимает до 5 референсных изображений. Полезный диапазон: от 1 до 4 референсов, и каждый из них расходует vision-токены и память. `ImageCompare` показывает источник и результат рядом.

#### Скачать модель

**Чекпойнт**

  * [sensenova_u1.6_8b_mot_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors)

**LoRA (режим Turbo)**

  * [sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors)

**Текстовый энкодер (опциональный PE, редактирование изображения)**

  * [qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors) (8.82 GB)

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── sensenova_u1.6_8b_mot_int8_convrot.safetensors
    │   ├── 📂 loras/
    │   │   └── sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors
    

#### Настройки выборки

Режим| Шаги| CFG  
---|---|---  
**Turbo** (8-шаговая LoRA)| 8| 1.0  
**Quality** (без LoRA)| 50| 4.0  
  
  * **Turbo Mode?** подключает или пропускает 8-шаговую LoRA. Держите его включённым, пока перебираете варианты, и выключите для максимальной точности текста и мелких деталей.
  * **Self-Correction** добавляет цикл редактирования, проверки и доработки, который окупается, когда в композиции есть текст.
  * **Enable PE** читает исходное изображение вместе с вашей инструкцией и разворачивает её в полный промпт редактирования.
  * **Reference images** задают кадрирование. Размер вывода соответствует источнику, поэтому, если нужна другая форма, обрежьте референс или измените его размер перед постановкой в очередь.



#### Советы по промптам

  * Скажите, что изменить, и перечислите, что должно остаться неизменным. Стоит назвать такие детали, как идентичность, кадрирование, освещение и фон.
  * Заключайте в кавычки каждое слово, которое должно появиться на отредактированном изображении. Текст в кавычках воспроизводится дословно.
  * При выключенном PE вы сами пишете полную инструкцию редактирования, включая и изменение, и список того, что нужно сохранить.



#### Многоходовое редактирование

В этом выпуске нет многоходового редактирования. Каждый проход представляет собой одну инструкцию, применённую к загруженному референсному изображению, и модель не сохраняет историю диалога между проходами. Возможно, позже появится LoRA или отдельная ветвь для многоходового редактирования. Пока что выстраивайте цепочку правок сами: сохраните результат, загрузите его как следующий референс и опишите следующее изменение.

## О промпт-энхансере

SenseNova U1.6 не имеет собственной специализированной модели для улучшения промптов. Оба шаблона могут дополнительно загружать текстовый энкодер PE **Qwen Image 2.1** (`qwen3.5_9b_qwen_image_2.1_pe_t2i` для режима «Текст в изображение», `..._pe_i2i` для редактирования изображения), который переписывает короткий промпт в подробное визуальное описание и подставляет точный текст, который должен быть на изображении. Отключите **Enable PE** , чтобы вместо этого использовать исходный промпт.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/sensenova/sensenova-u1-6.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/sensenova/sensenova-u1-6)

[Qwen-Image-Layered](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-layered)[Z-Image](https://docs.comfy.org/ru/tutorials/image/z-image/z-image)
