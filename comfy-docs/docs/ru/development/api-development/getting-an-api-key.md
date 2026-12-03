---
url: https://docs.comfy.org/ru/development/api-development/getting-an-api-key/
title: \u041f\u043e\u043b\u0443\u0447\u0435\u043d\u0438\u0435 API-\u043a\u043b\u044e\u0447\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.449301+00:00
---

# Получение API-ключа - ComfyUI

> Source: https://docs.comfy.org/ru/development/api-development/getting-an-api-key/

## На этой странице

Наверх

  * Создание API-ключа
  * Управление API-ключами
  * Использование API-ключа



Разработка с Comfy

# Получение API-ключа

Копировать страницуКопировать страницу

Узнайте, как создать API-ключ Comfy Platform и управлять им для доступа к Cloud API, партнёрским узлам и другим сервисам.

Копировать страницуКопировать страницу

API-ключ: это ваши учётные данные для доступа к сервисам Comfy Platform, в том числе:

  * [Cloud API](https://docs.comfy.org/ru/development/cloud/overview): программный вызов эндпоинтов Comfy Cloud
  * [Интеграция API партнёрских узлов](https://docs.comfy.org/ru/development/comfyui-server/api-key-integration): использование платных партнёрских узлов в локальных рабочих процессах
  * [Agent Tools / MCP](https://docs.comfy.org/ru/agent-tools): подключение к Comfy через MCP
  * [Вход в локальный ComfyUI](https://docs.comfy.org/ru/interface/user#logging-in-with-an-api-key): вход с помощью API-ключа вместо электронной почты



## Создание API-ключа

1

Перейти на платформу Comfy и войти

Откройте [страницу входа на платформу Comfy](https://platform.comfy.org/login) и войдите под соответствующей учётной записью![Перейти на страницу входа платформы](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-1.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=c9516c73148a20ac2de9fcd5f56860c9)

2

Нажать `+ New` в разделе API Keys, чтобы создать API-ключ

Нажмите `+ New` в разделе API Keys, чтобы создать API-ключ![Создать API-ключ](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-2.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=9e1f6dc2a5a28fbbe5074f4267dd8d14)

3

Ввести название API-ключа

![Ввести название API-ключа](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-3.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=112f28de30c52898bca15513706c70f2)

  1. (Обязательно) Введите название API-ключа,
  2. Нажмите `Generate`, чтобы создать его



4

Сохранить полученный API-ключ

![Получить API-ключ](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-4.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=223b5d1941d0d9a2f2644807b08a676f)

API-ключ отображается только при первом создании, поэтому сразу сохраните его после создания. Позже посмотреть его нельзя, так что храните его в безопасном месте. Не передавайте свой API-ключ другим. Если он утёк, удалите его и создайте новый.

## Управление API-ключами

Просматривать все свои API-ключи и управлять ими можно на [platform.comfy.org](https://platform.comfy.org) после входа.

  * **Просмотр существующих ключей** : отображаются имя и дата создания каждого ключа
  * **Удаление ключа** : если ключ скомпрометирован или больше не нужен, удалите его немедленно
  * **Создание дополнительных ключей** : у вас может быть несколько API-ключей для разных приложений



API-ключ отображается только один раз при создании. Сразу сохраните его в надёжном месте. Если вы потеряли ключ, удалите его и создайте новый.

## Использование API-ключа

Получив API-ключ, вы можете:

  1. **Войти в локальный ComfyUI** : перейдите в **Настройки → Пользователь** и выберите вход «Comfy API-ключ»
  2. **Вызывать API партнёрских узлов** : указывайте ключ в `extra_data.api_key_comfy_org` при отправке рабочих процессов
  3. **Использовать Cloud API** : указывайте ключ в заголовках запросов к эндпоинтам Cloud API

В целях безопасности никогда не передавайте свой API-ключ другим и не добавляйте его в систему контроля версий.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/api-development/getting-an-api-key.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/api-development/getting-an-api-key)

[Обзор для разработчиков](https://docs.comfy.org/ru/development/overview)[Примеры](https://docs.comfy.org/ru/development/examples)
