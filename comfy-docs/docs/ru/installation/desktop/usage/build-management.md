---
url: https://docs.comfy.org/ru/installation/desktop/usage/build-management/
title: \u0423\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0441\u0431\u043e\u0440\u043a\u043e\u0439 \u0432 Comfy Desktop: \u0441\u0442\u0440\u0430\u043d\u0438\u0446\u0430 \u0441\u0431\u043e\u0440\u043a\u0438, \u043e\u0431\u043d\u043e\u0432\u043b\u0435\u043d\u0438\u044f \u0438 PyTorch - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:36.647382+00:00
---

# Управление сборкой в Comfy Desktop: страница сборки, обновления и PyTorch - ComfyUI

> Source: https://docs.comfy.org/ru/installation/desktop/usage/build-management/

## На этой странице

Наверх

  * Страница сборки
  * Использовать меню More
  * Обновить ComfyUI
    * Переключить канал обновлений
    * Изменить PyTorch
    * Изменить URL удалённой сборки



Сборки

# Управление сборкой в Comfy Desktop: страница сборки, обновления и PyTorch

Копировать страницуКопировать страницу

Откройте страницу сборки в Comfy Desktop, изучите заголовок и вкладки, меню More, обновите ComfyUI, переключите канал обновлений и измените PyTorch.

Копировать страницуКопировать страницу

