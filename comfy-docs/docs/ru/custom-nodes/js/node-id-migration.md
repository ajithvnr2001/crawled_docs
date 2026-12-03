---
url: https://docs.comfy.org/ru/custom-nodes/js/node-id-migration/
title: \u041c\u0438\u0433\u0440\u0430\u0446\u0438\u044f \u0438\u0434\u0435\u043d\u0442\u0438\u0444\u0438\u043a\u0430\u0442\u043e\u0440\u043e\u0432 \u0443\u0437\u043b\u043e\u0432 \u0434\u043b\u044f \u0440\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u0438\u0439 \u0444\u0440\u043e\u043d\u0442\u0435\u043d\u0434\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:26.813857+00:00
---

# Миграция идентификаторов узлов для расширений фронтенда - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/node-id-migration/

Руководства по миграции

# Миграция идентификаторов узлов для расширений фронтенда

Копировать страницуКопировать страницу

Переведите расширения фронтенда ComfyUI на строковые идентификаторы узлов и маркеры границ подграфа SUBGRAPH_INPUT_ID и SUBGRAPH_OUTPUT_ID.

Копировать страницуКопировать страницу

Фронтенд ComfyUI теперь нормализует локальные идентификаторы узлов к брендированному строковому типу `NodeId` на внутренних границах. Сериализованные рабочие процессы и payload’ы API по-прежнему могут содержать числовые ID, но идентификаторы узлов в litegraph, такие как `node.id`, `LLink.origin_id` и `LLink.target_id`, после попадания во фронтенд следует рассматривать как строки. ID соединений (`LLink.id`) и ID перенаправлений остаются числами. Авторам расширений следует избегать числовых сравнений с идентификаторами узлов. В частности, пограничные маркеры подграфов представлены как брендированные строковые ID:

  * `SUBGRAPH_INPUT_ID` сериализуется из `-10`
  * `SUBGRAPH_OUTPUT_ID` сериализуется из `-20`

Сравнивайте со строками `'-10'` и `'-20'` или приведите обе стороны к строкам перед сравнением классических значений.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/node-id-migration.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/node-id-migration)

[Миграция контекстного меню](https://docs.comfy.org/ru/custom-nodes/js/context-menu-migration)[Регистрация ссылок](https://docs.comfy.org/ru/custom-nodes/js/link-registration-migration)
