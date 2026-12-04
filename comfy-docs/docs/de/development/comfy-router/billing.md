---
url: https://docs.comfy.org/de/development/comfy-router/billing/
title: Abrechnung bei Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:56.014290+00:00
---

# Abrechnung bei Comfy Router - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/billing/

## Auf dieser Seite

Nach oben

  * Fakten zur Modellabrechnung
  * Abbuchungen abgleichen
  * Weiter



Router API

# Abrechnung bei Comfy Router

Seite kopierenSeite kopieren

Wie Comfy Router Modellaufrufe abrechnet, was das Abrechnungsfeld für Richtlinienablehnungen bedeutet und wie Sie die Nutzung abgleichen.

Seite kopierenSeite kopieren

Sie werden abgerechnet, wenn der Anbieter Comfy abrechnet. Dieselbe Regel gilt für synchrone und [in der Warteschlange befindliche](https://docs.comfy.org/de/development/comfy-router/queue#idempotenz-und-abrechnung) Aufrufe, und ein [erneuter Versuch](https://docs.comfy.org/de/development/comfy-router/errors#wiederholungsergebnisse) mit demselben Schlüssel, der ein Ergebnis erneut ausliefert, ist keine zweite Abbuchung.

## Fakten zur Modellabrechnung

`GET /v2/models` und die Detailantwort eines Modells enthalten `billing.charges_on_policy_rejection`. Dieses Feld beschreibt eine Richtlinienablehnung, nicht jeden Fehler und auch keine Preisschätzung.

Wert| Bedeutung  
---|---  
`yes`| Eine Richtlinienablehnung wird abgerechnet.  
`no`| Eine Richtlinienablehnung wird nicht abgerechnet.  
`unknown`| Das Verhalten wurde noch nicht festgestellt. Behandeln Sie es als möglicherweise abgerechnet.  
  
Vergleichen Sie diese Zeichenketten explizit: `"no"` ist in Python und JavaScript truthy. Behandeln Sie jeden nicht erkannten Wert als `unknown`. Eine Anfrage, die wegen fehlender Credits abgelehnt wird, meldet `insufficient_credits`.

## Abbuchungen abgleichen

Payloads von Anbietern können eigene Kosten- oder Nutzungszahlen enthalten; diese sind nicht die Abbuchung von Comfy. `X-Comfy-Credits-Used` ist nur für einige Modelle und nur bei erfolgreichen Antworten verfügbar. Wenn Router ein Ergebnis für denselben `Idempotency-Key` erneut ausliefert, wiederholt es den ursprünglichen Header mit `Idempotent-Replayed: true`. Der Aufruf wird trotzdem nur einmal abgerechnet, zählen Sie einen erneut ausgelieferten Header also nicht noch einmal mit. Ein fehlender Header bedeutet nicht, dass der Aufruf kostenlos war. Nutzen Sie [Workspace-Nutzung und Rechnungen](https://platform.comfy.org/settings/billing) für den Abgleich und bewahren Sie die Request-ID auf, wenn Sie eine Abbuchung untersuchen.

## Weiter

  * [Einschränkungen](https://docs.comfy.org/de/development/comfy-router/limitations#comfy-charges-and-usage): was Router über Abbuchungen meldet und was nicht.
  * [Fehler und erneute Versuche](https://docs.comfy.org/de/development/comfy-router/errors): erneut versuchen, ohne einen zweiten abgerechneten Aufruf zu erzeugen.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/billing.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/billing)

[Fehler und erneute Versuche](https://docs.comfy.org/de/development/comfy-router/errors)[LiteLLM](https://docs.comfy.org/de/development/comfy-router/litellm)
