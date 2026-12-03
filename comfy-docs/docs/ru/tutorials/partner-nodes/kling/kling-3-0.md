---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/kling/kling-3-0/
title: Kling 3.0 \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0438 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:35.492215+00:00
---

# Kling 3.0 в ComfyUI: генерация видео и изображений - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/kling/kling-3-0/

## На этой странице

Наверх

  * В чём сильные стороны Kling 3.0
  * Примеры выходов
  * Доступные модели
  * Узнать больше
  * Kling 3.0: текст в изображение
  * Kling 3.0: генерация видео
  * Kling 3.0: видео из первого и последнего кадра
  * Kling 3.0: управление движением
  * Классические модели Kling (EOL)
    * Выведенные из эксплуатации шаблоны рабочих процессов и их замены



Kling

# Kling 3.0 в ComfyUI: генерация видео и изображений

Копировать страницуКопировать страницу

Kling 3.0 в ComfyUI: многосюжетное видео с нативным аудио, первый и последний кадры, управление движением и Kling Image 3.0 для текст-в-изображение.

Копировать страницуКопировать страницу

Kling 3.0: одна из самых продвинутых мультимодальных систем генерации, теперь доступная в ComfyUI через партнёрские узлы. В этот выпуск входят **Kling Video 3.0** , **Kling Video 3.0 Omni** , **Kling Image 3.0** и **Kling Image 3.0 Omni** , которые приносят возможности генерации видео, изображений, аудиовизуального контента и повествований прямо в ваши рабочие процессы на основе узлов.

## В чём сильные стороны Kling 3.0

  * **Многокадровая генерация** : создание нескольких кадров с контролем длительности за одну генерацию
  * **Согласованность субъекта** : сохранение идентичности персонажа и объекта при движении камеры и развитии сцены
  * **Нативное аудио с учётом персонажей** : многоязычные диалоги с точной синхронизацией губ и выравниванием мимики
  * **Нативный рендеринг текста** : чёткий структурированный текст на экране для рекламы, интерфейсных сцен и брендированного контента



## Примеры выходов

Генерация текста в изображение с помощью модели Kling 3.0: ![Kling 3.0: пример «текст в изображение»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_kling_v3_t2i.png)

## Доступные модели

Модель| Тип| Описание  
---|---|---  
**Kling Video 3.0**|  Видео| Стандартная генерация видео с поддержкой нескольких ракурсов  
**Kling Video 3.0 Omni**|  Видео| Расширенная генерация видео с аудиовизуальными возможностями  
**Kling Image 3.0**|  Изображение| Высококачественная генерация изображений  
**Kling Image 3.0 Omni**|  Изображение| Мультимодальная генерация изображений с расширенными функциями  
  
## Узнать больше

Подробные примеры, промпты и видеодемонстрации возможностей Kling 3.0 собраны в нашем блоге:

## Модели Kling 3.0 уже доступны

Полное объявление с примерами видео, советами по промптам и подробным разбором возможностей.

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

## Kling 3.0: текст в изображение