У каждой сборки есть собственная страница, и именно на ней вы управляете этой сборкой. Чтобы установить, добавить или подключить сборку, см. [Сборки](https://docs.comfy.org/ru/installation/desktop/usage/instance-management). Открыть страницу сборки можно одним из следующих способов:

  * В **боковой панели** нажмите на сборку в разделе **Builds**.
  * В [быстрых действиях](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#quick-actions-from-the-build-list) выберите **Manage**.

![Страница сборки Standalone с именем ComfyUI с номерами: 1 вкладка Overview, 2 Folders, 3 Startup arguments, 4 Snapshots, 5 Terminal, 6 кнопка Start, 7 кнопка More](https://mintcdn.com/dripart/e-g2GNQTFpapu9vW/images/desktop/usage/comfy-desktop-manage-build.png?fit=max&auto=format&n=e-g2GNQTFpapu9vW&q=85&s=e4cc1c4f4a991dc3f8288587d64e9724)

  1. **Overview**
  2. **Folders**
  3. **Startup arguments**
  4. **Snapshots**
  5. **Terminal**
  6. **Start** : **Open** , пока сборка запущена.
  7. **More** (**⋯**): действия для всей сборки.



## Страница сборки

Заголовок сообщает, что это за сборка и запущена ли она. Слева направо:

  * **Название** : нажмите на него или на карандаш (**Edit build name**), чтобы переименовать сборку. Введите новое имя и нажмите `Enter` или нажмите `Esc`, чтобы оставить прежнее. Переименовывать можно сборки Standalone, Portable, git и remote, но не сборки Comfy Cloud и Legacy Desktop. Имя каждой сборки должно быть уникальным.
  * **Чип статуса** : **Выполняется** , **Запуск…** или **Остановка…** , либо метка ошибки, если сборка упала или не запустилась. Нажмите на метку ошибки, чтобы увидеть текст ошибки.
  * **Строка мета** : где выполняется сборка (**This computer** , **Cloud** или **Remote**), её тип и версия, разделённые точками.
  * **Основная кнопка** : **Start** , когда локальная сборка остановлена, **Open** , пока она выполняется, **Open Cloud** для Comfy Cloud и **Open remote** для удалённой сборки.
  * **More** (**⋯**): действия для всей сборки. См. Использовать меню More.

Ниже заголовка каждая вкладка содержит настройки одного типа. Вкладка отображается, только если у сборки есть для неё настройки:

Сборка| Вкладки  
---|---  
Standalone| **Обзор** , **Папки** , **Аргументы запуска** , **Снимки** , **Терминал**  
Remote| **Обзор** , **Аргументы запуска**  
Comfy Cloud| **Обзор** , **Хранилище**  
  
Остальные локальные сборки, например Portable и git, показывают вкладки, для которых у них есть настройки, плюс **Терминал**. У каждой вкладки есть свой раздел: на этой странице или на странице, указанной в столбце «Раздел»:

Вкладка| Что можно сделать| Раздел  
---|---|---  
**Обзор**|  Посмотреть, что запускает сборка, обновить ComfyUI, переключить канал обновлений, изменить PyTorch, изменить URL удалённой сборки| Обновить ComfyUI  
**Папки**|  Выбрать папки моделей, входных данных и выходных данных| [Выбрать папки, которые использует сборка](https://docs.comfy.org/ru/installation/desktop/usage/build-folders#%D0%B2%D1%8B%D0%B1%D0%B5%D1%80%D0%B8%D1%82%D0%B5-%D0%BA%D0%B0%D0%BA%D0%B8%D0%B5-%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D1%82-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0)  
**Аргументы запуска**|  Задать флаги, политику ComfyUI Manager, окно, порт и переменные среды| [Задать аргументы запуска](https://docs.comfy.org/ru/installation/desktop/usage/build-startup-arguments#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D1%82%D1%8C-%D0%B0%D1%80%D0%B3%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0)  
**Снимки**|  Сохранить и восстановить настройки сборки| [Сохранить и восстановить снимки](https://docs.comfy.org/ru/installation/desktop/usage/build-snapshots#save-and-restore-snapshots)  
**Терминал**|  Выполнять команды в среде Python сборки| [Запускать команды в терминале](https://docs.comfy.org/ru/installation/desktop/usage/build-terminal#%D0%B2%D1%8B%D0%BF%D0%BE%D0%BB%D0%BD%D1%8F%D1%82%D1%8C-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B-%D0%B2-%D1%82%D0%B5%D1%80%D0%BC%D0%B8%D0%BD%D0%B0%D0%BB%D0%B5)  
**Хранилище** (Comfy Cloud)| Кэш браузера и загрузки выходных данных| [Задать параметры вывода](https://docs.comfy.org/ru/installation/desktop/usage/build-folders#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D1%82%D1%8C-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B2%D1%8B%D1%85%D0%BE%D0%B4%D0%BE%D0%B2-%D0%B4%D0%BB%D1%8F-%D1%83%D0%B4%D0%B0%D0%BB%D1%91%D0%BD%D0%BD%D1%8B%D1%85-%D1%81%D0%B1%D0%BE%D1%80%D0%BE%D0%BA-%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BE%D0%BA-comfy-cloud)  
  
## Использовать меню More

Кнопка **More** (**⋯**) рядом с **Start** или **Open** содержит действия для всей сборки. В сборке Standalone она содержит:

  * **Stop** , пока сборка запущена.
  * **Rename** выделяет имя в заголовке.
  * **Duplicate**. См. [Дублировать сборку](https://docs.comfy.org/ru/installation/desktop/usage/build-duplicate-and-remove#%D0%B4%D1%83%D0%B1%D0%BB%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D1%83).
  * **Show in Finder** , **Show in Explorer** или **Show in folder** в зависимости от вашей операционной системы.
  * **Export snapshot**. См. [Снимки](https://docs.comfy.org/ru/installation/desktop/usage/build-snapshots#save-and-restore-snapshots).
  * **Forget** и **Uninstall**. См. [Удалить сборку](https://docs.comfy.org/ru/installation/desktop/usage/build-duplicate-and-remove#remove-a-build).

В удалённой сборке она содержит **Rename** и **Forget** , а также **Stop** , пока она запущена. В сборке Comfy Cloud кнопка **More** отображается серой.

## Обновить ComfyUI

Раздел **Overview** показывает, что запускает сборка и где её обновлять. В сборке Standalone отображаются карточка **ComfyUI** и ряд плиток:

  * **PyTorch** : установленная версия PyTorch, целевое оборудование и меню **Change**. См. Изменить PyTorch.
  * **On disk** : место, занимаемое сборкой, ниже указано `{size} free`.
  * **Python** : версия Python и тип сборки.
  * Плитка сведений: поле **Location** сборки с кнопками открытия папки и **Copy path** , а также порт, пока сборка запущена. Сборка, скопированная с другой, также показывает, откуда она взята, например **Duplicated from**.

В других сборках **Overview** перечисляет сведения о сборке по группам: **Build details** , **Running details** (пока сборка запущена), **Location & storage** (только для локальных сборок) и **Lineage** (для сборок, скопированных с другой). Обновление переводит сборку на новейшую версию ComfyUI в её канале. Точка на вкладке **Overview** означает, что доступно обновление. Строка в нижней части карточки **ComfyUI** показывает состояние сборки:

Что показывает строка| Значение| Кнопка  
---|---|---  
**available** , с **Saves a snapshot first · Checked**|  В этом канале есть более новая версия.| **Update**  
**Up to date** , с **Checked**|  В сборке установлена новейшая версия в этом канале.| **Check for updates**  
**Not checked yet**|  У Comfy Desktop нет сведений о версии для этого канала.| **Check for updates**  
  
Чтобы обновить сборку:

  1. В разделе **Overview** нажмите **Update**. Также можно выбрать **Update** в [меню быстрых действий](https://docs.comfy.org/ru/installation/desktop/usage/instance-management#quick-actions-from-the-build-list).
  2. В диалоговом окне **Update ComfyUI** проверьте версии, между которыми переходит сборка, и **Release notes** , затем нажмите **Update now**.

Пока выполняется обновление, вместо вкладок отображается карточка хода выполнения. Если обновление завершится ошибкой, на карточке будут доступны **Try again** и **Dismiss**. Comfy Desktop сохраняет снимок перед обновлением. Если после обновления перестанет работать пользовательский узел, восстановите этот снимок на вкладке **Snapshots**. См. [Snapshots](https://docs.comfy.org/ru/installation/desktop/usage/build-snapshots#save-and-restore-snapshots). Чтобы опробовать новую версию, не затрагивая эту сборку, обновите её копию:

  1. Нажмите стрелку рядом с **Update** (**More update options**) и выберите **Duplicate & update**.
  2. Введите имя копии, затем нажмите **Duplicate & update**.



### Переключить канал обновлений

Канал определяет, откуда поступают обновления.

Если выбрать **Stable** для сборки, которая опережает стабильный выпуск, сборка откатится назад, а более новые коммиты будут удалены.

На карточке **ComfyUI** нажмите на название канала, чтобы открыть раскрывающийся список **Update channel** , затем выберите один из вариантов:

  * **Stable** : проверенные выпуски. Используйте его для большинства сборок. По умолчанию сборки используют этот канал.
  * **Latest on GitHub** : новейшие коммиты из ветви master.

Если выбрать канал, отличный от текущего, строка покажет **Switch to** :

  * Если в этом канале есть более новая версия, нажмите **Update** , чтобы перевести сборку на неё.
  * Если более новой версии нет, нажмите **Switch channel** , чтобы перевести сборку без обновления.
  * Если у Comfy Desktop нет сведений о версии для этого канала, строка покажет **Select this channel and check for updates to see version info.** Нажмите **Check for updates**.



### Изменить PyTorch

Смена PyTorch позволяет сборке использовать другую версию PyTorch или другой бэкенд, например более новую версию CUDA. Меню **Change** появляется на плитке **PyTorch** , когда Comfy Desktop узнаёт, какие версии можно установить для сборки. Перед сменой PyTorch убедитесь, что на диске достаточно свободного места для полной копии окружения сборки.

При смене на версию без torchaudio пакет torchaudio удаляется, и пользовательские узлы, которым он нужен, перестают работать. В меню такие версии помечены.

  1. В разделе **Overview** нажмите **Change** на плитке **PyTorch**.
  2. Наведите указатель на нужную версию.
  3. Выберите один из вариантов: 
     * **Change PyTorch** : изменяет эту сборку. В диалоговом окне **Change PyTorch** показано изменение, а для пакета указан размер загрузки. Comfy Desktop создаёт резервную копию текущего окружения во время изменения и восстанавливает её, если что-то пойдёт не так.
     * **Duplicate & change PyTorch**: вносит изменение в копию этой сборки и оставляет оригинал без изменений. Введите имя копии, затем нажмите **Duplicate & change PyTorch**.

В меню **Change** версии сгруппированы по бэкенду, а установленная версия помечена **In use**. Ночные версии находятся под заголовком, оканчивающимся на **Nightly (unstable)** , а более старые ночные версии исчезают из меню.

### Изменить URL удалённой сборки

Удалённая сборка подключается к серверу ComfyUI по URL. Чтобы указать другой адрес:

  1. В разделе **Overview** в группе **Build details** нажмите на **URL** или на значок карандаша (**Edit connection URL**) рядом с ним.
  2. Введите новый адрес, затем нажмите `Enter` или щёлкните в любом другом месте.

Если не указать схему, Comfy Desktop использует `http://`. Если Comfy Desktop не может прочитать адрес, он сохраняет предыдущий. Пока сборка подключена, строка показывает **Restart to apply** , а запущенный сеанс использует старый адрес до перезапуска.

Последнее изменение 25 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/desktop/usage/build-management.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/desktop/usage/build-management)

[Builds](https://docs.comfy.org/ru/installation/desktop/usage/instance-management)[Папки](https://docs.comfy.org/ru/installation/desktop/usage/build-folders)
