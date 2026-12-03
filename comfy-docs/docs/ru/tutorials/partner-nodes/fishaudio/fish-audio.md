---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/fish-audio/
title: Fish Audio: \u0441\u0438\u043d\u0442\u0435\u0437 \u0440\u0435\u0447\u0438, \u043a\u043b\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0433\u043e\u043b\u043e\u0441\u0430 \u0438 \u0440\u0430\u0441\u043f\u043e\u0437\u043d\u0430\u0432\u0430\u043d\u0438\u0435 \u0440\u0435\u0447\u0438 \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:32.722907+00:00
---

# Fish Audio: синтез речи, клонирование голоса и распознавание речи в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/fish-audio/

## На этой странице

Наверх

  * Использовать Fish Audio в ComfyUI
    * Выбор модели
    * Подключение голосов
    * Ограничения клонирования голоса
    * Аккаунт и цены
  * Доступные рабочие процессы
    * Fish Audio: Текст в речь
    * Fish Audio: Клонирование голоса в речь
    * Fish Audio: Речь в текст
  * Начать



Fish Audio

# Fish Audio: синтез речи, клонирование голоса и распознавание речи в ComfyUI

Копировать страницуКопировать страницу

Рабочие процессы Fish Audio TTS, клонирования голоса и распознавания речи в ComfyUI: обзоры шаблонов и настройка узлов

Копировать страницуКопировать страницу

Fish Audio это сервис речевого ИИ, охватывающий синтез речи, клонирование голоса и распознавание речи. В ComfyUI он поставляется в виде четырёх партнёрских узлов: Text to Speech, Speech to Text, Voice Selector и Instant Voice Clone. На этой странице разобраны готовые шаблоны рабочих процессов и то, как подключать эти узлы. Полный справочник по встроенным тегам (эмоции, тон, паузы, фонемы) смотрите в [руководстве по промптам Fish Audio](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide). У новейшей модели синтеза речи Drama 3 есть отдельная страница: [Fish Audio Drama 3](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/drama-3).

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

## Использовать Fish Audio в ComfyUI

Партнёрские узлы Fish Audio доступны в меню узлов в разделе `partner/audio/Fish Audio`. Рабочий процесс охватывают четыре узла:

  * **Fish Audio Text to Speech** : преобразует текст в речь, выводит `AUDIO`
  * **Fish Audio Speech to Text** : транскрибирует аудио в текст, выводит `text`, `language_code` и `segments_json`
  * **Fish Audio Voice Selector** : выбирает один из предустановленных голосов или подключает любую модель голоса fish.audio через `custom` (ID в `https://fish.audio/m/<id>/`), выводит `voice`
  * **Fish Audio Instant Voice Clone** : создаёт приватный клонированный голос на основе записей, выводит `voice`



### Выбор модели

Параметр `model` узла Text to Speech предлагает два варианта:

  * `s2.1-pro` (рекомендуется): поддерживает нескольких спикеров через автоматически расширяемый список от 0 до 5 входов голоса
  * `s1` (классический): принимает один необязательный вход голоса и использует синтаксис тегов эмоций в скобках, описанный в руководстве по промптам



Fish Audio прекращает поддержку `s1` 31 декабря 2026 года. С этой даты запросы `s1` обслуживаются моделью `s2.1-pro` по той же цене, а синтаксис эмоций в скобках читается как текст, а не интерпретируется. Переключите сохранённые рабочие процессы на `s2.1-pro` и перепишите метки в виде `[tag]` до этой даты.

Новейшая модель `drama-3` описана на отдельной странице: [Fish Audio Drama 3](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/drama-3).

### Подключение голосов

