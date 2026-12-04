---
url: https://docs.comfy.org/de/custom-nodes/js/node-id-migration/
title: Node-ID-Migration f\u00fcr Frontend-Erweiterungen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.281468+00:00
---

# Node-ID-Migration für Frontend-Erweiterungen - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/js/node-id-migration/

Migrationsanleitungen

# Node-ID-Migration für Frontend-Erweiterungen

Seite kopierenSeite kopieren

Migrieren Sie ComfyUI-Frontend-Erweiterungen auf gebrandete String-Node-IDs und die String-Subgraph-Grenzmarker SUBGRAPH_INPUT_ID und SUBGRAPH_OUTPUT_ID.

Seite kopierenSeite kopieren

Das ComfyUI-Frontend normalisiert lokale Node-IDs an internen Grenzen inzwischen auf den gebrandeten String-Typ `NodeId`. Serialisierte Workflows und API-Payloads können weiterhin numerische IDs enthalten, aber Node-IDs in litegraph, etwa `node.id`, `LLink.origin_id` und `LLink.target_id`, sollten nach dem Eintritt in das Frontend als Strings behandelt werden. Verbindungs-IDs (`LLink.id`) und Umleitungs-IDs bleiben Zahlen. Autorinnen und Autoren von Erweiterungen sollten numerische Vergleiche mit Node-IDs vermeiden. Insbesondere werden die Grenzmarker von Subgraphen als gebrandete String-IDs bereitgestellt:

  * `SUBGRAPH_INPUT_ID` wird aus `-10` serialisiert
  * `SUBGRAPH_OUTPUT_ID` wird aus `-20` serialisiert

Vergleichen Sie mit den Strings `'-10'` und `'-20'`, oder normalisieren Sie beide Seiten auf Strings, bevor Sie ältere Werte vergleichen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/js/node-id-migration.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/js/node-id-migration)

[Kontextmenü migrieren](https://docs.comfy.org/de/custom-nodes/js/context-menu-migration)[Verbindungsregistrierung](https://docs.comfy.org/de/custom-nodes/js/link-registration-migration)
