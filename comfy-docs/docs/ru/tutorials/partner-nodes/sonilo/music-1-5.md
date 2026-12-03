---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/sonilo/music-1-5/
title: Sonilo Music 1.5 \u0432 ComfyUI: \u043f\u0435\u0441\u043d\u044f \u0438\u0437 \u0442\u0435\u043a\u0441\u0442\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:39.629602+00:00
---

# Sonilo Music 1.5 в ComfyUI: песня из текста - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/sonilo/music-1-5/

## На этой странице

Наверх

  * Начать
  * Sonilo: Music 1.5 (из текста песни в песню)



Sonilo

# Sonilo Music 1.5 в ComfyUI: песня из текста

Копировать страницуКопировать страницу

Создавайте полноценную песню с вокалом в ComfyUI с помощью партнёрского узла Sonilo Music 1.5: формат промпта, теги для текста и управление длительностью.

Копировать страницуКопировать страницу

Sonilo Music 1.5 превращает текстовый промпт в готовую песню с вокалом. Сначала опишите стиль, затем добавьте блок `Lyrics:` со своим текстом, и узел споёт его. Без блока с текстом модель напишет слова сама. Про саундтреки к видео в Sonilo и старый узел «текст в музыку» читайте в разделе [Sonilo: видео в музыку и текст в аудио](https://docs.comfy.org/ru/tutorials/partner-nodes/sonilo/video-to-music).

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

## Начать

1

Обновить ComfyUI

Обновите ComfyUI до версии, которая включает узел `Sonilo Music 1.5`.

2

Найти рабочий процесс Sonilo Music 1.5

Откройте **Workflow Library** , просмотрите **Templates** и найдите по запросу «Sonilo Music 1.5».

3

Задать направление и текст песни

Заполните промпт, затем нажмите кнопку **Run** или используйте `Ctrl(Cmd) + Enter`.

## Sonilo: Music 1.5 (из текста песни в песню)

Создайте песню по текстовому промпту. Промпт задаёт музыкальное направление, а блок с текстом задаёт слова, которые поются. ![Предпросмотр рабочего процесса Sonilo Music 1.5: текст песни в песню](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_sonilo_music1_5-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Sonilo Music 1.5» в библиотеке шаблонов

**Формат промпта** : сначала опишите музыкальное направление, затем поставьте `Lyrics:` на отдельной строке и напишите песню под ним. Теги в квадратных скобках, такие как `[Verse]`, `[Chorus]` и `[Bridge]`, идут на отдельной строке над каждой секцией, и тег повторяется каждый раз, когда секция возвращается.

  * **Длина** : `auto` подгоняет песню под текст. Переключите `duration` на `custom`, чтобы задать длину от 10 до 360 секунд; при заданной длине текст, который не помещается, обрезается, а короткий повторяется
  * **Лимит промпта** : 2000 символов на направление и текст вместе
  * **Инструментал** : без блока `Lyrics:` укажите в направлении `instrumental`, `no vocals` или `lyric-free`, чтобы получить музыкальную подложку вместо песни
  * **Вывод** : шаблон записывает MP3 через Save Audio (Advanced)

**Пример промпта:**
    
    
    Warm indie folk at 104 BPM, fingerpicked guitar, brushed drums, upright bass,
    male vocal with light harmonies, written for a cooking video intro.
    
    Lyrics:
    [Verse]
    Flour on the wooden board
    Make a well right in the core
    
    [Chorus]
    Roll it out, roll it thin
    Let the kitchen groove begin
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/sonilo/music-1-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/sonilo/music-1-5)

[Видео в музыку](https://docs.comfy.org/ru/tutorials/partner-nodes/sonilo/video-to-music)[HeyGen Voice 1.0](https://docs.comfy.org/ru/tutorials/partner-nodes/heygen/heygen-voice-1)
