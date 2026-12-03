---
url: https://docs.comfy.org/ru/registry/cicd/
title: CI/CD \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0445 \u0443\u0437\u043b\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:22.246049+00:00
---

# CI/CD пользовательских узлов - ComfyUI

> Source: https://docs.comfy.org/ru/registry/cicd/

## На этой странице

Наверх

  * Введение
    * Запуск рабочих процессов Comfy с помощью Github Actions
    * Результаты
    * Публикация версий из GitHub Actions



Упаковка и публикация

# CI/CD пользовательских узлов

Копировать страницуКопировать страницу

Тестируйте пользовательские узлы ComfyUI до публикации: Comfy-Action запускает рабочие процессы в GitHub Actions, а результаты видны на панели CI/CD.

Копировать страницуКопировать страницу

## Введение

При внесении изменений в пользовательские узлы нередко что-то ломается в Comfy или в других пользовательских узлах. Проверять всё на каждой операционной системе и при разных конфигурациях Pytorch зачастую нереально.

### Запуск рабочих процессов Comfy с помощью Github Actions

[Comfy-Action](https://github.com/Comfy-Org/comfy-action) позволяет запускать файл workflow.json Comfy в Github Actions. Он поддерживает загрузку моделей, пользовательских узлов и работает в Linux/Mac/Windows.

### Результаты

Выходные файлы загружаются на [панель CI/CD](https://ci.comfy.org/), и их можно просмотреть как последний шаг перед коммитом новых изменений или публикацией новых версий пользовательского узла. ![ComfyCI](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfyci.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=443608968123247168b89b026ed2ae0e)

### Публикация версий из GitHub Actions

[Publish Node Action](https://github.com/Comfy-Org/node-publish-action) публикует версию из вашего `pyproject.toml` в Registry, поэтому для релиза достаточно поднять версию. Добавьте свой токен доступа к Registry как секрет репозитория с именем `REGISTRY_ACCESS_TOKEN` в разделе **Settings** > **Secrets and variables** > **Actions** , затем добавьте этот рабочий процесс:
    
    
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
            uses: actions/checkout@v4
          - name: Publish Custom Node
            uses: Comfy-Org/publish-node-action@main
            with:
              personal_access_token: ${{ secrets.REGISTRY_ACCESS_TOKEN }}
    

Публикуется та версия, которая указана в поле `version` в `pyproject.toml`. Обновите её до запуска рабочего процесса.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/registry/cicd.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/registry/cicd)

[Качество и безопасность](https://docs.comfy.org/ru/registry/standards)[pyproject.toml](https://docs.comfy.org/ru/registry/specifications)