Выход `voice` узла Voice Selector или Instant Voice Clone подключается к узлу Text to Speech. Имя входа зависит от модели: `s2.1-pro` (рекомендуется) предоставляет расширяемый вход `voices` (до 5 слотов голоса), а `s1` имеет один необязательный вход `voice`. Если подключён один голос, узел передаёт его внутренне как `reference_id`. Если два или больше, в тексте нужно помечать спикеров как `@Voice1`, `@Voice2` и так далее, и каждый подключённый голос должен встретиться в тексте хотя бы раз, иначе узел выдаёт ошибку. См. [Диалог нескольких спикеров](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide#%D0%B4%D0%B8%D0%B0%D0%BB%D0%BE%D0%B3-%D0%BD%D0%B5%D1%81%D0%BA%D0%BE%D0%BB%D1%8C%D0%BA%D0%B8%D1%85-%D0%B3%D0%BE%D0%BB%D0%BE%D1%81%D0%BE%D0%B2) в руководстве по промптам.

### Ограничения клонирования голоса

Узел Instant Voice Clone принимает от 1 до 20 записей, рекомендует от 10 до 30 секунд на клип и проверяет, что общая длительность остаётся меньше 270 секунд. Параметр `enhance_audio_quality` включён по умолчанию. Советы по записи см. в разделе [Качество клонирования голоса](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide#%D0%BA%D0%B0%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE-%D0%BA%D0%BB%D0%BE%D0%BD%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B3%D0%BE%D0%BB%D0%BE%D1%81%D0%B0) руководства по промптам.

### Аккаунт и цены

Для этих узлов требуется вход в аккаунт ComfyUI, а оплата взимается за каждое использование. Ориентировочные цены из узлов: текст в речь стоит около $21.45 за 1M байт текста, речь в текст: $0.00858 за минуту, а клонирование голоса бесплатно.

## Доступные рабочие процессы

Три готовых шаблона охватывают основные сценарии Fish Audio: преобразование текста в речь, клонирование голоса в речь и преобразование речи в текст. Откройте их из Библиотеки шаблонов в ComfyUI или запустите напрямую в Comfy Cloud. Для шаблонов клонирования голоса и преобразования речи в текст требуется ComfyUI 0.34.0 или новее. У Drama 3 есть два собственных шаблона, описанных на [странице Drama 3](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/drama-3).

### Fish Audio: Текст в речь

Сгенерируйте речь из своего текста с помощью предустановленного голоса. Напишите текст с инлайн-тегами из [руководства по промптам](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide), затем выберите другой пресет в Voice Selector или подключите клонированный голос. ![Предпросмотр рабочего процесса Fish Audio: Text to Speech](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_text_to_speech-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Fish Audio: Text to Speech» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadAudio`:

## fish_audio_example.mp3

Узел `LoadAudio` 11 · `fish_audio_example.mp3`

### Fish Audio: Клонирование голоса в речь

Клонируйте голос по короткой записи, а затем используйте его для озвучивания любого текста. Запишите от 2 до 3 клипов длительностью 15–20 секунд, загрузите их через узел `LoadAudio` (или запишите напрямую в узле `RecordAudio`) и подключите выход Instant Voice Clone к узлу Text to Speech. Советы по записи см. в разделе [Качество клонирования голоса](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide#%D0%BA%D0%B0%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE-%D0%BA%D0%BB%D0%BE%D0%BD%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B3%D0%BE%D0%BB%D0%BE%D1%81%D0%B0) руководства по промптам. ![Предпросмотр рабочего процесса Fish Audio: Voice Clone to Speech](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_voice_clone_tts-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Fish Audio: Voice Clone to Speech» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadAudio`:

## api_fishaudio_voice_clone_tts_fish_audio_example.mp3

Узел `LoadAudio` 11 · `api_fishaudio_voice_clone_tts_fish_audio_example.mp3`

### Fish Audio: Речь в текст

Транскрибируйте аудиоклип в текст. Язык определяется автоматически среди более чем 80 языков, а включение `precise_timestamps` возвращает время начала и конца каждого сегмента в формате JSON, что удобно для субтитров. ![Предпросмотр рабочего процесса Fish Audio: Speech to Text](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_speech_to_text-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Fish Audio: Speech to Text» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadAudio`:

## fish_audio_example.mp3

Узел `LoadAudio` 11 · `fish_audio_example.mp3`

## Начать

  1. Обновите ComfyUI до последней версии
  2. Откройте шаблон рабочего процесса выше или добавьте узлы Fish Audio из меню узлов в разделе `partner/audio/Fish Audio`
  3. Войдите в свою учётную запись ComfyUI, когда появится запрос
  4. Напишите свой сценарий с помощью встроенных тегов из [руководства по промптам](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide)
  5. Запустите рабочий процесс и просмотрите или сохраните аудио



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/fishaudio/fish-audio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/fishaudio/fish-audio)

[Voice Isolation](https://docs.comfy.org/ru/tutorials/partner-nodes/elevenlabs/voice-isolation)[Drama 3](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/drama-3)
