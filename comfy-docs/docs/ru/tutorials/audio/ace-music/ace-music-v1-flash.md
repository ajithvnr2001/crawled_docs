---
url: https://docs.comfy.org/ru/tutorials/audio/ace-music/ace-music-v1-flash/
title: ACE Music V1 Flash \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u043c\u0443\u0437\u044b\u043a\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:20:01.167934+00:00
---

# ACE Music V1 Flash в ComfyUI: текст в музыку - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/audio/ace-music/ace-music-v1-flash/

## На этой странице

Наверх

  * Рабочий процесс ACE Music V1 Flash
  * Загрузки моделей
  * Связанные ресурсы



ACE Music

# ACE Music V1 Flash в ComfyUI: текст в музыку

Копировать страницуКопировать страницу

Создавайте в ComfyUI песни длительностью до 10 минут с ACE Music V1 Flash по описанию и тексту песни: 48 кГц, стерео, 30 языков.

Копировать страницуКопировать страницу

ACE Music V1 Flash: открытая модель музыки от ACE для локального вывода. Она построена на Qwen3.5 2B, модифицированной в зацикленный трансформер, который выдаёт песню целиком быстрее, чем она звучит. Вы передаёте ей описание музыки и, при желании, текст песни, а она сначала пишет партитуру, затем аудио. Один запуск создаёт до 10 минут стерео аудио 48 кГц с вокалом на 30 языках. Оставьте текст песни пустым, и трек получится инструментальным.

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

Модель выпущена под [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE). Коммерческое использование разрешено. Если годовая выручка превышает 500 000 USD, сообщите лицензиару письменно в течение 30 дней. Существующее использование может продолжаться 90 дней с этого уведомления, после чего нужна отдельная письменная лицензия. Предоставление модели другим как сервиса генерации музыки требует отдельной лицензии независимо от выручки.

## Рабочий процесс ACE Music V1 Flash

Шаблон называется **ACE Music V1 Flash: Text to Music**. Он пишет партитуру и план, генерирует аудиокоды из вашего описания и текста песни, а затем сэмплирует волновую форму. ![Рабочий процесс ACE Music V1 Flash: текст в музыку](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash-1.webp)

## Скачать рабочий процесс

Скачайте JSON или найдите «ACE Music V1 Flash» в Библиотеке шаблонов

Заполните четыре входных поля:

  * **Caption** : опишите звук, а не слова. Укажите язык, если текст песни не на английском
  * **Lyrics** : используйте теги `[Verse]` и `[Chorus]` на отдельных строках. Пустое поле означает инструментал
  * **Maximum duration** : потолок в секундах, до 600. Реальная длительность возвращается в выходе `seconds` узла Generate Music и подаётся в пустой латент
  * **Seed** : задаёт мелодию и план. У KSampler есть собственный seed для волновой формы

Описание и текст песни вместе ограничены 4096 символами. Узел **ACE Music Flash Generate ABC** пишет партитуру и план YAML (bpm, тональность, размер, язык) и передаёт оба узлу **ACE Music Flash Generate Music**. Чтобы работать без партитуры, отсоедините связи `abc` и `plan` у Generate Music и установите его `plan_mode` в `generate`; тогда `generate missing ABC` решает, писать ли собственную партитуру (`true`) или работать без неё (`false`, самый быстрый вариант). Пока связь плана подключена, оставляйте `plan_mode` в `use supplied plan`. Не обходите узел ABC через `Ctrl+B`: при обходе его вход caption передаётся в оба текстовых выхода, и Generate Music не может прочитать caption как план. Этот граф не поддерживает референсное аудио и клонирование голоса, пение в тембре референс-трека, перерисовку секций, повторную генерацию с префиксом, стриминг, стемы и транскрипцию.

## Загрузки моделей

## Чекпойнт (INT8)

ace_music_v1_flash_int8_convrot.safetensors (6.92 GB) → ComfyUI/models/checkpoints/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ace_music_v1_flash_int8_convrot.safetensors
    

Готовый для ComfyUI чекпойнт перепакован в [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash). Оригинальные веса находятся в [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash).

## Связанные ресурсы

  * [Страница проекта](https://acemusic.ai/acemusic-v1-flash/)
  * [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/audio/ace-music/ace-music-v1-flash.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/audio/ace-music/ace-music-v1-flash)

[Stable Audio 3](https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-3)[ACE-Step 1.0](https://docs.comfy.org/ru/tutorials/audio/ace-step/ace-step-v1)