Создайте изображение по текстовому промпту с помощью модели Kling 3.0. ![Kling 3.0: предпросмотр рабочего процесса «Текст в изображение»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_v3_t2i-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Kling 3.0: Text to Image» в библиотеке шаблонов

**Пример результата** ![Kling 3.0: пример «Текст в изображение»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_kling_v3_t2i.png)

## Kling 3.0: генерация видео

Введите текстовые промпты или промпты с изображениями, чтобы генерировать 15-секундные видеопоследовательности с многокадровыми композициями, сложными движениями камеры и согласованными субъектами. ![Предпросмотр рабочего процесса Kling 3.0: генерация видео](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_v3_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите “Kling 3.0: генерация видео” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## boxing.png

Узел `LoadImage` 1 · `boxing.png`

![boxing.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/boxing.png)

## Kling 3.0: видео из первого и последнего кадра

Загрузите изображения первого и последнего кадра, чтобы сгенерировать непрерывную видеопоследовательность с генерацией из нескольких планов и точным управлением элементами. ![Предпросмотр рабочего процесса Kling 3.0: видео из первого и последнего кадра](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_v3_flf2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти “Kling 3.0: First Last Frame to Video” в Библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## goldenfish_in_bag.png

Узел `LoadImage` 1 · `goldenfish_in_bag.png`

## man_in_daydream.png

Узел `LoadImage` 13 · `man_in_daydream.png`

![goldenfish_in_bag.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/goldenfish_in_bag.png)![man_in_daydream.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/man_in_daydream.png)

## Kling 3.0: управление движением

Перенесите движение с референсного видео на изображение персонажа. Загрузите изображение персонажа и видео-референс движения, и модель проведёт вашего персонажа через действие в клипе, сохраняя его идентичность. Этот рабочий процесс запускает модель Kling 3.0, которая улучшает согласованность лиц по сравнению с предыдущими версиями. ![Предпросмотр рабочего процесса Kling 3.0: управление движением](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling_motion_control3-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Kling 3.0: управление движением» в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage` и `LoadVideo`:

## future_robot.png

Узел `LoadImage` 2 · `future_robot.png`

## boxing_man.mp4

Узел `LoadVideo` 3 · `boxing_man.mp4`

![future_robot.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/future_robot.png)

**Настройки управления движением** Установите `character_orientation` в `video`, если камера и кадрирование должны следовать за клипом движения: это допускает референсные клипы длиной до 30 секунд. Установите `image`, если персонаж сохраняет кадрирование статичного изображения: это ограничивает клип 10 секундами. Оставьте `mode` на `pro` для финального результата и переключите на `std` для более дешёвых тестов. `keep_original_sound` переносит аудио клипа в результат, а `model` переключается обратно на `kling-v2-6` для предыдущего поколения. В этом рабочем процессе используется тот же узел `Kling Motion Control`, что и в примере [Kling 2.6 Motion Control](https://docs.comfy.org/ru/tutorials/partner-nodes/kling/kling-motion-control), поэтому советы по входным данным с той страницы применимы и здесь.

## Классические модели Kling (EOL)

**Прекращение поддержки (EOL)** : Следующие классические модели Kling и шаблоны рабочих процессов будут выведены из эксплуатации **15 сентября 2026 г.** : Kling V1.5, V1.6, V2.1, V2.1 Master и API Kolors Virtual Try-On. Связанные партнёрские узлы останутся в ComfyUI, но эти варианты моделей перестанут работать после даты вывода из эксплуатации.

### Выведенные из эксплуатации шаблоны рабочих процессов и их замены

Удалённый шаблон| Рекомендуемая замена  
---|---  
`api_kling_i2v` (V2.1 Master)| [`api_kling_o3_i2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling_o3_i2v.json) или [`api_kling2_6_i2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling2_6_i2v.json)  
`api_kling_effects` (V1.6)| Рабочие процессы эффектов Kling 3.0 (`api_kling_v3_*`)  
`api_kling_flf` (V1.6)| [`api_kling_v3_flf2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling_v3_flf2v.json) или [`api_kling_o3_flf2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling_o3_flf2v.json)  
`api_kling_dual_characters_effects` (V1.6)| Рабочие процессы эффектов Kling 3.0 (`api_kling_v3_*`)  
  
Для виртуальной примерки используйте [Flux Виртуальная примерка](https://docs.comfy.org/built-in-nodes/FluxVTONode) (`api_flux_vto`) или другие поддерживаемые альтернативы. FLUX VTO и шаблоны для модной одежды на основе Gemini не затронуты этим выводом из эксплуатации.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/kling/kling-3-0.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/kling/kling-3-0)

[Kling 4.0](https://docs.comfy.org/ru/tutorials/partner-nodes/kling/kling-4-0)[Виртуальная примерка Kling](https://docs.comfy.org/ru/tutorials/partner-nodes/kling/kling-virtual-try-on)
