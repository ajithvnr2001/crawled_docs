---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/drama-3/
title: Fish Audio Drama 3: \u0443\u043a\u0430\u0437\u0430\u043d\u0438\u044f, \u0442\u0435\u0433\u0438 \u0441\u043b\u043e\u0432 \u0438 \u0448\u0430\u0431\u043b\u043e\u043d\u044b - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:32.313170+00:00
---

# Fish Audio Drama 3: указания, теги слов и шаблоны - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/drama-3/

## На этой странице

Наверх

  * Использовать Drama 3 в ComfyUI
    * Выбрать модель
    * Подключить голоса
  * Режиссировать исполнение
    * Описать подачу
    * Добавить звуки и паузы
    * Режиссировать на любом языке
    * Изменять только отдельные слова
    * Переключать язык внутри строки
    * Объединить приёмы
  * Доступные рабочие процессы
    * Fish Audio Drama 3: режиссируемая постановка
    * Fish Audio Drama 3: диалог двух говорящих
  * Аккаунт и тарифы
  * Начать



Fish Audio

# Fish Audio Drama 3: указания, теги слов и шаблоны

Копировать страницуКопировать страницу

Запустите Fish Audio Drama 3 в ComfyUI: управляйте подачей простыми указаниями и парными тегами слов, используйте готовые шаблоны Drama 3.

Копировать страницуКопировать страницу

Drama 3 представляет собой новейшую модель преобразования текста в речь от Fish Audio, созданную для управления голосом. Вся сцена записывается как один сценарий, манера подачи описывается простым языком прямо в тексте, а парные теги слов изменяют только те слова, которые они окружают. В ComfyUI модель работает в узле Fish Audio Text to Speech при значении `model`, равном `drama-3`. О других моделях Fish Audio см. в разделе [Fish Audio: текст в речь, клонирование голоса и распознавание речи](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/fish-audio).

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

## Использовать Drama 3 в ComfyUI

Партнёрские узлы Fish Audio доступны в меню узлов в разделе `partner/audio/Fish Audio`, и Drama 3 использует те же узлы, что и другие модели: Text to Speech, Speech to Text, Voice Selector и Instant Voice Clone.

### Выбрать модель

Установите для `model` значение `drama-3` в узле Text to Speech.

### Подключить голоса

Выход `voice` узла Voice Selector или Instant Voice Clone подключается к узлу Text to Speech. `drama-3` предоставляет расширяемый вход `voices` с максимум 5 слотами. Если подключён один голос, узел внутренне передаёт его как `reference_id`. При двух и более голосах текст должен обозначать говорящих с помощью `@Voice1`, `@Voice2` и так далее, и каждый подключённый голос должен встречаться в тексте хотя бы один раз, иначе узел выдаёт ошибку.

## Режиссировать исполнение

`drama-3` берёт режиссёрские указания прямо из сценария. Указание простым языком в квадратных скобках меняет подачу начиная с этого места, а парный тег для слова меняет только те слова, которые он охватывает:
    
    
    [calm and inviting] Welcome back to the studio.
    [leans in, conspiratorial] There is one trick nobody tells you about.
    [light, playful] Ready? <whisper>It is all in the timing.</whisper> [bright, back to full voice] And that is the whole secret.
    

### Описать подачу

Поставьте указание в квадратных скобках перед словами, к которым оно относится, и напишите его так, как вы бы объяснили задачу актёру озвучивания: эмоция, намерение, темп или то, к кому обращается персонаж.
    
    
    [barely holding it together, forcing a smile] I'm fine. Really. Go on without me.
    [professional broadcast tone] And now, the headlines.
    

Указание действует до следующего. `[calm]` в начале строки сохраняется на всю строку, если его не заменит другое указание, а несколько указаний в одной строке меняют подачу внутри этой строки.

### Добавить звуки и паузы

Напишите звук или паузу в квадратных скобках в том месте, где они должны прозвучать, например вздох, смех или вдох:
    
    
    I'm fine. [shaky breath] Really. [small laugh] Go on without me.
    

### Режиссировать на любом языке

Указания не обязаны совпадать с языком сценария. Английский сценарий можно режиссировать по-китайски и наоборот:
    
    
    [像是在强忍着眼泪，却努力笑着] I'm fine. Really. Go on without me.
    

