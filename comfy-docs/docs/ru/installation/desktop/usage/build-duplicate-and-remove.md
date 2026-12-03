---
url: https://docs.comfy.org/ru/installation/desktop/usage/build-duplicate-and-remove/
title: \u0414\u0443\u0431\u043b\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u0438\u043b\u0438 \u0443\u0434\u0430\u043b\u0438\u0442\u044c \u0441\u0431\u043e\u0440\u043a\u0443 \u0432 Comfy Desktop - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:09.356770+00:00
---

# Дублировать или удалить сборку в Comfy Desktop - ComfyUI

> Source: https://docs.comfy.org/ru/installation/desktop/usage/build-duplicate-and-remove/

## На этой странице

Наверх

  * Дублировать сборку
  * Удалить сборку



Сборки

# Дублировать или удалить сборку в Comfy Desktop

Копировать страницуКопировать страницу

Скопируйте сборку Comfy Desktop, чтобы изменить её, не трогая оригинал, забудьте сборку, сохранив файлы, или удалите её вместе с ними.

Копировать страницуКопировать страницу

На этой странице описано, как дублировать сборку, забыть её и удалить. Чтобы установить, добавить или подключить сборку, см. [Сборки](https://docs.comfy.org/ru/installation/desktop/usage/instance-management). В меню **More** на странице сборки доступны три действия, описанные ниже. ![Меню More на странице сборки с номерами: 1 Дублировать, 2 Забыть, 3 Удалить](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-more-menu.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=ff62f6d2badb60a443d291e199d4a816)

  1. **Дублировать** : копирует сборку под новым именем.
  2. **Забыть** : убирает сборку из Comfy Desktop и сохраняет её папку.
  3. **Удалить** : удаляет сборку и стирает её файлы.



## Дублировать сборку

Дубликат представляет собой копию сборки, которую можно изменять, не затрагивая оригинал. Вы можете дублировать сборку **Standalone** или сборку Developer Platform Build из рабочего пространства вашей команды.

  1. В [меню быстрых действий](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#quick-actions-from-the-build-list) или меню **More** выберите **Duplicate**.
  2. В окне **Duplicate build** введите имя копии.
  3. Нажмите **Duplicate**.

Comfy Desktop создаёт копию рядом с оригиналом. Когда копия готова, Comfy Desktop открывает страницу сборки копии. Чтобы скопировать сборку и изменить её за один шаг, используйте **Copy & update** в разделе [Обновить ComfyUI](https://docs.comfy.org/ru/installation/desktop/usage/build-management#%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D1%8C-comfyui) или **Copy & change PyTorch** в разделе [Изменить PyTorch](https://docs.comfy.org/ru/installation/desktop/usage/build-management#%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B8%D1%82%D1%8C-pytorch).

## Удалить сборку

Сборку удаляют два действия. **Forget** оставляет её файлы на диске. **Uninstall** удаляет их. **Forget** удаляет сборку из Comfy Desktop. Её папка остаётся на компьютере, и вы можете снова добавить её с помощью [**Add existing build**](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#add-a-comfyui-you-already-have).

  1. Откройте [страницу сборки](https://docs.comfy.org/ru/installation/desktop/usage/build-management) и нажмите **More**.
  2. Выберите **Forget** и подтвердите в **Forget build**.

Для удалённой сборки **Forget** удаляет подключение. Сервер при этом не изменяется. У сборки **Standalone** , которую Comfy Desktop создал из Legacy Desktop, нет **Forget**. **Uninstall** удаляет сборку с этого компьютера. Для удалённой сборки он удаляет её из Comfy Desktop и не изменяет сервер.

**Uninstall** безвозвратно удаляет сборку и все её файлы, и отменить это нельзя. Другие сборки не затрагиваются. Если вы отмените удаление, восстановить файлы, которые Comfy Desktop уже удалил, не получится.

  1. Остановите сборку, если она запущена.
  2. В [меню быстрых действий](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#quick-actions-from-the-build-list) или в меню **More** выберите **Uninstall**.
  3. Проверьте папку, которую показывает диалог, и нажмите **Uninstall**.

У сборки отображается **Uninstalling** и процент выполнения. Когда процесс завершится, сборка исчезнет из **боковой панели** и со страницы **Builds**. Чтобы остановить удаление:

  1. В меню быстрых действий выберите **Cancel**.
  2. Нажмите **Stop uninstalling**.

Сборка остаётся в списке ваших сборок. Восстановить файлы, которые Comfy Desktop уже удалил, нельзя, поэтому удалите сборку снова, чтобы завершить процесс. Если удаление завершается ошибкой, см. раздел [Fix a build that fails](https://docs.comfy.org/ru/installation/desktop/usage/build-troubleshooting#%D0%B8%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D1%83-%D0%BF%D1%80%D0%B8-%D1%81%D0%B1%D0%BE%D0%B5).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/desktop/usage/build-duplicate-and-remove.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/desktop/usage/build-duplicate-and-remove)

[Терминал](https://docs.comfy.org/ru/installation/desktop/usage/build-terminal)[Исправить сборку](https://docs.comfy.org/ru/installation/desktop/usage/build-troubleshooting)
