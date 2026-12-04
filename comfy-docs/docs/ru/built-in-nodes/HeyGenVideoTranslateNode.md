---
url: https://docs.comfy.org/ru/built-in-nodes/HeyGenVideoTranslateNode/
title: HeyGen \u041f\u0435\u0440\u0435\u0432\u043e\u0434 \u0412\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:25.955926+00:00
---

# HeyGen Перевод Видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HeyGenVideoTranslateNode/

Heygen

# HeyGen Перевод Видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

* * *

Копировать страницуКопировать страницу

* * *

Переводит видео с речью на другой язык с клонированием голоса и синхронизацией губ. Этот узел клонирует голос исходного говорящего и заново анимирует рот в соответствии с переведённой речью, создавая естественный результат.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео с речью для перевода.| VIDEO| Да| -  
`язык_перевода`| Целевой язык для переведённого видео.| COMBO| Да| ”Arabic"  
"Bengali"  
"Chinese"  
"Danish"  
"Dutch"  
"English"  
"French"  
"German"  
"Greek"  
"Hindi"  
"Indonesian"  
"Italian"  
"Japanese"  
"Korean"  
"Malay"  
"Polish"  
"Portuguese"  
"Russian"  
"Spanish"  
"Swedish"  
"Tamil"  
"Telugu"  
"Thai"  
"Turkish"  
"Ukrainian"  
"Vietnamese”  
`режим`| ’speed’ работает быстрее; ‘precision’ даёт более качественную синхронизацию губ, но дороже. (по умолчанию: “speed”)| COMBO| Да| ”speed"  
"precision”  
`только_аудио`| Заменить только аудиодорожку, сохранив оригинальные движения губ (без синхронизации губ). (по умолчанию: False)| BOOLEAN| Нет| True  
False  
`количество_говорящих`| Количество говорящих в видео. 0 = определять автоматически. Значения больше 0 отправляются в API как количество говорящих. (по умолчанию: 0)| INT| Нет| от 0 до 10  
`seed`| Не отправляется в HeyGen; измените его, чтобы принудительно запустить повторно. (по умолчанию: 42)| INT| Нет| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Переведённое видео с применённым клонированием голоса и синхронизацией губ.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HeyGenVideoTranslateNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `709438c0c713d6db750643cc48f75352c6f293ae1ff2fd82c1bacb03b2581923`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HeyGenVideoTranslateNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HeyGenVideoTranslateNode)

[HeyGen Talking Photo](https://docs.comfy.org/ru/built-in-nodes/HeyGenTalkingPhotoNode)[Перенос движения Higgsfield Genjutsu](https://docs.comfy.org/ru/built-in-nodes/HiggsfieldMotionTransferNode)
