---
url: https://docs.comfy.org/de/development/comfy-router/models/kelly/kelly-seedance-2-0/code/
title: Kelly Seedance 2.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:08.281138+00:00
---

# Kelly Seedance 2.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kelly/kelly-seedance-2-0/code/

## Auf dieser Seite

Nach oben

  * Anfrage vorbereiten
  * Schema
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



Kelly

# Kelly Seedance 2.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

kelly/kelly-seedance-2.0 über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die Antwort von Router.

Seite kopierenSeite kopieren

API-Referenz für `kelly/kelly-seedance-2.0`, bereitgestellt von Comfy Router vom Anbieter Kelly. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Anfrage vorbereiten

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Für Python führen Sie `pip install comfy-sdk` aus. Für TypeScript führen Sie `npm install @comfyorg/sdk` aus. cURL verwendet reines HTTP. **Modell-ID:** `kelly/kelly-seedance-2.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/kelly/kelly-seedance-2.0`

Router hat für dieses Modell kein eigens verfasstes Eingabe-Schema veröffentlicht, daher gibt es kein Anfragebeispiel, aus dem ein Snippet generiert werden könnte. Router leitet den Body unverändert an Kelly weiter: Erstellen Sie ihn anhand von Kellys eigener API-Dokumentation und senden Sie ihn anschließend mit dem [Router-Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Schema

### Eingaben

Router hat für dieses Modell noch kein eigens verfasstes Eingabe-Schema veröffentlicht: `GET /v2/models/kelly/kelly-seedance-2.0/openapi.json` gibt ein offenes Objekt mit `x-comfy-input-schema-authored: false` zurück. Router leitet den Body unverändert an Kelly weiter, daher ist Kellys eigene API-Dokumentation maßgeblich für die Anfragefelder, und Router führt keine modellspezifische Validierung der Eingaben durch. Die Validierung des Anbieters gilt weiterhin.

### Ausgaben

_Dieses Schema deklariert keine benannten Eigenschaften._

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kelly/kelly-seedance-2-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kelly/kelly-seedance-2-0/code)

[Kelly Seedance 2.0 Fast](https://docs.comfy.org/de/development/comfy-router/models/kelly/kelly-seedance-2-0-fast/code)[Kelly Seedance 2.5](https://docs.comfy.org/de/development/comfy-router/models/kelly/kelly-seedance-2-5/code)
