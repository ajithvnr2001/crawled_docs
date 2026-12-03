---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seedance-2-0-real-human/
title: Seedance 2.0 Real Human: \u0432\u0438\u0434\u0435\u043e \u0440\u0435\u0430\u043b\u044c\u043d\u044b\u0445 \u043b\u044e\u0434\u0435\u0439 \u043f\u043e\u0441\u043b\u0435 \u043f\u0440\u043e\u0432\u0435\u0440\u043a\u0438 \u043b\u0438\u0447\u043d\u043e\u0441\u0442\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:32.137407+00:00
---

# Seedance 2.0 Real Human: видео реальных людей после проверки личности - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seedance-2-0-real-human/

## На этой странице

Наверх

  * Что умеет Seedance 2.0 Real Human
  * Видеоруководство
  * Как работает верификация в ComfyUI
    * Первый запуск (требуется верификация)
    * Скриншоты процесса верификации
    * Последующие загрузки (без верификации)
    * Пропуск верификации с существующим Group ID
  * Доступные рабочие процессы
    * Seedance 2.0 Real Human: референс в видео
    * Seedance 2.0 Real Human: первый и последний кадр в видео



ByteDance

# Seedance 2.0 Real Human: видео реальных людей после проверки личности

Копировать страницуКопировать страницу

Генерируйте видео реальных людей в Seedance 2.0 с сохранением внешности и синхронизацией звука после однократной проверки живости в ComfyUI.

Копировать страницуКопировать страницу

![Seedance 2.0 Real Human Cover](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/cover.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=0301d3247b19cc498f8306ce0c0885eb) **Seedance 2.0 Real Human** доступен прямо в ComfyUI. Вы можете загрузить портрет через рабочий процесс ComfyUI, один раз пройти верификацию, а затем генерировать видео с этим реальным человеком, с устойчивой идентичностью и достоверной мимикой, не покидая ComfyUI. С поддержкой Real Human в ComfyUI вы больше не ограничены виртуальными персонажами. Управляемость Seedance 2.0 и встроенная синхронизация аудио и видео теперь распространяются и на реальных людей: идентичность и игра сохраняются на протяжении всего клипа, а используются те же рабочие процессы на основе узлов, которые вы уже применяете для других генераций Seedance 2.0.

## Что умеет Seedance 2.0 Real Human

  * **Реалистичные люди, кинематографичный контроль** : управляйте движением камеры, освещением и сменой сцен, сохраняя достоверность персонажа
  * **Согласованность персонажа** : черты лица и общий внешний вид остаются стабильными при движении, перемещениях камеры и переходах
  * **Нативная синхронизация видео и аудио** : видео и аудио (диалоги, окружение, музыка) генерируются вместе, обеспечивая более надёжную синхронизацию губ и выразительность мимики
  * **Режиссура с несколькими референсами** : комбинируйте текст с **9 изображениями** , **3 видео** и **3 аудиоклипами** , чтобы зафиксировать внешний вид, движение и ритм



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

## Видеоруководство

Посмотрите полный обзор, в котором показаны верификация и оба рабочих процесса Seedance 2.0 Real Human от начала до конца в ComfyUI.

## Как работает верификация в ComfyUI

Верификация обязательна, прежде чем какое-либо реальное лицо сможет появиться в генерации Seedance 2.0. Она предотвращает подмену личности и несанкционированное использование чьей-либо внешности, а выполняет её ByteDance, соблюдающая новые нормы прозрачности ИИ. Весь процесс управляется из ComfyUI через узел **ByteDance Create Image/Video Asset** : вам нужно лишь ненадолго покинуть ComfyUI, чтобы пройти проверку живости на телефоне или в браузере. ![Узлы ByteDance Create Image/Video Asset, используемые для получения Group ID и Asset ID](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/create_asset_nodes.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=b92f7e56d392659839f060c4cccef19a)

### Первый запуск (требуется верификация)

  1. В ComfyUI добавьте узел **ByteDance Create Image/Video Asset** в рабочий процесс и загрузите портретное изображение
  2. Запустите рабочий процесс: ComfyUI вернёт ссылку на верификацию от ByteDance
  3. Откройте ссылку на телефоне или в браузере и пройдите проверку живости (менее 1 минуты)
  4. После успешной верификации вернитесь в ComfyUI: выход узла теперь содержит проверенный актив



