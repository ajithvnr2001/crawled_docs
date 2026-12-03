---
url: https://docs.comfy.org/ru/registry/publishing/
title: \u041f\u0443\u0431\u043b\u0438\u043a\u0430\u0446\u0438\u044f \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0445 \u0443\u0437\u043b\u043e\u0432 \u0432 Comfy Registry - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:22.890909+00:00
---

# Публикация пользовательских узлов в Comfy Registry - ComfyUI

> Source: https://docs.comfy.org/ru/registry/publishing/

## На этой странице

Наверх

  * Настроить аккаунт в реестре
    * Посмотреть учебник
    * Создать издателя
    * Создать API-ключ для публикации в реестре
    * Добавить метаданные
    * Исключить файлы с помощью .comfyignore
  * Опубликовать в реестре
    * Вариант 1: Comfy CLI
    * Вариант 2: Github Actions



Упаковка и публикация

# Публикация пользовательских узлов в Comfy Registry

Копировать страницуКопировать страницу

Создайте аккаунт Comfy Registry, издателя и API-ключ, добавьте метаданные узла и опубликуйте пользовательские узлы через Comfy CLI или GitHub Actions.

Копировать страницуКопировать страницу

## Настроить аккаунт в реестре

Следуйте приведённым ниже шагам, чтобы настроить аккаунт в реестре и опубликовать свой первый узел.

### Посмотреть учебник

### Создать издателя

Издатель представляет собой идентичность, которая может публиковать пользовательские узлы в реестре. Каждый пользовательский узел должен включать идентификатор издателя в [файле](https://docs.comfy.org) pyproject.toml. Перейдите на [Comfy Registry](https://registry.comfy.org) и создайте аккаунт издателя. ID издателя глобально уникален, и его нельзя изменить позже, поскольку он используется в URL вашего пользовательского узла. ID издателя указан после символа `@` на странице вашего профиля. ![Hero Dark](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/publisherid.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=95e3271276938f1ec1226f172ffc020f)

### Создать API-ключ для публикации в реестре

**Важно:** Этот API-ключ предназначен специально для **публикации пользовательских узлов в реестре и ComfyUI-Manager**. Если вместо этого вы хотите использовать платные партнёрские узлы в своих рабочих процессах, см. [Обзор партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/overview).

Перейдите [сюда](https://registry.comfy.org/nodes) и нажмите на издателя, для которого хотите создать API-ключ. Этот ключ будет использоваться для публикации пользовательских узлов в реестре (который обеспечивает работу ComfyUI-Manager) через CLI или GitHub Actions. ![Создать ключ для конкретного издателя](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/pat-1.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=6f9c94583f78457419cfde793f49f387) Присвойте API-ключу имя и сохраните его в надёжном месте. Если вы его потеряете, придётся создать новый ключ. ![Создать API-ключ](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/pat-2.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=490347389e83b978f4c65b0e6a7b5d33)

### Добавить метаданные

Вы установили comfy-cli? [Сначала установите его](https://docs.comfy.org/ru/comfy-cli/getting-started).
    
    
    comfy node init
    

Эта команда создаст следующие метаданные:
    
    
    # pyproject.toml
    [project]
    name = "" # Уникальный идентификатор вашего узла. Неизменяемый после создания.
    description = ""
    version = "1.0.0" # Версия пользовательского узла. Должна соответствовать семантическому версионированию.
    license = { file = "LICENSE.txt" }
    dependencies  = [] # Заполняется из requirements.txt
    
    [project.urls]
    Repository = "https://github.com/..."
    
    [tool.comfy]
    PublisherId = "" # TODO (укажите ID издателя с сайта Comfy Registry).
    DisplayName = "" # Отображаемое имя пользовательского узла. Можно изменить позже.
    Icon = "https://example.com/icon.png" # SVG, PNG, JPG или GIF (МАКС. 800x400px)
    

Добавьте этот файл в свой репозиторий. Ознакомьтесь со [спецификациями](https://docs.comfy.org/ru/registry/specifications), чтобы узнать больше о файле pyproject.toml.

### Исключить файлы с помощью `.comfyignore`

По умолчанию `comfy node publish` упаковывает каждый файл, отслеживаемый `git`. Чтобы файлы, предназначенные только для разработки (тесты, дизайн-ассеты, большие примеры), не попадали в публикуемый архив, добавьте файл `.comfyignore` в корень вашего репозитория. Синтаксис совпадает с [`.gitignore`](https://git-scm.com/docs/gitignore):
    
    
    # Ассеты только для разработки
    docs/
    tests/
    *.psd
    .vscode/
    

  * `.comfyignore` дополняет `.gitignore`: файлы, не отслеживаемые git, уже исключены. Используйте `.comfyignore`, чтобы исключить файлы, которые вы _храните_ в git, но не хотите включать в архив реестра.
  * Каталоги, перечисленные в [`[tool.comfy].includes`](https://docs.comfy.org/ru/registry/specifications), принудительно включаются, даже если они соответствуют шаблону `.comfyignore` (полезно, когда собранная папка `dist/` игнорируется git, но должна попасть в архив).
  * Зафиксируйте `.comfyignore` в своём репозитории, чтобы локальные запуски и CI создавали одинаковый архив.



## Опубликовать в реестре

### Вариант 1: Comfy CLI

Выполните команду ниже, чтобы вручную опубликовать узел в реестре.
    
    
    comfy node publish
    

Система запросит API-ключ.
    
    
    API Key for publisher '<publisher id>': ****************************************************
    
    ...Version 1.0.0 Published. 
    See it here: https://registry.comfy.org/publisherId/your-node
    

Учтите, что по умолчанию API-ключ скрыт.

При копировании и вставке через CTRL+V (в Windows) в конце API-ключа может появиться дополнительный символ \x16, например: ************************************************\x16.РЕКОМЕНДУЕТСЯ вставлять API-ключ через правую кнопку мыши.

### Вариант 2: Github Actions

Публикуйте узел автоматически через Github Actions.

1

Настроить Github Secret

Перейдите в Settings -> Secrets and Variables -> Actions, затем на вкладке Secrets в разделе Repository secrets выберите New Repository Secret.Создайте секрет с именем `REGISTRY_ACCESS_TOKEN` и укажите в качестве значения ваш API-ключ.

2

Создать Github Action

Скопируйте код ниже и вставьте его в файл `/.github/workflows/publish_action.yml`
    
    
    name: Publish to Comfy registry
    on:
      workflow_dispatch:
      push:
        branches:
          - main
        paths:
          - "pyproject.toml"
    
    jobs:
      publish-node:
        name: Publish Custom Node to registry
        runs-on: ubuntu-latest
        steps:
          - name: Check out code
            uses: actions/checkout@v7
          - name: Publish Custom Node
            uses: Comfy-Org/publish-node-action@main
            with:
              personal_access_token: ${{ secrets.REGISTRY_ACCESS_TOKEN }} ## Добавьте свой личный токен доступа в секреты репозитория Github и укажите ссылку на него здесь.
    

Если ваша рабочая ветвь называется не `main`, например `master`, добавьте её имя в раздел branches.

3

Проверить Github Action

Отправьте обновление номера версии в `pyproject.toml`. Обновлённый узел должен появиться в реестре.

Github Action будет автоматически запускаться каждый раз, когда вы отправляете обновление файла `pyproject.toml`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/registry/publishing.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/registry/publishing)

[Обзор реестра](https://docs.comfy.org/ru/registry/overview)[Опубликовать в Manager](https://docs.comfy.org/ru/custom-nodes/backend/manager)
