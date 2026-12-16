---
url: https://docs.comfy.org/ru/development/comfy-router/models/fishaudio/s3-pro/code/
title: \u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u044c S3 Pro \u0441 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:35.685414+00:00
---

# Использовать S3 Pro с Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/models/fishaudio/s3-pro/code/

## На этой странице

Наверх

  * Настройка запроса
  * Схема
    * Входы
    * Выходы
  * Примеры
    * Выходы
  * Перед публикацией



Fishaudio

# Использовать S3 Pro с Comfy Router

Копировать страницуКопировать страницу

Вызов fishaudio/s3-pro через Comfy Router: эндпоинт, форма запроса и ответ, который возвращает Router.

Копировать страницуКопировать страницу

Справочник по API для `fishaudio/s3-pro`, предоставляемого Comfy Router от Fishaudio. **Вход:** Текст · **Выход:** Аудио

## Настройка запроса

Создайте ключ в [вашем рабочем пространстве Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) и экспортируйте его как `COMFY_API_KEY`. Для Python выполните `pip install comfy-sdk`. Для TypeScript выполните `npm install @comfyorg/sdk`. cURL использует прямой HTTP. **ID модели:** `fishaudio/s3-pro` **Эндпоинт:** `POST https://api.comfy.org/v2/models/fishaudio/s3-pro`

У этой модели нет примера запускаемого запроса. Соберите тело запроса по документации входов ниже, затем используйте его с [кратким руководством по Router](https://docs.comfy.org/ru/development/comfy-router/quickstart).

## Схема

### Входы

chunk_length

integer

Размер текстового сегмента для обработки. Диапазон 100-300, по умолчанию 300.

condition_on_previous_chunks

boolean

Использовать предыдущее аудио как контекст для согласованности голоса. По умолчанию true.

early_stop_threshold

number

Порог ранней остановки для обработки пакета. Диапазон 0-1, по умолчанию 1.

features

string[]

Необязательные флаги функций TTS в рамках запроса, передаваемые дословно в бэкенд вывода.

format

string

Формат выходного аудио: wav, pcm, mp3 или opus. По умолчанию mp3.

latency

string

Компромисс между задержкой и качеством: normal (лучшее качество), balanced (сниженная задержка) или low (минимальная задержка). По умолчанию normal.

max_new_tokens

integer

Максимальное количество аудио-токенов для генерации на один текстовый фрагмент. По умолчанию 1024.

min_chunk_length

integer

Минимальное количество символов до разделения на новый фрагмент. Диапазон 0-100, по умолчанию 50.

mp3_bitrate

integer

Битрейт MP3 в kbps: 64, 128 или 192. Применяется, только если format имеет значение mp3. По умолчанию 128.

normalize

boolean

Нормализует текст для английского и китайского языков, повышая стабильность для чисел. По умолчанию true.

opus_bitrate

integer

Битрейт Opus в bps: -1000 (автоматически), 24000, 32000, 48000 или 64000. Применяется, только если format имеет значение opus. По умолчанию -1000.

prosody

object

Корректировки скорости и громкости для вывода Fish Audio TTS.

prosody.normalize_loudness

boolean

Нормализовать громкость вывода для более равномерной воспринимаемой громкости. По умолчанию true.

prosody.speed

number

Множитель темпа речи. Диапазон 0.5-2.0, по умолчанию 1.0.

prosody.volume

number

Корректировка громкости в децибелах. 0 = без изменений. По умолчанию 0.

reference_id

string | string[]

ID голосовой модели из библиотеки Fish Audio или пользовательских моделей. Строка для синтеза одного диктора; массив ID моделей для диалога нескольких дикторов (только семейства S2 и Drama 3), с тегами `<|speaker:N|>` в тексте, обозначающими смену диктора.

repetition_penalty

number

Штраф за повторение аудиопаттернов. Значения выше 1.0 уменьшают повторения. По умолчанию 1.2.

sample_rate

integer

Частота дискретизации аудио в Гц. Если null, используется значение по умолчанию для формата (44100 Гц для большинства форматов, 48000 Гц для opus).

temperature

number

Управляет выразительностью. Чем выше значение, тем разнообразнее результат; чем ниже, тем стабильнее. Диапазон 0-1, по умолчанию 0.7.

text

string

обязательно

Текст для преобразования в речь.

top_p

number

Управляет разнообразием с помощью нуклеусной выборки. Диапазон 0-1, по умолчанию 0.7.

Сгенерировано из схемы, которую Router предоставляет по адресу `GET /v2/models/fishaudio/s3-pro/openapi.json`; это тот же документ, по которому проверяется вызов, прежде чем запрос достигнет провайдера.

### Выходы

*/*

string (binary)

Необработанные байты аудио. Content-Type и кодировка соответствуют запрошенному формату и передаются из Fish Audio. Пример является заполнителем для двоичного тела, а не JSON или base64.

## Примеры

### Выходы

Двоичное тело: необработанные байты, а не документ JSON, возвращается как `*/*`, поэтому примера JSON нет. `Content-Type` ответа и кодировка зависят от запроса, как описано в схеме выходов выше.

## Перед публикацией

SDK создают `Idempotency-Key` и переиспользуют его для автоматических повторов. При ручных повторах используйте исходный ключ. Router может удерживать соединение до 10 минут. Когда запрос завершается ошибкой, Router отправляет заголовок ответа `X-Comfy-Error-Type` с объяснением причины. Код `422` означает, что Router отклонил вход до вызова провайдера, а `413` означает, что тело запроса оказалось больше, чем Router принимает. Скачивайте сгенерированные ассеты своевременно, поскольку [URL результатов могут истекать](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2). Любое ограничение размера, указанное в описании поля выше, это собственный предел провайдера для этого поля, приведённый из спецификации провайдера. Router применяет отдельное ограничение ко всему телу запроса, в которое засчитываются медиа в base64: см. [размер тела запроса](https://docs.comfy.org/ru/development/comfy-router/limitations#request-bodies-are-capped). Эта страница описывает одну партнёрскую модель, вызываемую через Comfy Router. Тот же пакет `comfy-sdk` / `@comfyorg/sdk` также поставляется со вторым клиентом для запуска целого графа рабочего процесса ComfyUI на Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, с `client.workflows`, `client.assets` и `client.jobs`. См. [Comfy SDKs](https://docs.comfy.org/ru/development/api-development/sdks). Цену этой модели и её сравнение с другими моделями см. на странице [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Заголовки

Аутентификация, идемпотентность, идентификаторы запросов, группы ошибок, темп повторов, лимиты расходов.

## Использование Router API

Обнаружение моделей, ошибки валидации, повторы и выставление счетов.

## Ограничения

Что Router не делает сегодня и что использовать вместо этого.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/models/fishaudio/s3-pro/code.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/models/fishaudio/s3-pro/code)

[S2.1 Pro](https://docs.comfy.org/ru/development/comfy-router/models/fishaudio/s2-1-pro/code)[AI Image Relight](https://docs.comfy.org/ru/development/comfy-router/models/freepik/ai-image-relight/code)