### Изменять только отдельные слова

Оберните слова в парный тег, чтобы изменить подачу только этих слов. Поддерживаемые теги: `<whisper>`, `<emphasis>`, `<soft>`, `<fast>`, `<slow>`, `<stress>` и `<forceful>`:
    
    
    It is going to <emphasis>blow</emphasis>.
    I'm fine. Really. <whisper>Go on without me.</whisper>
    

### Переключать язык внутри строки

Fish Audio относит языковые теги к экспериментальным.

Оберните фразу в языковой тег, чтобы переключить язык только для этих слов. Это помогает в строке, где смешаны два языка, или когда фразу нужно прочитать на другом языке:
    
    
    She looked at the menu and said <french>Je voudrais une table pour deux, s'il vous plaît.</french> The waiter smiled.
    

### Объединить приёмы

Указания, теги для слов и [теги фонем](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide#%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%84%D0%BE%D0%BD%D0%B5%D0%BC%D0%B0%D0%BC%D0%B8) работают в одном сценарии, в том числе внутри реплики с несколькими говорящими:
    
    
    @Voice1 [calm and inviting] Welcome back to the studio.
    @Voice2 [leans in, conspiratorial] There is one trick nobody tells you about.
    @Voice1 [light, playful] Ready? <whisper>It is all in the timing.</whisper> [bright, back to full voice] And that is the whole secret.
    

Теги эмоций, тона и эффектов из [руководства по промптам](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide) относятся к другим моделям. В `drama-3` вместо них используйте указания и теги для слов с этой страницы.

## Доступные рабочие процессы

Drama 3 охватывают два готовых шаблона: одна управляемая роль и диалог двух голосов. Откройте их в библиотеке шаблонов в ComfyUI или запустите напрямую в Comfy Cloud. Для обоих требуется ComfyUI 0.40.0 или новее.

### Fish Audio Drama 3: режиссируемая постановка

Озвучьте один сценарий одним голосом. Указания в поле `text` меняют подачу строка за строкой, а `<whisper>...</whisper>` изменяет несколько слов, не затрагивая остальную часть строки. Шаблон стартует с предустановленного голоса Delia, и вы можете заменить его в Voice Selector. ![Предпросмотр рабочего процесса Fish Audio Drama 3: Directed Performance](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_drama3_directed-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Fish Audio Drama 3: Directed Performance» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadAudio`:

## fish_audio_example.mp3

Узел `LoadAudio` 11 · `fish_audio_example.mp3`

### Fish Audio Drama 3: диалог двух говорящих

Сгенерируйте целую сцену за один проход: по одному Voice Selector на каждого говорящего и теги диалога в сценарии. Шаблон поставляется с предустановленными голосами Delia и Sheila:
    
    
    [deep, cinematic narrator] @Voice1 Every night, the city tells a story.
    [soft, close, like a secret] @Voice2 But only one voice ever finishes it.
    [drops to a whisper, then brightens] @Voice1 Fish Audio Drama 3, <whisper>now in ComfyUI</whisper>.
    

![Предпросмотр рабочего процесса Fish Audio Drama 3: Two-Speaker Dialogue](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_drama3_dialogue-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Fish Audio Drama 3: Two-Speaker Dialogue» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadAudio`:

## fish_audio_example.mp3

Узел `LoadAudio` 11 · `fish_audio_example.mp3`

## Аккаунт и тарифы

Для работы узлов необходимо войти в аккаунт ComfyUI; оплата взимается за каждое использование. Drama 3 стоит около $14.30 за 1M байт текста в рамках стартового предложения, затем $35.75 с 13 ноября 2026 года. См. [Тарифы партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing), чтобы узнать ставки кредитов и сроки действия предложения.

## Начать

  1. Обновите ComfyUI до версии 0.40.0 или новее
  2. Откройте один из шаблонов Drama 3 выше или добавьте узлы Fish Audio из `partner/audio/Fish Audio`
  3. Выберите `drama-3` в узле Text to Speech и подключите голос через Voice Selector или Instant Voice Clone
  4. Напишите сценарий с режиссёрскими указаниями и тегами слов, затем запустите его



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/fishaudio/drama-3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/fishaudio/drama-3)

[Обзор](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/fish-audio)[Руководство по промптам](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide)
