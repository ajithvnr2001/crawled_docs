---
url: https://docs.comfy.org/ru/custom-nodes/backend/manager/
title: \u041e\u043f\u0443\u0431\u043b\u0438\u043a\u043e\u0432\u0430\u0442\u044c \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0439 \u0443\u0437\u0435\u043b \u0432 ComfyUI Manager - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:24.671619+00:00
---

# Опубликовать пользовательский узел в ComfyUI Manager - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/backend/manager/

## На этой странице

Наверх

  * Использование ComfyUI Manager
  * Файлы ComfyUI Manager



Упаковка и публикация

# Опубликовать пользовательский узел в ComfyUI Manager

Копировать страницуКопировать страницу

Зарегистрируйте пользовательский узел в ComfyUI Manager: создайте pull request для добавления в custom-node-list.json и проверьте требования к git-репозиторию.

Копировать страницуКопировать страницу

### Использование ComfyUI Manager

Чтобы ваш пользовательский узел стал доступен через **ComfyUI Manager** , сохраните его как git-репозиторий (обычно на `github.com`), а затем отправьте Pull Request в репозиторий **ComfyUI Manager** , в котором вы отредактировали `custom-node-list.json`, добавив свой узел. [Подробнее](https://github.com/Comfy-Org/ComfyUI-Manager?tab=readme-ov-file#how-to-register-your-custom-node-into-comfyui-manager). Когда пользователь устанавливает узел, **ComfyUI Manager** :

1

Клонировать репозиторий

выполняет git clone репозитория,

2

Установить зависимости Python

устанавливает зависимости pip, перечисленные в репозитории пользовательского узла в файле `requirements.txt` (если он есть),
    
    
    pip install -r requirements.txt
    

Как всегда бывает с `pip`, требования вашего узла могут конфликтовать с другими пользовательскими узлами. Не делайте свой `requirements.txt` строже, чем нужно.

3

Выполнить скрипт установки

выполняет `install.py`, если он присутствует в репозитории пользовательского узла. 

`install.py` выполняется из корневого каталога пользовательского узла

### Файлы ComfyUI Manager

Как указано выше, есть ряд файлов и скриптов, которые **ComfyUI Manager** использует для управления жизненным циклом пользовательского узла. Все они необязательны.

  * `requirements.txt`: зависимости Python, как указано выше
  * `install.py`, `uninstall.py`: выполняются при установке или удалении пользовательского узла 

Пользователи могут просто удалить каталог, поэтому нельзя рассчитывать на то, что `uninstall.py` будет выполнен

  * `disable.py`, `enable.py`: необязательные хуки. Только классический сценарий с git clone запускает их при отключении или повторном включении узла. Текущие действия отключения и включения просто перемещают папку, поэтому не полагайтесь на эти скрипты 

`enable.py` выполняется только при повторном включении отключённого узла. Он должен лишь отменять всё, что сделано в `disable.py`

При отключении пользовательского узла его папка перемещается в `ComfyUI/custom_nodes/.disabled/`, и Comfy игнорирует её, пока она там находится

  * `node_list.json`: требуется, только если схема NODE_CLASS_MAPPINGS пользовательских узлов отличается от стандартной.

Официальные детали смотрите в [руководстве ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager?tab=readme-ov-file#custom-node-support-guide).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/backend/manager.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/backend/manager)

[Публикация узлов](https://docs.comfy.org/ru/registry/publishing)[Заявить права на узел](https://docs.comfy.org/ru/registry/claim-my-node)