#### Скриншоты процесса верификации

**Шаг 1: Загрузите изображение и запустите процесс, чтобы начать верификацию** ![Загрузите портрет и запустите проверку живости](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_1.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=14a4e0268cb71d57374cbaeb4843c1a1) **Шаг 2: Получите ссылку на верификацию** ![Запуск рабочего процесса возвращает ссылку на верификацию для открытия в браузере](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_2.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=de061f6735e1212ec97e17e5c2535092) **Шаг 3: Пройдите проверку живости на странице H5** ![Пройдите аутентификацию личности на странице верификации H5](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_3.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=1083f8f57730993cc20dc67dda035c91) **Шаг 4: Вернитесь в ComfyUI и сохраните ID (без дополнительных кредитов)** ![После верификации ComfyUI выдаёт Asset ID и Group ID, которые нужно сохранить для повторного использования](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_4.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=4fe58413a38ea8e0c3d9de961e8bfca4) После успешной верификации реального человека узел выдаёт два ID, которые можно использовать в узлах генерации видео Seedance 2.0:

  * **Group ID** : представляет проверенного человека. Сохраните его, чтобы позже повторно использовать ту же личность без повторной верификации
  * **Asset ID** : представляет это конкретное изображение. Подключите его к узлу генерации видео Seedance 2.0, чтобы получить видео с проверенным человеком; его можно повторно использовать в нескольких рабочих процессах



### Последующие загрузки (без верификации)

  1. В ComfyUI загрузите новое фото или видео того же человека с помощью узла **ByteDance Create Image/Video Asset**
  2. Укажите в узле сохранённый **Group ID**
  3. При запуске ByteDance сравнивает черты лица с исходной верификацией
  4. Если совпадение есть, новый актив активируется автоматически и возвращается в ComfyUI, готовый к передаче в генерацию видео Seedance 2.0



#### Пропуск верификации с существующим Group ID

Если вы уже проходили верификацию хотя бы раз, для новых загрузок того же человека часто можно пропустить проверку живости, указав существующий **Group ID**. Если ByteDance распознаёт новое изображение как того же человека, верификация обходится. ![Повторное использование существующего Group ID позволяет пропустить проверку живости, если человек совпадает](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_5.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=641a21d96ed9f2b5b8a7aa6d1e88dd0f)

## Доступные рабочие процессы

В ComfyUI доступны два готовых шаблона Seedance 2.0 Real Human. В обоих узел **ByteDance Create Image/Video Asset** подключён к узлу генерации видео Seedance 2.0, поэтому проверка и генерация выполняются за один запуск.

### Seedance 2.0 Real Human: референс в видео

Используйте проверенный портрет (а также при необходимости дополнительные референсные изображения, видео или аудио), чтобы создать видео Seedance 2.0 с неизменной внешностью реального человека. ![Предпросмотр рабочего процесса Seedance 2.0 Real Human R2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_r2v_real_human-1.webp)

## Запустить Seedance 2.0 Real Human R2V в Comfy Cloud

Попробуйте рабочий процесс Seedance 2.0 Real Human Reference-to-Video прямо в Comfy Cloud.

## Рабочий процесс Seedance 2.0 Real Human R2V

Скачайте файл рабочего процесса Seedance 2.0 Real Human Reference-to-Video.

### Seedance 2.0 Real Human: первый и последний кадр в видео

Укажите проверенные начальный и конечный кадры, чтобы сгенерировать видео между ними, сохранив внешность реального человека. ![Предпросмотр рабочего процесса Seedance 2.0 Real Human FLF2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_flf2v_real_human-1.webp)

## Запустить Seedance 2.0 Real Human FLF2V в Comfy Cloud

Попробуйте рабочий процесс Seedance 2.0 Real Human First-Last-Frame-to-Video прямо в Comfy Cloud.

## Рабочий процесс Seedance 2.0 Real Human FLF2V

Скачайте файл рабочего процесса Seedance 2.0 Real Human First-Last-Frame-to-Video.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/bytedance/seedance-2-0-real-human.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/bytedance/seedance-2-0-real-human)

[Seedance 2.0](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seedance-2-0)[Vcube](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/vcube)
