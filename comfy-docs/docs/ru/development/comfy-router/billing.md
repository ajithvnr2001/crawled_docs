---
url: https://docs.comfy.org/ru/development/comfy-router/billing/
title: \u0412\u044b\u0441\u0442\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0441\u0447\u0435\u0442\u043e\u0432 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:28.276822+00:00
---

# Выставление счетов Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/billing/

## На этой странице

Наверх

  * Сведения о списании средств за модели
  * Сверка списаний
  * Что дальше



Router API

# Выставление счетов Comfy Router

Копировать страницуКопировать страницу

Как Comfy Router списывает средства за вызовы моделей, что означает поле billing.charges_on_policy_rejection в каталоге и как сверять использование.

Копировать страницуКопировать страницу

Средства списываются тогда, когда провайдер выставляет счёт Comfy. То же правило действует для синхронных вызовов и вызовов [в очереди](https://docs.comfy.org/ru/development/comfy-router/queue#%D0%B8%D0%B4%D0%B5%D0%BC%D0%BF%D0%BE%D1%82%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%B8-%D0%B2%D1%8B%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D1%87%D0%B5%D1%82%D0%BE%D0%B2), а [повтор](https://docs.comfy.org/ru/development/comfy-router/errors#%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D1%8B-%D0%BF%D0%BE%D0%B2%D1%82%D0%BE%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%BE%D0%BF%D1%8B%D1%82%D0%BE%D0%BA) с тем же ключом, который воспроизводит результат, не приводит к повторному списанию.

## Сведения о списании средств за модели

`GET /v2/models` и ответ с подробными данными о модели содержат поле `billing.charges_on_policy_rejection`. Оно описывает отказ по политике, а не любую ошибку и не оценку цены.

Значение| Что означает  
---|---  
`yes`| За отказ по политике средства списываются.  
`no`| За отказ по политике средства не списываются.  
`unknown`| Пока никому не известно, как ведёт себя система. Считайте, что средства могут быть списаны.  
  
Сравнивайте эти строки явно: `"no"` в Python и JavaScript считается истинным значением. Любое нераспознанное значение считайте `unknown`. Запрос, отклонённый из-за нехватки кредитов, возвращает `insufficient_credits`.

## Сверка списаний

Ответы провайдера могут содержать собственные данные о стоимости или использовании; это не списание Comfy. `X-Comfy-Credits-Used` доступен только для некоторых моделей и только в успешных ответах. Когда Router воспроизводит результат для того же `Idempotency-Key`, он повторяет исходный заголовок с `Idempotent-Replayed: true`. Вызов всё равно списывается один раз, поэтому не учитывайте воспроизведённый заголовок повторно. Отсутствие заголовка не означает, что вызов был бесплатным. Для сверки используйте [использование рабочего пространства и счета](https://platform.comfy.org/settings/billing), а при разборе списания сохраняйте ID запроса.

## Что дальше

  * [Ограничения](https://docs.comfy.org/ru/development/comfy-router/limitations#%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B2-comfy): что Router сообщает о списаниях, а что нет.
  * [Ошибки и повторы](https://docs.comfy.org/ru/development/comfy-router/errors): как повторить запрос, не создавая второй оплачиваемый вызов.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/billing.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/billing)

[Ошибки и повторные попытки](https://docs.comfy.org/ru/development/comfy-router/errors)[LiteLLM](https://docs.comfy.org/ru/development/comfy-router/litellm)
