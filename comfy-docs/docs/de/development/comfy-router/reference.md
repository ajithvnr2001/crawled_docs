---
url: https://docs.comfy.org/de/development/comfy-router/reference/
title: Comfy Router API-Referenz - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:34:45.220000+00:00
---

# Comfy Router API-Referenz - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/reference/

## Auf dieser Seite

Nach oben

  * Endpunkte
    * GET /v2/models
    * GET /v2/models/requests
    * GET /v2/models/{provider}/{model}
    * POST /v2/models/{provider}/{model}
    * POST /v2/models/{provider}/{model}/estimate
    * GET /v2/models/{provider}/{model}/openapi.json
    * POST /v2/models/{provider}/{model}/requests
    * GET /v2/models/{provider}/{model}/requests/{request_id}
    * PUT /v2/models/{provider}/{model}/requests/{request_id}/cancel
    * GET /v2/models/{provider}/{model}/requests/{request_id}/recovery
    * GET /v2/models/{provider}/{model}/requests/{request_id}/status
    * POST /v2/native/kling/image-to-video/kling-4.0
    * POST /v2/native/kling/image-to-video/kling-4.0-flash
    * POST /v2/native/kling/omni-video/kling-4.0
    * POST /v2/native/kling/omni-video/kling-4.0-flash
    * GET /v2/native/kling/tasks
    * POST /v2/native/kling/text-to-video/kling-4.0
    * POST /v2/native/kling/text-to-video/kling-4.0-flash
  * Fehlerkategorien
    * Kategorien auf Anfrageebene
    * Kategorien auf Transportebene
  * Antwort-Header
  * Kostenschätzung vor dem Start
  * Ergebnis-Assets
  * Eingabe- und Ausgabeschemas pro Modell
  * Schemas
    * KlingV2CreateTaskResponse
    * KlingV2Output
    * KlingV2QueryTaskResponse
    * KlingV2Task
    * KlingV4Content
    * KlingV4FlashImage2VideoRequest
    * KlingV4FlashOmniVideoRequest
    * KlingV4FlashText2VideoRequest
    * KlingV4Image2VideoRequest
    * KlingV4OmniVideoRequest
    * KlingV4Text2VideoOptions
    * KlingV4Text2VideoRequest
    * RouterAsset
    * RouterAssetOutput
    * RouterAssetOutputStatus
    * RouterAssetSaveStatus
    * RouterBilledWorkspace
    * RouterChargesOnPolicyRejection
    * RouterCostEstimate
    * RouterErrorResponse
    * RouterErrorType
    * RouterGenerationAnswers
    * RouterGenerationChargeState
    * RouterGenerationCompletionOutcome
    * RouterGenerationLifecycle
    * RouterGenerationRetryBilling
    * RouterGenerationRetrySubmit
    * RouterModelBilling
    * RouterModelDetail
    * RouterModelDetailFields
    * RouterModelId
    * RouterModelInput
    * RouterModelInputSchemaDocument
    * RouterModelListEntry
    * RouterModelListResponse
    * RouterModelOutput
    * RouterModelRealtime
    * RouterModelSegment
    * RouterNativeErrorResponse
    * RouterNativeGatewayError
    * RouterNativeGatewayErrorResponse
    * RouterNativeKlingErrorResponse
    * RouterPageCursor
    * RouterProviderSegment
    * RouterQueueCancelInFlightResponse
    * RouterQueueCancelResponse
    * RouterQueueCancelStatus
    * RouterQueuePosition
    * RouterQueueRecoveryAsset
    * RouterQueueRecoveryResponse
    * RouterQueueRecoveryResult
    * RouterQueueRecoveryState
    * RouterQueueRequestId
    * RouterQueueRequestList
    * RouterQueueRequestSummary
    * RouterQueueRequestSummaryFields
    * RouterQueueStatus
    * RouterQueueStatusFields
    * RouterQueueStatusResponse
    * RouterQueueSubmitFields
    * RouterQueueSubmitResponse
    * RouterQueueUrls
    * RouterSpendBudgetDetail
    * RouterValidationErrorContext
    * RouterValidationErrorDetail
    * RouterValidationErrorInput
    * RouterValidationErrorResponse
    * RouterWarning



Referenz

# Comfy Router API-Referenz

Seite kopierenSeite kopieren

Alle Endpunkte, Parameter, Antworttexte und Fehlerkategorien des Comfy Router, generiert aus dem Comfy API-Vertrag.

Seite kopierenSeite kopieren

Die kanonischen, über Modell-IDs adressierten Routen von Comfy Router. Basis-URL: `https://api.comfy.org` Jeder unten aufgeführte Endpunkt ist authentifiziert. Senden Sie `X-API-Key: <api-key>` oder `Authorization: Bearer <jwt>`. Comfy-API-Schlüssel können auch als Bearer-Tokens gesendet werden. `X-API-Key` hat Vorrang, wenn beide Authentifizierungs-Header übermittelt werden. Informationen zum Unterschied zwischen Schlüssel und JWT finden Sie unter [Authentifizierungs-Header](https://docs.comfy.org/de/development/comfy-router/headers#anfrage-header), die Zugriffsanforderungen im [Quickstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Endpunkte

### `GET /v2/models`

**Listen Sie die Modelle auf, die Comfy Router ausführen kann.** Listen Sie verfügbare Modell-IDs und Abrechnungsdaten auf. Verwenden Sie `next_cursor`, solange `has_more` wahr ist. **Parameter**

cursor

RouterPageCursor

Opaker Paginierungscursor.Typ: `RouterPageCursor`. Opaker Cursor, der als `next_cursor` zurückgegeben wird, 1–512 Zeichen

limit

integer

Anzahl der Modelle, die pro Seite zurückgegeben werden.Bis zu 100, Standard: 20

If-None-Match

string

Der `ETag`, den ein Aufrufer aus einer früheren Antwort mit `200` besitzt.

**Antworten**

200

RouterModelListResponse

OK: eine Seite des Modellkatalogs.Body: `RouterModelListResponse`. Headers: `X-Comfy-Request-Id`, `ETag`, `Cache-Control`

304

no body

Not Modified: Die Seite ist seit dem `ETag`, das der Aufrufer in `If-None-Match` gesendet hat, unverändert.Headers: `X-Comfy-Request-Id`, `ETag`, `Cache-Control`

400

RouterErrorResponse

Ungültige Anfrage. Prüfen Sie den Fehlertyp und den Anfrage-Body.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterErrorResponse

Fehlende oder ungültige Anmeldedaten.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie auf `Retry-After`, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Der Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/models/requests`

**Ihre Anfragen auflisten.** Eine Seite mit den eigenen Anfragen des Aufrufers, Neueste zuerst, in dem Workspace, in dem der Aufrufer tätig ist. `scope` bestimmt, welche Anfragen aufgelistet werden. `saved`, der Standardwert, listet die mit `persist_outputs: true` gesendeten Anfragen auf: Anfragen in der Warteschlange und, sofern das Speichern bei synchronen Aufrufen aktiviert ist, synchrone Läufe. `all` listet jede Anfrage in der Warteschlange auf, unabhängig davon, ob sie mit `persist_outputs: true` gesendet wurde, sowie dieselben synchronen Läufe. Ein synchroner Lauf, der ohne `persist_outputs: true` gesendet wurde, wird nie aufgelistet. Die `request_id` eines synchronen Laufs ist die `X-Comfy-Router-Request-Id`, die seine `200`-Antwort enthielt; er ist immer `COMPLETED`, und es gibt kein Ergebnis, das für ihn abgerufen oder abgebrochen werden kann. Jeder Eintrag enthält die Identität der Anfrage, ihren Warteschlangenstatus, die drei URLs, die sie adressieren, und den Stand der Speicherung ihrer Ausgänge, einschließlich der IDs der Assets, die sie gespeichert hat. Auch eine Anfrage, deren Speicherung noch `pending` oder `saving` ist oder deren Speicherung `failed` ist, wird aufgelistet. Bei `scope=all` enthält eine ohne `persist_outputs: true` gesendete Anfrage `persist_outputs: false` und einen `asset_save_status` von `not_applicable`. Kein Eintrag enthält die Eingabe einer Anfrage oder ihre generierte Ausgabe. Der Verlauf überdauert das gespeicherte Ergebnis: Die generierte Ausgabe einer Anfrage wird nach ihrem Abschluss 24 Stunden lang aufbewahrt; danach antwortet der Ergebnisabruf mit `410 result_expired`, die Anfrage bleibt jedoch mit ihrem `asset_save_status`, `asset_outputs` und `assets` aufgelistet, sodass ein Aufrufer über diese Liste die `request_id` und die Asset-IDs einer gespeicherten Anfrage wiederfindet. Solange das Speichern von Ausgängen auf keiner der beiden Routen aktiviert ist, antwortet der Standard-Scope mit `403` und `error_type: not_enabled`. `scope=all` hängt nicht vom Speichern ab und antwortet mit demselben `403`, solange das Auflisten aller Anfragen nicht aktiviert ist. **Parameter**

cursor

RouterPageCursor

Undurchsichtiger Paginierungscursor.Typ: `RouterPageCursor` — Undurchsichtiger Cursor, zurückgegeben als `next_cursor`, 1–512 Zeichen

limit

integer

Anzahl der Anfragen, die pro Seite zurückgegeben werden, von 1 bis 100; 20, wenn nicht angegeben.1–100, Standard: 20

scope

string

Welche Anfragen aufgelistet werden.Standard: saved

**Antworten**

200

RouterQueueRequestList

OK: eine Seite mit den Anfragen des Aufrufers im gewählten `scope`, Neueste zuerst.Body: `RouterQueueRequestList` — Headers: `X-Comfy-Request-Id`

400

RouterErrorResponse

Ungültige Anfrage. Prüfen Sie den Fehlertyp und den Anfrage-Body.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterErrorResponse

Fehlende oder ungültige Anmeldedaten.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie auf `Retry-After`, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterErrorResponse

Ein Fehler auf Anfrageebene des Routers: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/models/{provider}/{model}`

**Lesen Sie den Katalogeintrag eines Partnermodells anhand der kanonischen Modell-ID.** Rufen Sie Details für ein Modell ab, ohne den gesamten Katalog aufzulisten. **Parameter**

provider

RouterProviderSegment

erforderlich

Anbieteranteil der kanonischen Modell-ID `{provider}/{model}`.Typ: `RouterProviderSegment`. Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Modellanteil der kanonischen Modell-ID `{provider}/{model}`.Typ: `RouterModelSegment`. Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

If-None-Match

string

Das `ETag`, das ein Aufrufer aus einer früheren `200`-Antwort besitzt.

**Antworten**

200

RouterModelDetail

OK: der Katalogeintrag des Modells.Inhalt: `RouterModelDetail`. Header: `X-Comfy-Request-Id`, `ETag`, `Cache-Control`

304

no body

Nicht geändert: Der Eintrag ist unverändert gegenüber dem `ETag`, das der Aufrufer in `If-None-Match` gesendet hat.Header: `X-Comfy-Request-Id`, `ETag`, `Cache-Control`

401

RouterErrorResponse

Fehlende oder ungültige Zugangsdaten.Inhalt: `RouterErrorResponse`. Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Inhalt: `RouterErrorResponse`. Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Inhalt: `RouterErrorResponse`. Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie `Retry-After` ab, bevor Sie die nächste Anfrage senden.Inhalt: `RouterErrorResponse`. Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Der Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Inhalt: `RouterErrorResponse`. Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/models/{provider}/{model}`

**Ein Partner-Modell synchron anhand der kanonischen Modell-ID ausführen.** Führen Sie ein Modell aus und erhalten Sie das fertige Ergebnis in derselben Antwort. **Parameter**

provider

RouterProviderSegment

erforderlich

Anbieteranteil der kanonischen Modell-ID `{provider}/{model}`.Typ: `RouterProviderSegment`: alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Modellanteil der kanonischen Modell-ID `{provider}/{model}`.Typ: `RouterModelSegment`: alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

Idempotency-Key

string

Vom Aufrufer generierter Schlüssel, der das Wiederholen eines logischen Aufrufs absichert.1–255 Zeichen

model_provider

string

Wählt einen alternativen Anbieter für dieses Modell anstelle des aktuellen Standardanbieters aus; die Alternativen sind `fal`, `wavespeed`, `runware` und `higgsfield`, und `GET /v2/models/{provider}/{model}` meldet, welche davon ein bestimmtes Modell unterstützt. Seine Ablehnungen werden in einer festen Reihenfolge geprüft, und die früheren antworten unabhängig davon, ob die späteren dies tun würden: Ein nicht erkannter Wert, der überhaupt kein registrierter Anbieter ist, wird mit `400` abgelehnt; dann wird ein alternativer Anbieter bei einer Anfrage, deren Body eine Multipart-Operation (eine Bearbeitung) auswählt, mit `409` abgelehnt, wobei `detail` mit „this request’s `image` selects the edit operation“ beginnt, aber nur, wenn der Translator dieses Anbieters für dieses Modell die Operation nicht bedienen kann: Ein Anbieterpfad, dessen Translator die Medien tatsächlich unterstützt, läuft normal weiter; dann wird jeder alternative Anbieter bei einer Anfrage, die BYOK-Zugangsdaten aufgelöst hat, mit `409` abgelehnt, wobei `detail` mit `this request resolved a BYOK credential` beginnt (siehe diese Antwort), unabhängig davon, ob dieser Anbieter dieses Modell bedient; dann das eigene Gate des genannten Anbieters, das mit `403` und `error_type: not_enabled` ablehnt, wenn dieser Anbieter für Sie nicht aktiviert ist, und mit `503` und `error_type: service_unavailable`, wenn das Gate nicht ausgewertet werden kann; und erst nach allen vier wird ein realer Anbieter ohne Anbieterpfad für dieses Modell mit `400` und `error_type: invalid_input` abgelehnt, die gleiche Antwort wie bei einem nicht erkannten Wert. `fallback_provider` ist bei einer Bring-your-own-Key-Anfrage, bei einer Anfrage, deren Body eine Multipart-Operation auswählt, und bei `strict_mode=true` wirkungslos, statt abgelehnt zu werden.

strict_mode

boolean

Nur zusammen mit `model_provider` von Bedeutung.Standard: False

fallback_provider

string

Steuert, ob Router diesen Aufruf beim anderen registrierten Anbieter des Modells wiederholt, wenn der erste Versuch aus einem Grund fehlschlägt, der Router oder dem versuchten Anbieter zuzurechnen ist. Fehlt der Parameter oder hat er einen anderen Wert als `false`, bleibt der Fallback aktiviert; `false` schaltet ihn aus. Eine erfolgreiche Fallback-Antwort enthält den Header `X-Comfy-Router-Fallback-Provider`. Bei einer Anfrage, die BYOK-Zugangsdaten aufgelöst hat, ist der Fallback nicht verfügbar, unabhängig davon, was dieser Parameter sagt: Der Versuch wird einfach nicht unternommen, und der erste Fehler erreicht Sie unverändert; der Parameter ist damit wirkungslos und wird nicht abgelehnt: Von hier geht kein `409` aus. Dasselbe gilt aus demselben Grund bei einer Anfrage, deren Body eine Multipart-Operation auswählt, und bei `strict_mode=true`: Beide binden den Aufruf an einen Anbieter, der nicht originalgetreu gegen einen anderen wiederholt werden kann, daher wird der Fallback einfach übersprungen, statt abgelehnt zu werden. Nur ein explizites `model_provider` wird mit diesem `409` abgelehnt, und anders als bei diesem bedingungslosen Überspringen gilt sein Multipart-`409` nur für einen Anbieterpfad, dessen Translator die Operation nicht bedienen kann.

reject_unknown_fields

boolean

Aktivieren Sie das Ablehnen eines Felds auf oberster Ebene des Anfrage-Bodys, das das Eingabeschema dieses Modells nicht deklariert, anstatt es zu akzeptieren; verschachtelte Felder werden nicht geprüft, und nichts wird bei einem Modell abgelehnt, dessen Schema nicht deklarierte Felder zulässt oder für das kein Schema verfasst wurde, oder bei einem in der Warteschlange befindlichen Submit, der mit `strict_mode=true` gesendet wird.Standard: False

persist_outputs

boolean

Bittet Comfy, die Ausgaben dieses Laufs im Hintergrund in den Assets Ihres Comfy Cloud Workspace zu speichern, sofern das Speichern bei synchronen Aufrufen aktiviert ist; andernfalls senden Sie stattdessen `persist_outputs=true` beim Absenden in die Warteschlange über `POST /v2/models/{provider}/{model}/requests`.Standard: False

**Anfragebody** `application/json`: `RouterModelInput` (erforderlich)The native JSON input of the partner model. Without `model_provider`, this body is the model’s own native schema, and the caller’s `strict_mode` changes nothing when the model’s own provider serves the call; when Comfy Router itself routes such a call to another provider, Router translates the body for that provider, and how `strict_mode` applies there is not part of this contract. With `model_provider` selecting an alternate provider and `strict_mode=false` (the default), the body is translated into that provider’s real schema before it is sent: any native field that cannot be expressed exactly is dropped and disclosed via the response’s `X-Comfy-Router-Dropped-Params` header, never silently. With `model_provider` selecting an alternate provider and `strict_mode=true`, no translation runs: the body must already be that alternate provider’s own real schema, not this model’s native one (see `strict_mode`), and is forwarded unchanged. The body’s own fields also select which operation Router runs on a model that supports more than one: for an editable image model, including an input image switches it from Text zu Bild to the Bild zu Bild (edit) operation, which may be metered on its own rate; for a Seedance video model, `content[].role` selects the operation (a first-frame image selects Bild zu Video, a reference image or clip selects Referenz zu Video). When the model’s own provider serves the call, Seedance billing follows the media kinds in `content`, not the roles: a request with any video input bills as Video zu Video, otherwise one with any image bills as Bild zu Video, otherwise Text zu Video, except that a final render from a `draft_task` item bills as the operation of the Draft it renders; some models charge the same rate for Text zu Video and Bild zu Video. With `model_provider` selecting an alternate provider, or when Comfy Router serves the call on another provider, each conditioned operation may be metered on that provider’s own rate. **Antworten**

200

RouterModelOutput

OK: Without `model_provider`, or with `model_provider` and `strict_mode=false` (the default; translated back into this model’s native contract when possible, falling back to the alternate provider’s own raw response on a translation failure, logged and never silent), the shape is this model’s own native output; with `strict_mode=true`, it is the alternate provider’s response returned unchanged. For a model whose partner answers a generation directly as bytes, the body is those bytes under the partner’s own `Content-Type` rather than `application/json`; branch on the response `Content-Type` and do not assume a JSON document.Body: `RouterModelOutput` or raw bytes (`*/*`) — Header: `X-Comfy-Request-Id`, `X-Content-Type-Options`, `X-Comfy-Router-Fallback-Provider`, `X-Comfy-Router-Provider`, `X-Comfy-Router-Dropped-Params`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Asset-Save-Status`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`, `X-Comfy-Credits-Used`, `Idempotent-Replayed`, `X-Committed-Spend-Limit`, `X-Committed-Spend-Current`, `X-Committed-Spend-Remaining`

202

RouterQueueSubmitResponse

Accepted: The run was handed to the queue instead of being run on this connection.Body: `RouterQueueSubmitResponse` — Header: `X-Comfy-Request-Id`, `Idempotent-Replayed`, `X-Comfy-Router-Dropped-Params`, `X-Comfy-Router-Provider`, `Preference-Applied`

400

RouterErrorResponse

Invalid request. Check the error type and request body.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Upstream-Status`, `X-Comfy-Upstream-Detail`, `X-Comfy-Refusal-Subject`, `X-Comfy-Refusal-Category`, `X-Comfy-Credits-Used`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`, `Idempotent-Replayed`

401

RouterErrorResponse

Missing or invalid credentials.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

402

RouterErrorResponse

Eine Ablehnung auf Anfrageebene von Router für einen synchronen Lauf.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

403

RouterErrorResponse

The request is not allowed for this caller or model.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

404

RouterErrorResponse

The model ID was not found.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

409

RouterErrorResponse

Inspect `X-Comfy-Error-Type`: `concurrency_limit_exceeded` means the original call is still running, so wait for `Retry-After` and reuse the same key; `invalid_input` requires a new key. Two `invalid_input` conflicts on this route are not about the key at all, and no new key clears either: `model_provider` naming an alternate provider is refused when the request body selects a multipart operation (an edit) that provider’s translator for this model cannot serve; this conflict’s `detail` begins with “this request’s `image` selects the edit operation”. And, checked after that, when the request has already resolved a bring-your-own-key credential for the provider in the path, it is likewise refused; this conflict’s `detail` begins with `this request resolved a BYOK credential`. Drop `model_provider`, or send the request without the BYOK credential and (for the multipart case) without the edit.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (when `concurrency_limit_exceeded`), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

413

RouterErrorResponse

Der Body der Anfrage ist zu groß.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

422

RouterValidationErrorResponse

Der Inhalt der Anfrage wurde gegen das Schema des Modells abgelehnt.Body: `RouterValidationErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Idempotent-Replayed`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

429

RouterErrorResponse

Prüfen Sie `X-Comfy-Error-Type`: `concurrency_limit_exceeded` bedeutet, die Anzahl gleichzeitiger Aufrufe zu verringern; `rate_limited` bedeutet, `Retry-After` abzuwarten. Bei einem Limit des Anbieters (`X-Comfy-Upstream-Status` ist `429`) ist dies die eigene Wartezeit des Anbieters und wird nur gesendet, wenn der Anbieter eine gesendet hat.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Committed-Spend-Limit`, `X-Committed-Spend-Current`, `X-Committed-Spend-Remaining`, `X-Model-Concurrency-Limit`, `X-Model-Concurrency-Current`, `X-Model-Concurrency-Remaining`, `Retry-After` (bei `rate_limited`), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

502

RouterErrorResponse

Verwenden Sie bei `no_output` (das Bildmodell hat kein Bild zurückgegeben) einen neuen `Idempotency-Key`, es sei denn, `detail` gibt an, dass ein erneuter Versuch mit demselben Schlüssel die Generierung erneut ausführt. Bei `provider_error` mit `Retry-After` verwenden Sie den ursprünglichen Schlüssel erneut, um die laufende Generierung abzurufen.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Upstream-Status`, `Retry-After` (wenn der Poll-Schritt die Generierung nicht aufgelöst hat), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (nur bei Kapazitätsablehnungen), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

504

RouterErrorResponse

Die Anfrage hat eine Frist überschritten. Prüfen Sie den Fehlertyp, bevor Sie es erneut versuchen.Body: `RouterErrorResponse`. Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Upstream-Status`, `Retry-After`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

### `POST /v2/models/{provider}/{model}/estimate`

**Bepreisen Sie einen Modellaufruf, bevor Sie ihn ausführen, ohne ihn auszuführen.** Gibt eine Vorabschätzung in US-Dollar zurück, was die Ausführung dieses Bodys auf diesem Modell kosten wird, bepreist zu Comfys Standardlistenpreis (ein Modell, das die von seinem Anbieter gemeldeten Kosten in Rechnung stellt, wird stattdessen anhand der veröffentlichten Preisliste des Anbieters geschätzt). Sie bildet keine vertraglichen oder kundenspezifischen Sätze ab: Ein Workspace mit ausgehandelten Preisen erhält den Listenpreis genannt und wird zu seinem Vertragssatz abgerechnet, und `source: exact` bedeutet dann exakt zum Listenpreis, nicht die Abbuchung dieses Workspace. Es ist eine Schätzung, nicht die endgültige Abbuchung: Maßgeblich ist die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsdaten Ihres Workspace. Der Body wird zuerst gegen das Eingabe-Schema des Modells validiert, so wie ein Standardlauf (ohne `strict_mode`, ohne `reject_unknown_fields`) ihn validiert; ein Body, der das Schema des Modells verfehlt, liefert hier dieselbe `422` wie beim Lauf. An einen Anbieter wird nichts gesendet und nichts abgerechnet. Die Antwort ist keine Preisbindung: Sie wird zu den Sätzen bepreist, die zum Zeitpunkt `pricing_as_of` gelten, und ein Lauf wird zu den Sätzen abgerechnet, die zum Zeitpunkt seiner Abrechnung gelten. Sind Schätzungen für ein Deployment deaktiviert, antwortet die Route mit `403` und `error_type: not_enabled`; ein Modell, das Router noch nicht ausführen kann, antwortet mit derselben `403` und dem eigenen `detail` der Lauf-Route, sodass Sie `detail` lesen müssen, um beide auseinanderzuhalten. Der Body wird so bepreist, wie Router ihn senden würde: übersetzt für das genannte `model_provider`-Segment und auf die Operation umgesetzt, auf der er läuft, in derselben Reihenfolge wie die `estimate` bei der `201` des in die Warteschlange gestellten Absendens. Diese `estimate` ist jedoch kein Vorabpreis: Sie kommt erst, nachdem der Lauf angenommen und in die Warteschlange gestellt wurde, und dieser Lauf wird abgerechnet, sofern er nicht vor dem Versand abgebrochen wird. **Parameter**

provider

RouterProviderSegment

erforderlich

Kleingeschriebenes Anbieter-Segment der kanonischen `{provider}/{model}`-Modell-ID: der Partner, dessen Modell ausgeführt wird.Typ: `RouterProviderSegment` — Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleingeschriebenes Modell-Segment der kanonischen `{provider}/{model}`-Modell-ID: das Modell, das innerhalb dieses Anbieters ausgeführt wird.Typ: `RouterModelSegment` — Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

model_provider

string

Wählt einen alternativen Anbieter, der dieses Modell bedient, statt seines aktuellen Standards.

**Request-Body** `application/json` — `RouterModelInput` (erforderlich) Die native JSON-Eingabe des Partner-Modells, identisch mit dem Body, den die synchrone Route für dieses Modell annimmt. Sie wird gegen das eigene Eingabe-Schema des Modells validiert, so wie ein Standardlauf es validiert (diese Route akzeptiert kein `strict_mode` und kein `reject_unknown_fields`), und ihre eigenen Felder (die Ausgabenzahl, die Operation, die ein Eingabebild auswählt) bestimmen, was bepreist wird. **Antworten**

200

RouterCostEstimate

Die Preisauskunft.Body: `RouterCostEstimate` — Header: `X-Comfy-Request-Id`

400

RouterErrorResponse

Ungültige Anfrage. Prüfen Sie den Fehlertyp und den Request-Body.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterErrorResponse

Fehlende oder ungültige Zugangsdaten.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Request-Body ist zu groß.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

422

RouterValidationErrorResponse

Der Body der Schätzung wurde gegen das Schema des Modells abgelehnt oder nannte ein anderes Modell als der Pfad.Body: `RouterValidationErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie auf `Retry-After`, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (nur bei Kapazitätsablehnungen), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

504

RouterErrorResponse

Die Anfrage hat eine Frist überschritten. Prüfen Sie den Fehlertyp, bevor Sie es erneut versuchen.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/models/{provider}/{model}/openapi.json`

**Die Eingabe- und Ausgabeschemata eines Partnermodells als OpenAPI-Dokument lesen.** Die Eingabe- und Ausgabeschemata eines Modells als eigenständiges OpenAPI-Dokument lesen. **Parameter**

provider

RouterProviderSegment

erforderlich

Anbieter-Teil der kanonischen `{provider}/{model}`-Modell-ID.Typ: `RouterProviderSegment` — Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Modell-Teil der kanonischen `{provider}/{model}`-Modell-ID.Typ: `RouterModelSegment` — Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

If-None-Match

string

Der `ETag`, den ein Aufrufer aus einer früheren `200`-Antwort hält.

**Antworten**

200

RouterModelInputSchemaDocument

OK - die Eingabe- und Ausgabeschemata des Modells als eigenständiges OpenAPI-Dokument.Body: `RouterModelInputSchemaDocument` — Header: `X-Comfy-Request-Id`, `ETag`, `Cache-Control`

304

no body

Not Modified - das Dokument ist unverändert seit dem `ETag`, das der Aufrufer in `If-None-Match` gesendet hat.Header: `X-Comfy-Request-Id`, `ETag`, `Cache-Control`

401

RouterErrorResponse

Fehlende oder ungültige Zugangsdaten.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterErrorResponse

Router konnte die Anfrage nicht abschließen.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie `Retry-After` ab, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Mit Backoff erneut versuchen.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/models/{provider}/{model}/requests`

**Reichen Sie einen Partner-Modelllauf in die Warteschlange ein und kehren Sie sofort zurück.** Der Warteschlangen-Zustellmodus von Comfy Router. Der Request-Body ist dieselbe partner-native JSON-Eingabe, die `POST /v2/models/{provider}/{model}` für dieses Modell akzeptiert: eine Body-Form, ein Schema pro Modell, zwei Zustellmodi. Diese Route hält die Verbindung jedoch nicht für das Ergebnis offen. Sie nimmt den Lauf an, antwortet mit `201` und einem Handle, und der Aufrufer holt das Ergebnis später über die drei unten beschriebenen Lese-Endpunkte ab. **Parameter**

provider

RouterProviderSegment

erforderlich

Kleingeschriebenes Anbieter-Segment der kanonischen Modell-ID `{provider}/{model}`: der Partner, dessen Modell ausgeführt wird.Typ: `RouterProviderSegment` — alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleingeschriebenes Modell-Segment der kanonischen Modell-ID `{provider}/{model}`: das Modell, das innerhalb dieses Anbieters ausgeführt wird.Typ: `RouterModelSegment` — alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

model_provider

string

Wählt einen alternativen Anbieter aus, der dieses Modell bedient, statt seines aktuellen Standardanbieters.

strict_mode

boolean

Nur zusammen mit `model_provider` von Bedeutung.Standard: False

Idempotency-Key

string

Vom Aufrufer erzeugter Schlüssel, der das Wiederholen eines logischen Aufrufs sicher macht.1–255 Zeichen

reject_unknown_fields

boolean

Aktivieren Sie diese Option, um ein Feld auf oberster Ebene des Request-Bodys abzulehnen, das das Eingabeschema dieses Modells nicht deklariert, statt es zu akzeptieren; verschachtelte Felder werden nicht geprüft, und nichts wird abgelehnt für ein Modell, dessen Schema nicht deklarierte Felder erlaubt oder das kein gepflegtes Schema hat, oder bei einem in die Warteschlange eingereihten Absenden mit `strict_mode=true`.Standard: False

persist_outputs

boolean

Bittet Comfy, die abgeschlossene Ausgabe dieser Anfrage in Ihrem Comfy Cloud Workspace zu speichern, wo sie wie jedes andere Workspace-Asset aufbewahrt wird, statt mit den Links des Ergebnisses zu verfallen.Standard: False

**Request-Body** `application/json` — `RouterModelInput` (erforderlich) Die native JSON-Eingabe des Partner-Modells, identisch mit dem Body, den die synchrone Route für dieses Modell akzeptiert; sie wählt den Vorgang aus und wird auf dieselbe Weise abgerechnet: Die Felder des Bodys selbst bestimmen, welchen Vorgang Router bei einem Modell ausführt, das mehr als einen unterstützt (ein Eingabebild schaltet ein bearbeitbares Bildmodell auf Bild zu Bild um, was zu einem eigenen Tarif abgerechnet werden kann; ein Seedance-Erstbild wählt Bild zu Video und ein Referenzbild oder ein Clip wählt Referenz zu Video). Wenn der eigene Anbieter des Modells den Aufruf bedient, rechnet eine Seedance-Anfrage nach den Medienarten in `content` ab, nicht nach den Rollen: Jede Video-Eingabe wird als Video zu Video abgerechnet, andernfalls jedes Bild als Bild zu Video, andernfalls als Text zu Video, mit der Ausnahme, dass ein finaler Render aus einem `draft_task`-Element als der Vorgang des Drafts abgerechnet wird, den er rendert, wobei einige Modelle für Text zu Video und Bild zu Video denselben Tarif verlangen; wenn `model_provider` einen alternativen Anbieter auswählt oder Comfy Router den Aufruf bei einem anderen Anbieter bedient, kann jeder konditionierte Vorgang zu diesem Anbieter eigenen Tarif abgerechnet werden. Derselbe Vertrag zur Anbieterauswahl gilt beim Dispatch: Ohne `model_provider` oder mit `model_provider` und `strict_mode=false` (der Standard) ist der Body das native Dokument des Modells und wird gegen das eigene Eingabeschema des Modells validiert, bevor der Lauf angenommen wird, sodass ein Body, den das Modell ablehnen würde, hier ein `422` ist und keine Anfrage in der Warteschlange, die Minuten später fehlschlägt; ein nicht-strikter Body eines alternativen Anbieters wird beim Dispatch zusätzlich in das tatsächliche Schema dieses Anbieters übersetzt. Mit `strict_mode=true` muss der Body bereits das eigene Schema des alternativen Anbieters sein und wird unverändert weitergeleitet: Die native Schema-Validierung wird übersprungen, genau wie auf der synchronen Route (siehe `model_provider` und `strict_mode`). **Antworten**

201

RouterQueueSubmitResponse

Erstellt: Der Lauf wurde in die Warteschlange aufgenommen.Body: `RouterQueueSubmitResponse` — Header: `X-Comfy-Request-Id`, `Idempotent-Replayed`, `X-Comfy-Router-Dropped-Params`

401

RouterErrorResponse

Fehlende oder ungültige Zugangsdaten.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

400

RouterErrorResponse

Ungültige Anfrage. Prüfen Sie den Fehlertyp und den Request-Body.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Request-Body ist zu groß.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

402

RouterErrorResponse

Ein Router-Fehler auf Anfrageebene: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ein Modell, dessen Partner eine Generierung direkt als Bytes beantwortet, kann noch nicht in die Warteschlange gestellt werden und wird mit `not_enabled` abgelehnt; führen Sie es stattdessen auf der synchronen Route aus.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

409

RouterErrorResponse

Prüfen Sie `X-Comfy-Error-Type`: `concurrency_limit_exceeded` bedeutet, dass der ursprüngliche Aufruf noch läuft; warten Sie daher `Retry-After` ab und verwenden Sie denselben Schlüssel erneut. `invalid_input` erfordert einen neuen Schlüssel. Zwei `invalid_input`-Konflikte auf dieser Route betreffen den Schlüssel überhaupt nicht, und kein neuer Schlüssel behebt einen davon: `model_provider` mit einem alternativen Anbieter wird abgelehnt, wenn der Request-Body eine Multipart-Operation (eine Bearbeitung) auswählt, die der Übersetzer dieses Anbieters für dieses Modell nicht bedienen kann; dessen `detail` beginnt mit „this request’s `image` selects the edit operation“. Und, danach geprüft, wenn die Anfrage bereits eine Bring-your-own-key-Anmeldedaten für den Anbieter im Pfad aufgelöst hat; dessen `detail` beginnt mit `this request resolved a BYOK credential`. Entfernen Sie `model_provider`, oder senden Sie die Anfrage ohne die BYOK-Anmeldedaten und (im Multipart-Fall) ohne die Bearbeitung.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (bei `concurrency_limit_exceeded`), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

422

RouterValidationErrorResponse

Der Inhalt der Anfrage wurde am Schema des Modells abgelehnt.Body: `RouterValidationErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Idempotent-Replayed`, `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

429

RouterErrorResponse

Prüfen Sie `X-Comfy-Error-Type`: `queue_backlog_full` bedeutet, dass Sie bereits so viele unvollendete Anfragen in der Warteschlange halten, wie Sie halten dürfen; senden Sie daher erneut ab, sobald eine davon abgeschlossen ist. `rate_limited` bedeutet, dass Sie die in `Retry-After` angegebene Anzahl Sekunden abwarten müssen.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (bei `rate_limited`)

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (nur bei Kapazitätsablehnungen), `X-Comfy-Router-Request-Id`, `X-Comfy-Router-Completion-Outcome`, `X-Comfy-Router-Charge-State`, `X-Comfy-Router-Retry-Submit`, `X-Comfy-Router-Retry-Same-Key-Billable`, `X-Comfy-Router-Retry-New-Key-Billable`

504

RouterErrorResponse

Die Anfrage hat eine Frist überschritten. Prüfen Sie den Fehlertyp, bevor Sie es erneut versuchen.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/models/{provider}/{model}/requests/{request_id}`

**Das Ergebnis einer abgesendeten Anfrage abrufen.** Der Abruf-Endpunkt. Bei einer erfolgreich abgeschlossenen Anfrage liefert er die eigene native Ausgabe des Partnermodells zurück, Byte für Byte das, was die synchrone Route in ihrer `200` für dasselbe Modell und dieselbe Eingabe liefert. So erzeugen beide Bereitstellungsmodi eine Ergebnisform, und ein Aufrufer kann zwischen ihnen wechseln, ohne einen zweiten Parser zu benötigen. Bei einer mit `persist_outputs: true` angenommenen Anfrage enthält diese `200` aus demselben Grund kein Router-Feld zur Speicherung der Ausgabe: Der Body wird nie erneut in eine Hülle verpackt, nicht einmal, um das Ergebnis der Speicherung zu melden. Lesen Sie das Ergebnis der Speicherung aus `X-Comfy-Asset-Save-Status`/`X-Comfy-Asset-Outputs`/`X-Comfy-Assets` in derselben `200` oder aus `asset_save_status`/`asset_outputs`/`assets` in der Statusabfrage, die diese Werte im eigenen Body mitführt und auch dann noch lesbar bleibt, wenn diese Route auf eine abgeschlossene Anfrage mit `410 result_expired` antwortet. **Parameter**

provider

RouterProviderSegment

erforderlich

Kleingeschriebenes Anbieter-Segment der kanonischen Modell-ID `{provider}/{model}`: der Partner, dessen Modell ausgeführt wird.Typ: `RouterProviderSegment` — Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleingeschriebenes Modell-Segment der kanonischen Modell-ID `{provider}/{model}`: das Modell, das innerhalb dieses Anbieters ausgeführt werden soll.Typ: `RouterModelSegment` — Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

request_id

RouterQueueRequestId

erforderlich

Die anzusprechende Anfrage in der Warteschlange: die `request_id`, die das Absenden im Body zurückgegeben hat.Typ: `RouterQueueRequestId` — `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

**Antworten**

200

RouterModelOutput

OK: das für eine Anfrage gespeicherte Ergebnis, sofern eine Anfrage eines erzeugt hat, also eine erfolgreich abgeschlossene Anfrage oder eine terminale Anfrage, die sowohl eine erfasste Abbuchung als auch ein gespeichertes Ergebnis mitführt. Es wird unverändert unter dem eigenen Medientyp des Partners zurückgegeben, genau so, wie die synchrone Route ihre `200` zurückgibt, und unter demselben Vertrag zur Anbieterauswahl, den das Absenden akzeptiert hat: ohne `model_provider` oder mit `model_provider` und `strict_mode=false` (die Standardeinstellung, wenn möglich in den nativen Vertrag dieses Modells zurückübersetzt, bei einem Übersetzungsfehler mit Rückfall auf die eigene Rohantwort des alternativen Anbieters: protokolliert, niemals stillschweigend) ist die Form die eigene native Ausgabe dieses Modells; mit `strict_mode=true` ist es die unveränderte Antwort des alternativen Anbieters. Bei einem Modell, dessen Partner eine Generierung direkt als Bytes beantwortet, besteht der Body aus diesen Bytes unter dem eigenen `Content-Type` des Partners und nicht unter `application/json`; verzweigen Sie anhand des Antwort-`Content-Type` und gehen Sie nicht von einem JSON-Dokument aus.Body: `RouterModelOutput` oder Rohbytes (`*/*`) — Header: `X-Comfy-Request-Id`, `X-Content-Type-Options`, `X-Comfy-Credits-Used`, `X-Comfy-Asset-Save-Status`, `X-Comfy-Asset-Outputs`, `X-Comfy-Assets`

202

RouterQueueStatusResponse

Angenommen: die Anfrage ist noch nicht abgeschlossen.Body: `RouterQueueStatusResponse` — Header: `X-Comfy-Request-Id`, `Retry-After`

401

RouterErrorResponse

Fehlende oder ungültige Zugangsdaten.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

410

RouterErrorResponse

Ein Fehler auf Anfrageebene des Routers: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie `Retry-After` ab, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After` (nur bei Ablehnungen wegen Auslastung beim Lesen)

409

RouterErrorResponse

Die Anfrage befindet sich in einem Zustand, der mit dem Vorgang in Konflikt steht. Prüfen Sie den Fehlertyp.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

504

RouterErrorResponse

Die Anfrage hat ein Zeitlimit überschritten. Prüfen Sie den Fehlertyp, bevor Sie es erneut versuchen.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterErrorResponse

Ein Fehler auf Anfrageebene des Routers oder der gespeicherte terminale Fehler einer in der Warteschlange befindlichen Anfrage.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `X-Comfy-Refusal-Subject`, `X-Comfy-Refusal-Category`

### `PUT /v2/models/{provider}/{model}/requests/{request_id}/cancel`

**Die Stornierung einer einzelnen übermittelten Anfrage anfordern.** Fordert Comfy auf, eine übermittelte Anfrage zu stoppen. Eine `202 CANCELLATION_REQUESTED` bestätigt die Aufforderung. Fragen Sie den Anfragestatus ab, um zu erfahren, ob sie gestoppt wurde. **Parameter**

provider

RouterProviderSegment

erforderlich

Kleingeschriebenes Anbieter-Segment der kanonischen Modell-ID `{provider}/{model}`: der Partner, dessen Modell ausgeführt wird.Typ: `RouterProviderSegment` \- Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleingeschriebenes Modell-Segment der kanonischen Modell-ID `{provider}/{model}`: das Modell, das innerhalb dieses Anbieters ausgeführt wird.Typ: `RouterModelSegment` \- Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

request_id

RouterQueueRequestId

erforderlich

Die Anfrage in der Warteschlange, die adressiert werden soll: die `request_id`, die bei der Übermittlung im Body zurückgegeben wurde.Typ: `RouterQueueRequestId` \- `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

**Antworten**

202

RouterQueueCancelResponse

Akzeptiert: `CANCELLATION_REQUESTED`.Body: `RouterQueueCancelResponse` \- Header: `X-Comfy-Request-Id`

409

RouterQueueCancelResponse

Konflikt.Body: `RouterQueueCancelResponse` \- Header: `X-Comfy-Request-Id`

422

RouterQueueCancelInFlightResponse

`IN_FLIGHT`.Body: `RouterQueueCancelInFlightResponse` \- Header: `X-Comfy-Request-Id`

400

RouterErrorResponse

Ungültige Anfrage. Prüfen Sie den Fehlertyp und den Anfrage-Body.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterErrorResponse

Fehlende oder ungültige Zugangsdaten.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie auf `Retry-After`, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Der Router ist vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterErrorResponse

Ein Fehler auf Anfrageebene des Routers: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/models/{provider}/{model}/requests/{request_id}/recovery`

**Finden Sie, wo das Ergebnis einer abgeschlossenen Anfrage jetzt abgerufen werden kann.** Teilt Ihnen mit, ob das Ergebnis einer bereits übermittelten Anfrage noch abgerufen werden kann, und wo. Der Endpunkt liest nur: Er führt das Modell nie erneut aus, stellt Ihnen niemals etwas in Rechnung und startet nie etwas neu. `recovery` ist die Antwort, `result` verweist auf das gespeicherte Ergebnis, solange es abgeholt werden kann, und `assets` listet die Ausgänge auf, die in Ihrem Workspace gespeichert wurden und nach dem Verschwinden des gespeicherten Ergebnisses verfügbar bleiben. **Parameter**

provider

RouterProviderSegment

erforderlich

Kleines Anbieter-Segment der kanonischen Modell-ID `{provider}/{model}`: der Partner, dessen Modell ausgeführt wird.Type: `RouterProviderSegment` — Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleines Modell-Segment der kanonischen Modell-ID `{provider}/{model}`: das Modell, das innerhalb dieses Anbieters ausgeführt wird.Type: `RouterModelSegment` — Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

request_id

RouterQueueRequestId

erforderlich

Die anzusprechende Anfrage in der Warteschlange: die `request_id`, die die Übermittlung in ihrem Body zurückgegeben hat.Type: `RouterQueueRequestId` — `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

**Antworten**

200

RouterQueueRecoveryResponse

OK: Was jetzt für die Anfrage wiederhergestellt werden kann.Body: `RouterQueueRecoveryResponse` — Headers: `X-Comfy-Request-Id`

401

RouterErrorResponse

Fehlende oder ungültige Anmeldedaten.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie auf `Retry-After`, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Mit Backoff erneut versuchen.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/models/{provider}/{model}/requests/{request_id}/status`

**Lesen Sie den Warteschlangenstatus einer übermittelten Anfrage.** Der Poll-Endpunkt. Er antwortet mit dem aktuellen Zustand der Anfrage und niemals mit dem Ergebnis, sodass ein Client eine lange Generierung beobachten kann, ohne bei jeder Abfrage die Ausgabe zu übertragen. Das Ergebnis wird einmal abgerufen, und zwar über den unten beschriebenen Lesezugriff, sobald dieser `COMPLETED` meldet. **Parameter**

provider

RouterProviderSegment

erforderlich

Kleingeschriebenes Anbieter-Segment der kanonischen Modell-ID `{provider}/{model}`: der Partner, dessen Modell ausgeführt wird.Typ: `RouterProviderSegment`, alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleingeschriebenes Modell-Segment der kanonischen Modell-ID `{provider}/{model}`: das Modell, das innerhalb dieses Anbieters ausgeführt wird.Typ: `RouterModelSegment`, alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

request_id

RouterQueueRequestId

erforderlich

Die anzusprechende Anfrage in der Warteschlange: die `request_id`, die die Übermittlung im Body zurückgegeben hat.Typ: `RouterQueueRequestId`, `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

**Antworten**

200

RouterQueueStatusResponse

OK: der aktuelle Warteschlangenstatus der Anfrage.Body: `RouterQueueStatusResponse`, Header: `X-Comfy-Request-Id`, `Retry-After`, `X-Comfy-Credits-Used`, `X-Comfy-Estimated-Duration-Seconds`, `X-Comfy-Estimated-Duration-P90-Seconds`, `X-Comfy-Estimate-Source`

401

RouterErrorResponse

Fehlende oder ungültige Anmeldedaten.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterErrorResponse

Die Modell-ID wurde nicht gefunden.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

410

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterErrorResponse

`rate_limited`: Das Anfragekontingent pro Aufrufer ist aufgebraucht. Warten Sie auf `Retry-After`, bevor Sie die nächste Anfrage senden.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`, `Retry-After`

503

RouterErrorResponse

Router ist vorübergehend nicht verfügbar. Erneut mit Backoff versuchen.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse`, Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/native/kling/image-to-video/kling-4.0`

**Senden Sie eine Kling 4.0 Aufgabe für Bild zu Video in Klings nativer Form ab.** Optionale anbieternative Alternative zu `/v2/models/kling/kling-4.0`: Der Body ist Klings eigene Anfrage für Bild zu Video, und die Antwort hat Klings eigene Aufgaben-Antwortform. Fragen Sie den Status der Aufgabe über `GET /v2/native/kling/tasks` ab. Zulassung, Limits und Abrechnung sind dieselben wie beim Absenden für Text zu Video, zu Klings 4.0 Router Listenpreis. `callback_url` und `external_task_id` werden niemals an Kling weitergeleitet, fragen Sie den Status daher über die Aufgaben-ID ab, die das Absenden zurückgibt (`data.id`). Nur Bodies vom Typ `application/json` werden akzeptiert. Dieser Pass-through ist pro Workspace aktiviert; ist er nicht aktiviert, antwortet die Route mit `404`. **Request-Body** `application/json` – Objekt (erforderlich) Klins native Anfrage für Kling 4.0 Bild zu Video. **Antworten**

200

object

OK – die Antwort zur Aufgabenerstellung, in Klings eigener Form.Header: `X-Comfy-Request-Id`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Fehlende oder ungültige Zugangsdaten. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Die Operation wird nicht angeboten, der Pass-through ist für diesen Workspace nicht aktiviert, oder die abgefragte Aufgabe wurde nicht von diesem Konto abgesendet. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Request-Body ist zu groß.Body: `RouterErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

415

RouterErrorResponse

Ein Fehler auf Anfrageebene des Routers: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Limit des Aufrufers oder Klings eigenes Rate-Limit. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Erneut mit Backoff versuchen. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` – Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/native/kling/image-to-video/kling-4.0-flash`

**Senden Sie eine Kling 4.0 Flash Bild-zu-Video-Aufgabe in Klings nativer Form ab.** Optionale anbieternative Alternative zu `/v2/models/kling/kling-4.0-flash`: Der Body ist Klings eigene Bild-zu-Video-Anfrage, und die Antwort hat Klings eigene Antwortform für Aufgaben. Fragen Sie die Aufgabe über `GET /v2/native/kling/tasks` ab. Zulassung, Limits und Abrechnung sind dieselben wie beim Absenden von Text zu Video, zum Listenpreis des Kling 4.0 Flash Routers. `callback_url` und `external_task_id` werden nie an Kling weitergeleitet; fragen Sie daher über die Aufgaben-ID ab, die das Absenden zurückgibt (`data.id`). Es werden nur Bodies mit `application/json` akzeptiert. Diese Durchreichung wird pro Workspace aktiviert; wo sie nicht aktiviert ist, antwortet die Route mit `404`. **Anfrage-Body** `application/json` \- Objekt (erforderlich) Klings native Bild-zu-Video-Anfrage für Kling 4.0 Flash. **Antworten**

200

object

OK: die Antwort zur Aufgabenerstellung in Klings eigener Form.Header: `X-Comfy-Request-Id`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Anmeldedaten fehlen oder sind ungültig. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Der Vorgang wird nicht bereitgestellt, die Durchreichung ist für diesen Workspace nicht aktiviert, oder die abgefragte Aufgabe wurde nicht von diesem Konto abgesendet. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Anfrage-Body ist zu groß.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

415

RouterErrorResponse

Ein Fehler auf Anfrageebene des Routers: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Aufrufer-Limit oder Klings eigenes Rate-Limit. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Versuchen Sie es mit Backoff erneut. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` wurde die Anfrage von einer gemeinsamen Gateway-Prüfung abgelehnt oder von Kling beantwortet; der Body hat dann die generische Gateway-Form oder ist Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` \- Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/native/kling/omni-video/kling-4.0`

**Senden Sie eine Kling 4.0 Omni-Video-Aufgabe in Klings nativer Form ab.** Optionale Alternative in der nativen Form des Anbieters zu `/v2/models/kling/kling-4.0`: Der Body ist Klings eigene Omni-Video-Anfrage, und die Antwort hat Klings eigene Aufgaben-Antwortform. Fragen Sie die Aufgabe über `GET /v2/native/kling/tasks` ab. Zulassung, Limits und Abrechnung entsprechen dem Text-zu-Video-Absenden zum Listenpreis des Kling 4.0 Router. `callback_url` und `external_task_id` werden niemals an Kling weitergeleitet, daher fragen Sie über die Aufgaben-ID ab, die das Absenden zurückgibt (`data.id`). Nur Bodies vom Typ `application/json` werden akzeptiert. Dieser Pass-through wird pro Workspace aktiviert; wo er nicht aktiviert ist, antwortet die Route mit `404`. **Anfrage-Body** `application/json` — Objekt (erforderlich) Klings native Kling 4.0 Omni-Video-Anfrage. **Antworten**

200

object

OK - die Antwort auf die Aufgabenerstellung, in Klings eigener Form.Header: `X-Comfy-Request-Id`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Fehlende oder ungültige Zugangsdaten. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Die Operation wird nicht bereitgestellt, der Pass-through ist für diesen Workspace nicht aktiviert, oder die abgefragte Aufgabe wurde nicht von diesem Konto gesendet. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Anfrage-Body ist zu groß.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

415

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene - die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Aufruferlimit oder Klings eigenes Rate-Limit. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Erneut mit Backoff versuchen. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body ist dann die allgemeine Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/native/kling/omni-video/kling-4.0-flash`

**Eine Kling 4.0 Flash Omni-Video-Aufgabe in Klings nativer Form absenden.** Optionale anbieternative Alternative zu `/v2/models/kling/kling-4.0-flash`: Der Body ist Klings eigener Omni-Video-Request und die Antwort entspricht Klings eigener Form der Aufgabenantwort. Fragen Sie die Aufgabe über `GET /v2/native/kling/tasks` ab. Zulassung, Limits und Abrechnung entsprechen denen des Text-zu-Video-Absendens, zum Listenpreis des Kling 4.0 Flash Router. `callback_url` und `external_task_id` werden niemals an Kling weitergeleitet, daher fragen Sie anhand der Aufgaben-ID ab, die das Absenden zurückgibt (`data.id`). Es werden nur `application/json`-Bodies akzeptiert. Diese Durchleitung ist pro Workspace aktiviert; wo sie nicht aktiviert ist, antwortet die Route mit `404`. **Anfrage-Body** `application/json` — Objekt (erforderlich) Klins nativer Kling 4.0 Flash Omni-Video-Request. **Antworten**

200

object

OK: die Antwort auf die Aufgabenerstellung, in Klings eigener Form.Headers: `X-Comfy-Request-Id`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Fehlende oder ungültige Zugangsdaten. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Der Vorgang wird nicht bereitgestellt, die Durchleitung ist für diesen Workspace nicht aktiviert oder die abgefragte Aufgabe wurde nicht von diesem Konto übermittelt. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Anfrage-Body ist zu groß.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

415

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Limit des Aufrufers oder Klings eigenes Ratenlimit. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Erneut mit Backoff versuchen. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `GET /v2/native/kling/tasks`

**Fragen Sie Kling-Aufgaben ab, die über den nativen Pass-through übermittelt wurden.** Die Route fragt Aufgaben ab, die über `/v2/native/kling/...` übermittelt wurden, und antwortet in Klings eigener Form der Abfrageantwort. Übergeben Sie die Aufgaben-IDs, die die Übermittlungen zurückgegeben haben (`data.id`), in `task_ids`; eine Aufgabe kann nur von dem Konto abgefragt werden, das sie übermittelt hat, und nur hier. `external_task_ids` wird abgelehnt, weil `external_task_id` beim Absenden nie weitergeleitet wird. Wenn die Abfrage eine Aufgabe als abgeschlossen zurückgibt, enthält `X-Comfy-Credits-Used` die Credits, die Comfy dafür zum Router-Listenpreis des übermittelten Modells berechnet: eine Aufgabe für Kling 4.0 zum Router-Listenpreis von Kling 4.0 und eine Aufgabe für Kling 4.0 Flash zum Router-Listenpreis von Kling 4.0 Flash. Er fehlt immer dann, wenn keine Kosten gemeldet werden (etwa bei einer nicht abgeschlossenen Aufgabe), und „fehlt“ bedeutet „nicht gemeldet“, nicht „kostenlos“. Die eigenen `billing`-Details von Kling (die Kosten von Kling, nicht der Preis von Comfy) werden nie zurückgegeben. Eine abgeschlossene Abfrage einer Aufgabe für Kling 4.0 oder Kling 4.0 Flash, die den Header trägt, enthält außerdem einen Eintrag im `billing`-Array der abgeschlossenen Aufgabe (`data[0].billing`): `{"charge_type": "cash", "cash_type": "balance", "currency": "USD", "list_price": "<n.nn>", "comfy_credits": "<n.nn>"}`. `comfy_credits` ist derselbe Wert wie `X-Comfy-Credits-Used` in dieser Antwort und wird mit zwei Dezimalstellen angegeben. `list_price` ist der Gesamtbetrag der Aufgabe zum veröffentlichten Tarif von Kling in USD, nur zur Anzeige; er ist `""`, wenn dieser Gesamtbetrag nicht allein aus der Anfrage berechnet werden kann. Es gibt kein `amount` und kein `package_type`. Der Eintrag wird weggelassen, wenn der Credits-Wert nicht verfügbar ist. `X-Comfy-Credits-Used` bleibt die maßgebliche Quelle für die Abbuchung. Eine Abfrage ohne den Header hat kein `billing`-Array. Dieser Pass-through wird pro Workspace aktiviert; wo er nicht aktiviert ist, antwortet die Route mit `404`. **Parameter**

task_ids

string

erforderlich

Aufgaben-IDs (`data.id`), die von der nativen Übermittlung zurückgegeben wurden, durch „,“ getrennt.

**Antworten**

200

object

OK: die Antwort auf die Aufgabenabfrage in Klings eigener Form.Headers: `X-Comfy-Request-Id`, `X-Comfy-Credits-Used`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Fehlende oder ungültige Zugangsdaten. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Der Vorgang wird nicht angeboten, der Pass-through ist für diesen Workspace nicht aktiviert, oder die abgefragte Aufgabe wurde nicht von diesem Konto übermittelt. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Aufruferlimit oder Klings eigenes Rate-Limit. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Erneut mit Backoff versuchen. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` hat entweder eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Headers: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/native/kling/text-to-video/kling-4.0`

**Senden Sie eine Kling 4.0 Text-zu-Video-Aufgabe in Klings nativer Form ab.** Optionale anbieternative Alternative zu `/v2/models/kling/kling-4.0`: Der Body ist Klings eigener Text-zu-Video-Request und die Antwort hat Klings eigene Aufgaben-Antwortform. Fragen Sie die Aufgabe über `GET /v2/native/kling/tasks` ab. Der Aufruf wird authentifiziert, gegen dieselben Aufrufer-Limits und Parallelitäts-Slots zugelassen und wie ein Router-Aufruf an dasselbe Modell zum Router-Listenpreis von Kling 4.0 abgerechnet. `callback_url` und `external_task_id` werden niemals an Kling weitergeleitet, sodass niemals ein Callback gesendet wird: Fragen Sie über die Aufgaben-ID ab, die das Absenden zurückgibt (`data.id`). Nur Bodies mit `application/json` werden akzeptiert. Dieses Pass-through wird pro Workspace aktiviert; wo es nicht aktiviert ist, antwortet die Route mit `404`. **Request-Body** `application/json` — Objekt (erforderlich) Der native Kling-4.0-Text-zu-Video-Request von Kling. **Antworten**

200

object

OK: die Antwort zur Aufgabenerstellung in Klings eigener Form.Header: `X-Comfy-Request-Id`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Fehlende oder ungültige Anmeldedaten. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Der Vorgang wird nicht bedient, das Pass-through ist für diesen Workspace nicht aktiviert oder die abgefragte Aufgabe wurde nicht von diesem Konto eingereicht. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Request-Body ist zu groß.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

415

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene: Die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Aufrufer-Limit oder Klings eigenes Rate-Limit. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Mit Backoff erneut versuchen. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet; der Body entspricht dann der generischen Gateway-Form oder Klings eigenem Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

### `POST /v2/native/kling/text-to-video/kling-4.0-flash`

**Reichen Sie eine Kling 4.0 Flash Text-zu-Video-Aufgabe in Klings nativer Form ein.** Optionale anbieternative Alternative zu `/v2/models/kling/kling-4.0-flash`: Der Body ist Klings eigene Text-zu-Video-Anfrage und die Antwort hat Klings eigene Aufgaben-Antwortform. Fragen Sie die Aufgabe über `GET /v2/native/kling/tasks` ab. Der Aufruf ist authentifiziert, wird gegen dieselben Aufruferlimits und Parallelitäts-Slots zugelassen und wie ein Router-Aufruf an dasselbe Modell abgerechnet, zum Router-Listenpreis von Kling 4.0 Flash. `callback_url` und `external_task_id` werden nie an Kling weitergeleitet, daher wird nie ein Callback gesendet: Fragen Sie über die Aufgaben-ID ab, die das Absenden zurückgibt (`data.id`). Nur Bodies vom Typ `application/json` werden akzeptiert. Dieser Pass-through ist pro Workspace aktiviert; wo er nicht aktiviert ist, antwortet die Route mit `404`. **Anfragetext** `application/json` — Objekt (erforderlich) Klungs native Kling 4.0 Flash Text-zu-Video-Anfrage. **Antworten**

200

object

OK - die Antwort zur Aufgabenerstellung, in Klings eigener Form.Header: `X-Comfy-Request-Id`

400

RouterNativeErrorResponse

Ungültige Anfrage. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

401

RouterNativeErrorResponse

Fehlende oder ungültige Zugangsdaten. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

403

RouterNativeErrorResponse

Die Anfrage ist für diesen Aufrufer oder dieses Modell nicht zulässig. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

404

RouterNativeErrorResponse

Die Operation wird nicht angeboten, der Pass-through ist für diesen Workspace nicht aktiviert, oder die abgefragte Aufgabe wurde nicht von diesem Konto abgesendet. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

413

RouterErrorResponse

Der Anfrage-Body ist zu groß.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

415

RouterErrorResponse

Ein Fehler auf Router-Anfrageebene - die Anfrage hat das Modell nie erreicht oder ist aus einem Grund fehlgeschlagen, den das Modell selbst nicht gemeldet hat.Body: `RouterErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

429

RouterNativeErrorResponse

Zu viele Anfragen: ein Aufruferlimit oder Klings eigenes Rate-Limit. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

500

RouterNativeErrorResponse

Die Anfrage konnte nicht abgeschlossen werden. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

503

RouterNativeErrorResponse

Vorübergehend nicht verfügbar. Erneut mit Backoff versuchen. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

default

RouterNativeErrorResponse

Ein Fehler. Ohne `X-Comfy-Error-Type` hat eine gemeinsame Gateway-Prüfung die Anfrage abgelehnt oder Kling hat sie beantwortet, und der Body ist die generische Gateway-Form oder Klings eigener Fehler-Body.Body: `RouterNativeErrorResponse` — Header: `X-Comfy-Error-Type`, `X-Comfy-Request-Id`

Die Beschreibungen hier sind kurz. Nutzen Sie [Die Comfy Router API verwenden](https://docs.comfy.org/de/development/comfy-router/api) für Modellauswahl, Validierung, Wiederholungsversuche und Abrechnung sowie [Header](https://docs.comfy.org/de/development/comfy-router/headers) für das Header-Verhalten.

## Fehlerkategorien

Maschinenlesbare Router-Fehlerkategorie, die auch im Header `X-Comfy-Error-Type` gesendet wird.

### Kategorien auf Anfrageebene

Wird ausgelöst, wenn Router eine Anfrage angenommen hat und sie dann nicht abschließen konnte.

`error_type`| Bedeutung  
---|---  
`invalid_input`| Die Anfrage wurde abgelehnt, bevor sie das Modell erreichte: ein fehlerhafter Body, ein fehlerhafter oder abgelaufener Paginierungscursor, eine Eingabe, die das eigene Schema des Modells nicht akzeptiert, oder ein `Idempotency-Key`, der für diese Anfrage nicht verwendet werden kann (bereits für eine andere Anfrage verwendet: die Methode, der Pfad und die Query oder der Body unterscheiden sich; oder bereits durch einen Aufruf verbraucht, dessen Antwort nicht erneut ausgeliefert werden kann).  
`content_policy_violation`| Der Anbieter hat die Anfrage aus Gründen der Inhaltsrichtlinie abgelehnt.  
`provider_error`| Der Partneranbieter hat einen eigenen Fehler gemeldet oder eine Antwort zurückgegeben, die Router nicht als Ergebnis interpretieren konnte.  
`provider_timeout`| Der Partneranbieter hat nicht innerhalb seiner Frist geantwortet.  
`insufficient_credits`| Der aufrufende Workspace verfügt nicht über genügend Credits, um das Modell auszuführen.  
`budget_exceeded`| Ein hartes Ausgabenlimit wurde erreicht.  
`model_not_found`| Die ID `{provider}/{model}` bezeichnet kein Modell, das Router ausführen kann: einen unbekannten Anbieter, eine nicht eingetragene ID, eine ID, die der Katalog nach ihrem Sunset-Datum ausgemustert hat, oder eine katalogisierte ID, die der Anbieter derzeit nicht für Comfy anbietet.  
`byok_credential_rejected`| Der Anbieter hat den für diesen Aufruf bereitgestellten Schlüssel abgelehnt.  
`no_output`| Das Modell hat seinen Lauf abgeschlossen, ohne das angeforderte Bild zu erzeugen, und nannte dafür keine Inhaltsrichtlinie; die Anfrage ist daher wiederholbar, und `detail` gibt an, ob ein erneuter Versuch mit demselben `Idempotency-Key` sie erneut ausführt.  
`persist_outputs_forbidden`| Eine Anfrage verlangte `persist_outputs=true` von einem Workspace, in dem Zero Data Retention aktiviert ist.  
`persist_outputs_save_failed`| Ein synchroner Lauf, der mit `persist_outputs=true` gesendet wurde, war erfolgreich, aber das Speichern seiner Ausgänge im Workspace wurde nicht abgeschlossen.  
  
### Kategorien auf Transportebene

Wird von Router selbst ausgelöst, vor oder während des Aufrufs des Modells.

`error_type`| Bedeutung  
---|---  
`budget_check_unavailable`| Ein hartes Ausgabenlimit konnte nicht geprüft werden.  
`unauthorized`| Die Anfrage enthielt keine verwendbaren Anmeldedaten.  
`forbidden`| Die Anmeldedaten sind gültig, berechtigen aber nicht zu diesem Modell oder dieser Operation.  
`concurrency_limit_exceeded`| Der Workspace hat bereits so viele laufende Aufrufe, wie er zulassen darf; versuchen Sie es erneut, sobald einer davon abgeschlossen ist.  
`client_disconnected`| Der Aufrufer hat die Verbindung geschlossen, bevor Router ein Ergebnis zurückgeben konnte.  
`internal_error`| Router selbst ist fehlgeschlagen.  
`deadline_exceeded`| Comfy hielt die Verbindung nur bis zu seiner eigenen konfigurierten Grenze und beendete sie, bevor eine Antwort eintraf.  
`not_enabled`| Comfy Router ist für diesen Aufrufer noch nicht aktiviert.  
`service_unavailable`| Ein Dienst, von dem Comfy Router abhängt, ist vorübergehend nicht verfügbar, und den Aufrufer trifft keine Schuld.  
`rate_limited`| Der Aufrufer hat ein über ein Fenster gemessenes Kontingent ausgeschöpft und muss warten, bis dieses Fenster abgelaufen ist, oder der Modellanbieter hat den Aufruf gedrosselt, bevor eine Generierung begann.  
`cancelled`| Eine Anfrage in der Warteschlange wurde zurückgezogen (über die Route zum Abbrechen oder durch einen Operator), bevor sie ein Ergebnis erzeugte; sie ist endgültig und für sich genommen keine Aussage über die Abbuchung.  
`queue_timeout`| Eine Anfrage in der Warteschlange hat ihr Zeitlimit überschritten, ohne jemals zugelassen zu werden.  
`request_not_found`| Die `request_id` bezeichnet keine Anfrage des Aufrufers unter diesem Modell.  
`queue_backlog_full`| Der Aufrufer hat bereits zu viele Anfragen in der Warteschlange, die auf ihre Ausführung warten, daher wurde dieses Absenden abgelehnt.  
`result_expired`| Die Anfrage existierte und ist abgeschlossen, aber ihr Ergebnis wird nicht mehr gespeichert, daher hat der Abruf nichts zurückzugeben.  
  
## Antwort-Header

Cache-Control

string

Frische-Direktiven für eine Katalogseite oder einen Katalogeintrag.Gesendet bei: `200`, `304`

Cache-Control

string

Frische-Direktiven für das ausgelieferte Schema-Dokument.Gesendet bei: `200`, `304`

ETag

string

Starker Entity-Tag über die Bytes des ausgelieferten Bodys, für `GET /v2/models` und `GET /v2/models/{provider}/{model}`.Gesendet bei: `200`, `304`

ETag

string

Starker Entity-Tag über die Bytes des ausgelieferten Dokuments, für `GET /v2/models/{provider}/{model}/openapi.json`.Gesendet bei: `200`, `304`

Idempotent-Replayed

boolean

Vorhanden und `true`, wenn diese Antwort aus der Aufzeichnung zu einem `Idempotency-Key` stammt, statt durch erneutes Ausführen des Modells erzeugt zu werden.

Retry-After

integer

Sekunden, die gewartet werden muss, bevor dieselbe Anfrage unverändert erneut gesendet wird.Gesendet bei: `503`

Retry-After

integer

Sekunden, die gewartet werden muss, bevor diese Anfrage in der Warteschlange erneut abgefragt wird.Gesendet bei: `200`, `202`

Retry-After

integer

Sekunden, die gewartet werden muss, bevor nach einem `429` mit `error_type: rate_limited` eine weitere Anfrage gesendet wird: die Zeit, bis das Anfragekontingent des Aufrufers pro Minute weit genug aufgefüllt ist, um eine weitere Anfrage zuzulassen.Gesendet bei: `429`

Retry-After

integer

Sekunden, die gewartet werden muss, bevor Sie dieses Ergebnis erneut lesen.Gesendet bei: `503`

Retry-After

integer

Sekunden, die gewartet werden muss, bevor dieselbe Anfrage mit demselben `Idempotency-Key` erneut versucht wird.Gesendet bei: `409`, `502`, `504`

X-Comfy-Asset-Outputs

string

Ein JSON-kodierter String mit einem Array von `RouterAssetOutput`. Dekodieren Sie ihn mit einem JSON-Parser, statt ihn aufzuteilen, so wie `X-Comfy-Router-Dropped-Params` dekodiert wird.

X-Comfy-Asset-Save-Status

RouterAssetSaveStatus

Spiegelt `asset_save_status` bei der Statusabfrage für Anfragen in der Warteschlange und zwar für die eine Antwort, die den Wert nicht im eigenen Body mitführen kann: die `200` der Collect-Route, deren Body die native Ausgabe des Partner-Modells selbst ist und niemals mit Routers eigenen Feldern erneut umhüllt wird, auch nicht bei einer `persist_outputs`-Anfrage.Typ: `RouterAssetSaveStatus`

X-Comfy-Assets

string

Ein JSON-kodierter String mit einem Array von `RouterAsset`, der `assets` bei der Statusabfrage für Anfragen in der Warteschlange aus demselben Grund spiegelt, aus dem `X-Comfy-Asset-Outputs` existiert.

X-Comfy-Credits-Used

string

Was dieser Lauf in Comfy-Credits gekostet hat, bepreist nach derselben Tarifkarte, nach der auch die Abbuchung selbst abgerechnet wird. Der Aufrufer benötigt also keine eigene Preistabelle, und bei einem Lauf, der den Anbieter über mehr als einen abgerechneten Aufruf erreicht hat, ist der Wert die Summe dieser Aufrufe und nicht der des letzten.

X-Comfy-Error-Type

RouterErrorType

Grobe, maschinenlesbare Kategorie für den Fehler, die Router bei jeder Fehlerantwort setzt.Typ: `RouterErrorType`

X-Comfy-Estimate-Source

string

Nur bei der Statusabfrage gesendet, während `status` `IN_PROGRESS` ist, neben `X-Comfy-Estimated-Duration-Seconds`: woher diese Schätzung der Generierungsdauer stammt (nicht die `source` der Kostenschätzung): `historical` (anhand der neuesten Läufe gemessen) oder `default` (ein Fallback je Medienart, der verwendet wird, solange zu wenige aktuelle Läufe aufgezeichnet sind).

X-Comfy-Estimated-Duration-P90-Seconds

integer

Nur bei der Statusabfrage gesendet, während `status` `IN_PROGRESS` ist, neben `X-Comfy-Estimated-Duration-Seconds`: das 90. Perzentil dieser Schätzung der Generierungsdauer in ganzen Sekunden.

X-Comfy-Estimated-Duration-Seconds

integer

Nur bei der Statusabfrage gesendet, während `status` `IN_PROGRESS` ist: Routers Schätzung in ganzen Sekunden für den gesamten Lauf der Generierung, nachdem der Anbieter sie angenommen hat (nicht die verbleibende Zeit und niemals die in `IN_QUEUE` verbrachte Zeit).

X-Comfy-Refusal-Category

string

Warum eine Ablehnung aufgrund der Inhaltsrichtlinie ausgelöst wurde, als geschlossenes Vokabular auf Router-Ebene: `real_person`, `copyright`, `sexual`, `violence`, `minor_safety`.

X-Comfy-Refusal-Subject

string

Auf welche Eingabe oder Ausgabe sich eine Ablehnung aufgrund der Inhaltsrichtlinie bezog, als geschlossenes Vokabular auf Router-Ebene: `input`, `output`, `input_text`, `input_image`, `input_video`, `input_audio`, `output_text`, `output_image`, `output_video`, `output_audio`.

X-Comfy-Request-Id

string

Vom Server erzeugte Kennung für diesen Aufruf, in jeder Router-Antwort vorhanden, bei Erfolg ebenso wie bei 4xx und 5xx, denn eine Fehlerantwort ist genau der Moment, in dem ein Benutzer eine ID benötigt, die er in einer Support-Anfrage angeben kann.

X-Comfy-Router-Asset-Save-Status

string

Ob das Speichern der Ausgaben im Hintergrund bei einem synchronen Lauf gestartet wurde.

X-Comfy-Router-Charge-State

RouterGenerationChargeState

Ob der Lauf abgerechnet wurde, soweit die Abrechnung beim Schreiben dieser Antwort darauf geantwortet hatte.Typ: `RouterGenerationChargeState`

X-Comfy-Router-Completion-Outcome

RouterGenerationCompletionOutcome

Wie dieser synchrone Lauf geendet hat: `succeeded` oder `failed`.Typ: `RouterGenerationCompletionOutcome`

X-Comfy-Router-Dropped-Params

string

Ein JSON-kodierter String mit einem Array von Strings. Dekodieren Sie ihn mit einem JSON-Parser, statt ihn an Kommas aufzuteilen, denn er ist auf dem Übertragungsweg ein einzelner String und kein kommagetrenntes OpenAPI-Array, und jeder Eintrag ist ein Satz, der eigene Kommas enthält. Vorhanden, wann immer eine Übersetzung den Body dieses Aufrufs erzeugt hat und ein oder mehrere native Felder auf dem Anbieter, der ihn bedient hat, nicht exakt ausdrücken konnte, wobei jedes verworfene Feld und der Grund genannt wird, sofern der Aufrufer diese Übersetzung mit `model_provider` angefordert hat (`strict_mode=false`, der Standard). Ein automatischer `fallback_provider`-Wiederholungsversuch erfolgt nur an einen Anbieter, dessen Übersetzung nichts verwirft, sodass er niemals einen Eintrag hinzufügt.

X-Comfy-Router-Fallback-Provider

string

Vorhanden und nennt den Anbieter nur dann, wenn `fallback_provider` diesen Aufruf tatsächlich bei einem zweiten Anbieter erneut versucht hat und dieser Versuch erfolgreich war. Genannt wird der Anbieter, der den Aufruf letztlich bedient hat, niemals einer, der versucht wurde und ebenfalls fehlgeschlagen ist. Das gilt auch, wenn eine anbietereigene Kaskade auf Proxy-Ebene (die `vertexai`-Gemini-Kette) den Aufruf von einer Fallback-Stufe aus bedient hat; dann wird er nach dieser Stufe benannt (zum Beispiel `secondary-gcp`).

X-Comfy-Router-Provider

string

Der Anbieter der Router-Teilstrecke, die diesen Aufruf bedient hat, bei jeder erfolgreichen Antwort eines Laufs vorhanden: der Anbieter, den Comfy Router gewählt hat, um einen Aufruf zu bedienen, der keinen `model_provider` genannt hat (den des Modells selbst oder einen anderen, an den Comfy ihn weitergeleitet hat), der alternative Anbieter, den `model_provider` genannt hat, oder der Anbieter, bei dem ein `fallback_provider`-Wiederholungsversuch gelandet ist (den `X-Comfy-Router-Fallback-Provider` ebenfalls nennt, jedoch nur in diesem Fall). Dabei handelt es sich um die Teilstrecke, an die Router den Aufruf weitergeleitet hat, und nicht unbedingt um den Hersteller, der die Ausgabe erzeugt hat, da eine Kaskade auf Proxy-Ebene innerhalb einer nativen Teilstrecke (die `vertexai`-Gemini-Bildkette zum Beispiel) den Aufruf an einen anderen Hersteller weitergeben kann, den dann `X-Comfy-Router-Fallback-Provider` nennt.

X-Comfy-Router-Request-Id

string

Die ID, unter der ein synchroner Lauf aufgezeichnet wird.

X-Comfy-Router-Retry-New-Key-Billable

boolean

Ob das erneute Senden dieser Anfrage mit einem anderen `Idempotency-Key` eine neue Generierung startet, die wie jede andere abgerechnet wird.

X-Comfy-Router-Retry-Same-Key-Billable

boolean

Ob das erneute Senden dieser Anfrage mit demselben `Idempotency-Key` oder, wenn keiner gesendet wurde, erneut ohne einen eine neue Generierung startet, die wie jede andere abgerechnet wird.

X-Comfy-Router-Retry-Submit

RouterGenerationRetrySubmit

Was das erneute Senden dieser Anfrage bewirkt.Typ: `RouterGenerationRetrySubmit`

X-Comfy-Upstream-Detail

string

Ein begrenzter, bereinigter Grund, den der Modellanbieter für die Ablehnung der Anfrage genannt hat.

X-Comfy-Upstream-Status

integer

Der eigene HTTP-Status des Modellanbieters für diesen Aufruf.

X-Committed-Spend-Current

integer

Der Betrag in US-Cent, den der Aufrufer derzeit für noch laufende Aufrufe gebunden hat.

X-Committed-Spend-Limit

integer

Die Obergrenze in US-Cent für die Partnerausgaben, die der Aufrufer für noch laufende Aufrufe gebunden haben darf: Geld, das ab der Annahme eines Aufrufs gehalten und freigegeben wird, sobald dieser Aufruf beendet ist.

X-Committed-Spend-Remaining

integer

Die US-Cent an verbleibendem Spielraum unter der Obergrenze, mindestens null.

X-Content-Type-Options

string

Immer `nosniff`, bei jedem erfolgreichen Lauf eines Router-Modells.

X-Model-Concurrency-Current

integer

Die gleichzeitigen Aufrufe des Aufrufers an als teuer eingestufte Modelle, gezählt durch das Gate, das diesen Aufruf abgelehnt hat.

X-Model-Concurrency-Limit

integer

Die maximale Anzahl gleichzeitiger Aufrufe an als teuer eingestufte Modelle, die der Aufrufer gleichzeitig halten darf; ein Viertel des Limits für gleichzeitige Aufrufe, das mit Aufrufen von Partner-Nodes geteilt wird.

X-Model-Concurrency-Remaining

integer

Die Aufrufe teurer Modelle, die der Aufrufer noch starten darf; `0` beim `429`.

## Kostenschätzung vor dem Start

`POST /v2/models/{provider}/{model}/estimate` bepreist einen Body, ohne ihn auszuführen, und ein Absenden in die Warteschlange (`POST /v2/models/{provider}/{model}/requests`) liefert mit seinem `201` denselben `RouterCostEstimate` wie `estimate`. Beide werden zum Standard-Listenpreis von Comfy bepreist, außer bei einem Modell, das zu den Kosten abgerechnet wird, die sein Anbieter meldet: Dieses wird anhand der veröffentlichten Preisliste des Anbieters als `estimated` geschätzt. Keine der beiden Angaben spiegelt Vertrags- oder kundenspezifische Tarife wider: Einem Workspace mit ausgehandelten Preisen wird der Listenpreis genannt und sein Vertragstarif in Rechnung gestellt, und `source: exact` bedeutet dann exakt zum Listenpreis, nicht die Abbuchung dieses Workspace. Jeder Betrag, den eine der beiden Antworten liefert, ist eine Schätzung, nicht die endgültige Abbuchung: Die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsaufzeichnungen Ihres Workspace ist maßgeblich. Ein Lauf mit Ihrem eigenen Anbieter-Schlüssel wird nicht von Comfy abgerechnet (siehe unten). Wenn Schätzungen für ein Deployment deaktiviert sind, antwortet die Route mit `403` und `error_type: not_enabled`, und die Antwort auf das Absenden lässt `estimate` weg. Beide bepreisen den Body so, wie Router ihn ausliefern würde (übersetzt für ein `model_provider`-Leg, umgerichtet auf die Operation, die er ausführt), aber das `estimate` des Absendens ist kein Preis vor dem Start: Es kommt erst, nachdem der Lauf angenommen und in die Warteschlange eingereiht wurde, und dieser Lauf wird abgerechnet, sofern er nicht vor der Auslieferung abgebrochen wird. Der Katalog enthält weiterhin keine Preise. Lesen Sie `source`, bevor Sie einen Betrag betrachten. Ein fehlender Betrag bedeutet nie kostenlos.

`source`| Enthält| So lesen Sie es  
---|---|---  
`exact`| `amount`, `amount_cents`, `credits`| Eine Schätzung, die der Abbuchung für diesen Body zu den Tarifen in `pricing_as_of` entspricht; die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsaufzeichnungen Ihres Workspace ist maßgeblich.  
`estimated`| `min_amount`, `max_amount` und deren `_cents`-Formen, kein `amount`| Eine Schätzung, deren Abbuchung von einer Menge abhängt, die der Anbieter zurückmeldet und die der Body eingrenzt; die Abbuchung wird zwischen diesen Grenzen erwartet, und die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsaufzeichnungen Ihres Workspace ist maßgeblich.  
`free`| `amount` “0”, `amount_cents` und `credits` `0`| Die Preiskarte bepreist diese Anfrage mit null, daher ist die Schätzung `0`; die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsaufzeichnungen Ihres Workspace ist maßgeblich. Nur ein `free`-Angebot liest sich als `0`.  
`unknown`| `reason`, kein Betrag| Vor dem Lauf konnte kein Preis angegeben werden. Behandeln Sie jeden anderen `source`-Wert als `unknown`.  
  
Der `reason` einer `unknown`-Schätzung ist einer der folgenden:

  * `not_quotable`: Router kann diesen Aufruf nicht bepreisen, bevor er läuft, weil er über eine Menge abgerechnet wird, die der Anbieter zurückmeldet und die der Body nicht eingrenzt, oder weil der Body so, wie er gesendet wurde, nicht bepreist werden kann. Behandeln Sie jeden nicht erkannten `reason` als `not_quotable`.
  * `unpriced_model`: Die Preiskarte bepreist diese Anfrage nicht.
  * `byok` (nur beim Absenden in die Warteschlange): Der Lauf verwendet Ihren eigenen Anbieter-Schlüssel, daher stellt Comfy dafür nichts in Rechnung.
  * `pricing_unavailable` (nur beim Absenden in die Warteschlange): Die Preiskarte konnte nicht gelesen werden, als die Anfrage angenommen wurde. Das Absenden wird dennoch akzeptiert und der Lauf wie gewohnt abgerechnet.

Die Modelle, die Router noch nicht vor einem Lauf bepreisen kann, sind unter [Modelle ohne Kostenschätzung vor dem Start](https://docs.comfy.org/de/development/comfy-router/limitations#models-without-a-pre-flight-estimate) aufgeführt. Ein dort nicht aufgeführtes Modell kann für einen bestimmten Body dennoch `unknown` antworten, lesen Sie daher bei jeder Schätzung `source`. Wo die Schätzung im Zweifel lieber ablehnt:

  * Wenn ein Betrag die Preiskarte benötigt und die Karte nicht geladen oder veraltet ist, antwortet `/estimate` mit `503` statt mit einer Vermutung. Das Absenden in die Warteschlange wird wegen seiner Schätzung nie abgelehnt; stattdessen trägt es `source: unknown` mit `reason: pricing_unavailable`. Ein Aufruf, der vor seinem Lauf überhaupt nicht bepreist werden kann (`not_quotable`), oder ein Absenden in die Warteschlange mit Ihrem eigenen Anbieter-Schlüssel (`byok`) wird beantwortet, ohne die Karte zu lesen, sodass dieses `200` nichts darüber aussagt, ob die Karte aktuell ist.
  * `/estimate` validiert den Body gegen das eigene Eingabe-Schema des Modells, wie es ein Standardlauf tut; ein Body, der das Schema des Modells nicht erfüllt, erhält daher dieselbe `422` mit derselben `detail[]`-Form, die der Lauf beantworten würde. Es wird nichts bepreist oder ausgeliefert.
  * Eine idempotente Wiederholung eines Absendens in die Warteschlange (`Idempotent-Replayed: true`) lässt `estimate` weg, weil das ursprüngliche Angebot nicht gespeichert wird.

Grenzen der Schätzung. Ein Betrag in einer `200`-Antwort ist kein Versprechen, dass der Lauf angenommen oder genau mit diesem Betrag abgerechnet wird:

  * `/estimate` akzeptiert weder `strict_mode` noch `reject_unknown_fields` und prüft daher nur den nativen Vertrag des Modells: Ein Body, den ein Lauf mit `strict_mode=true` im eigenen Schema des alternativen Anbieters akzeptiert, kann hier ein `422` erhalten, und ein nicht deklariertes Feld auf oberster Ebene, das ein Lauf mit `reject_unknown_fields=true` zurückweisen würde, wird hier bepreist. Ein Anthropic-Messages-Modell ist die Ausnahme: Sein Schema erlaubt nicht deklarierte Felder, daher weist ein Lauf mit `reject_unknown_fields=true` keines zurück, und die Schätzung bepreist nur die nicht deklarierten Felder auf oberster Ebene `tools`, `tool_choice`, `temperature`, `top_p`, `top_k`, `stop_sequences`, `metadata`, `thinking`, ein leeres `mcp_servers` und ein `output_config`, dessen einziges Mitglied eine Effort-Stufe ist. Jedes andere nicht deklarierte Feld auf oberster Ebene führt dazu, dass sie mit `unknown` und `reason: not_quotable` antwortet.
  * `pricing_as_of` gibt an, wann die Preiskarte abgerufen wurde. Ein `estimated`-Angebot aus der veröffentlichten Preisliste des Anbieters trägt das Datum, an dem diese Liste gelesen wurde. Ein `exact`\- oder `estimated`-Angebot, dessen abgerechnete Menge aus einem veröffentlichten Zeitplan des Anbieters vorhergesagt wird, trägt das Lesedatum dieses Zeitplans, wenn es älter als die Karte ist. Wurde weder eine Karte noch ein Zeitplan gelesen, ist es der Zeitpunkt, zu dem die Schätzung beantwortet wurde. Es ist keine Preisbindung: Der Lauf wird zu den Tarifen abgerechnet, die bei der Tarifierung gelten.
  * `/estimate` bepreist das Leg, das `model_provider` nennt, oder den nativen Anbieter. Es akzeptiert keinen Parameter `fallback_provider` oder `strict_mode`. Ein synchroner Lauf, dessen Fallback-Wiederholung bei einem anderen Anbieter landet, wird zu dessen Tarif abgerechnet, den die Schätzung nicht genannt hat; `X-Comfy-Router-Fallback-Provider` in der Antwort des Laufs zeigt an, dass dies geschehen ist. Ein Absenden in die Warteschlange hat keinen Fallback, daher bepreist sein `estimate` das Leg, das läuft.
  * `/estimate` bepreist immer die Plattform-Gebühr. Ein Lauf mit Ihrem eigenen Anbieter-Schlüssel wird nicht von Comfy abgerechnet, aber `/estimate` erkennt das nicht und liefert trotzdem einen Betrag; nur ein Absenden in die Warteschlange antwortet mit `reason: byok`.
  * Dollar werden aus ungerundeten Cents mit bis zu 8 Nachkommastellen erzeugt, und ein berechenbarer Sub-Cent-`amount` wird nie als `0` angezeigt. `credits` ist `round(amount × 211, 2)`, daher kann `credits` bei einem sehr kleinen Betrag ungleich null auf `0` runden, während `X-Comfy-Credits-Used` bei einer Abbuchung unter 0.005 Credits bis zu 6 Nachkommastellen behält und einen abgebuchten Lauf nie als `0` anzeigt; kalkulieren Sie in diesem Fall mit `amount` oder `amount_cents`, nicht mit `credits`. Dieser Header bleibt der nachträgliche Wert für einen Lauf; Guthaben liegen auf der Comfy-Plattform.



## Ergebnis-Assets

Ein Modell kann Asset-URLs, Inline-Bytes oder beides zurückgeben. Die unten aufgeführten Anbieter kopieren ausgewählte Assets in den Comfy-Speicher und ersetzen ihre URLs. Dieses Verhalten hängt vom Modell ab; es gibt keinen Anforderungsheader, der es auswählt.

Modelle| Was in den Comfy-Speicher kopiert wird| Maximale Lebensdauer einer von Comfy gehosteten URL  
---|---|---  
`bfl/*`| das fertige Asset und das Draft-Cache-Asset, wenn das Ergebnis eines enthält| 24 Stunden  
`byteplus/*`-Video-Modelle (`seedance`, `dreamina-seedance`)| das fertige Video und das Bild des letzten Frames, wenn das Ergebnis eines enthält| 24 Stunden  
`fal/h3-max`, `fal/h3-max-turbo`| das fertige Video| 24 Stunden  
`meta/muse-video-2.0`| das fertige Video| 12 Stunden  
`minimax/*`| das fertige Video| 12 Stunden  
`mio/*`| das fertige Video| 24 Stunden  
`xai/*`| jedes generierte Bild und das fertige Video| 24 Stunden  
  
Diese Laufzeiten beginnen, wenn die URL signiert wird, nicht wenn Sie sie öffnen. Zwischengespeicherte oder wiedergegebene URLs können weniger verbleibende Zeit haben; eine Wiedergabe erneuert sie nicht. Ein `Idempotency-Key`-Datensatz kann die URLs, die er enthält, überleben, daher wird ab einer Stunde vor Ablauf einer solchen URL ein erneuter Versuch mit demselben Schlüssel mit `409 invalid_input` statt mit der aufgezeichneten Antwort beantwortet; eine Antwort, die beim Ausliefern bereits so kurz vor dem Ablauf stand, bleibt 5 Minuten lang wiedergabefähig. Laden Sie das Asset umgehend herunter. Es werden nur die in jeder Zeile genannten Assets kopiert: `byteplus/seedream-*`\- und `byteplus/seededit-*`-Bilder sind nicht von der BytePlus-Videozeile abgedeckt, und `fal/fal-*`-Modelle sind nicht von der fal-Zeile abgedeckt. Das Kopieren wird nur vom nativen Anbieter des Modells durchgeführt. Ein Lauf, der von einem alternativen Anbieter bedient wird (ein `model_provider`, der einen solchen nennt, ein Lauf, der keinen `model_provider` genannt hat und den Comfy Router bei einem anderen Anbieter ausgeführt hat (gemeldet durch `X-Comfy-Router-Provider` auf der synchronen Lauf-Route), oder ein nativer Lauf, dessen Fallback-Retry bei einem solchen gelandet ist (offengelegt durch `X-Comfy-Router-Fallback-Provider`)), gibt die eigenen URLs dieses Anbieters zurück, die dem Ablauf des Anbieters folgen und nicht kopiert werden. Die `model_provider`-Werte `default`, `comfy` und `comfyui` benennen keinen alternativen Anbieter, daher sind diese Läufe nativ und werden wie oben kopiert, ebenso ein `model_provider`-Lauf, dessen Fallback-Retry wieder beim nativen Anbieter gelandet ist. **Veo (`veo/*`) hat einen separaten Speicherpfad.** Lesen Sie in `response.videos[]` das Mitglied, das vorhanden ist: `bytesBase64Encoded` enthält den Clip inline, während `gcsUri` einen von Comfy signierten HTTPS-Link enthält, wenn die Umgebung für direkte Anbieter-Schreibvorgänge in den Comfy-Speicher konfiguriert ist. Dieser Link ist 24 Stunden ab der Antwort gültig. Der letztgenannte Fall schreibt das Asset direkt, statt es zu kopieren, daher ist Veo nicht in der Rehosting-Tabelle enthalten. Andere Modelle geben Asset-Referenzen des Anbieters oder Inline-Bytes zurück. Anbieter-URLs folgen dem Ablauf des Anbieters, der viel kürzer als die oben genannten Laufzeiten sein kann und nicht durch den Router-Vertrag festgelegt ist. **Original-BytePlus-URLs (Seedance 2.x, Opt-in).** Für einen Workspace, für den Comfy serverseitig ein Opt-in vorgenommen hat, enthält ein Seedance 2.x-Ergebnis zusätzlich zu den kopierten auch die eigenen URLs von BytePlus in `content.upstream_video_url` und `content.upstream_last_frame_url` sowie `content.upstream_expires_at`. Es gibt keinen Anforderungsparameter, und standardmäßig ist kein Workspace per Opt-in eingeschlossen. Diese URLs laufen 24 Stunden nach der Generierung ab und fehlen, sobald BytePlus sie entfernt; bei Seedance 2.5 begrenzt BytePlus jede auf 100 Downloads, und die eigene Kopie des Routers verbraucht einen davon. Jede ist ein Bearer-Credential für ihr Objekt: Jeder, der sie besitzt, kann das Asset bis zu ihrem Ablauf herunterladen. **Workspaces mit Null-Datenaufbewahrung.** Bei einem Workspace, den Comfy für Null-Datenaufbewahrung konfiguriert hat, werden BytePlus-Ergebnisse nicht in den Comfy-Speicher kopiert: Die obige `byteplus/*`-Videozeile gilt nicht, und `content.video_url` und `content.last_frame_url` sind die eigenen Anbieter-URLs von BytePlus, so zurückgegeben, wie BytePlus sie gesendet hat. Sie sind 24 Stunden gültig, und bei Seedance 2.5 begrenzt BytePlus jede auf 100 Downloads, daher sollten Sie das Asset umgehend herunterladen. Ein solches Ergebnis wird nicht aus seinem `Idempotency-Key`-Datensatz wiedergegeben. Das Kopieren erfolgt pro Asset nach bestem Bemühen. Wenn eine Kopie fehlschlägt, behält dieser Eintrag seine Anbieter-Referenz; die Antwort kann sowohl Comfy- als auch Anbieter-URLs enthalten, ohne ein explizites Kopierstatus-Feld pro Asset. Die Generierung ist dennoch erfolgreich und wird abgerechnet. Leiten Sie nicht die Lebensdauer jeder URL von einem erfolgreich rehosteten Asset ab. Ob ein Ergebnis von Comfy gehostet wird, entscheidet auch darüber, ob ein abgeschlossener Aufruf später noch aus seinem `Idempotency-Key`-Datensatz wiedergegeben werden kann; der obige `Idempotency-Key`-Parameter sagt, womit ein erneuter Versuch beantwortet wird, wenn dies nicht möglich ist.

## Eingabe- und Ausgabeschemas pro Modell

Lesen Sie die Felder jedes Modells über `GET /v2/models/{provider}/{model}/openapi.json` aus. Dieser Aufruf erfordert einen API-Schlüssel. Dasselbe Dokument wird für jedes Modell mit hinterlegtem Schema zusätzlich ohne Schlüssel auf dieser Seite veröffentlicht, unter `/router-schemas/{provider}/{model}.json`. Diese Kopie ist eine Momentaufnahme vom letzten Stand der Dokumentationsaktualisierung, deshalb ist der Endpunkt maßgeblich, wenn beide voneinander abweichen. Der `requestBody` der Operation beschreibt die Eingabevalidierung; die `200`-Antwort beschreibt Form und Medientyp der Ausgabe, sofern ein Schema hinterlegt ist. Wenn `x-comfy-input-schema-authored` false ist, akzeptiert Router jedes JSON-Objekt ohne modellspezifische Vorvalidierung. Die Anforderungen des Anbieters gelten weiterhin. Die Ausgabeschemas beschreiben Ergebnisse; Router validiert die vom Anbieter zurückgegebenen Payloads nicht gegen diese Schemas. Eine Ausgabe ohne hinterlegtes Schema kann `*/*` statt `application/json` verwenden; prüfen Sie den Content-Type der Antwort, bevor Sie sie dekodieren.

## Schemas

### KlingV2CreateTaskResponse

Antwort, die beim Erstellen einer Kling 3.0 Turbo Aufgabe zurückgegeben wird. **Felder**

code

integer

Fehlercode. 0 steht für Erfolg.

message

string

Fehlermeldung.

request_id

string

Vom System generierte Request-ID.

data

object

### KlingV2Output

Eine generierte Ausgabe. Die vorhandenen Felder hängen von `type` ab (video, image, audio, voice oder element). **Felder**

type

string

Inhaltstyp der Ausgabe. Einer von „video“, „image“, „audio“, „voice“ oder „element“.

id

string

Vom System generierte Ausgabe-ID.

url

string

URL des generierten Ergebnisses (Hotlink-geschützt). Wird nach 30 Tagen gelöscht.

watermark_url

string

URL des Ergebnisses mit Wasserzeichen (Hotlink-geschützt).

duration

string

Dauer des generierten Videos in Sekunden.

group_id

string

Gruppierungsmarkierung, nur bei gruppierten Bildern vorhanden.

mp3_url

string

MP3-URL des generierten Audios (Hotlink-geschützt).

wav_url

string

WAV-URL des generierten Audios (Hotlink-geschützt).

mp3_duration

string

Dauer des generierten MP3-Audios in Sekunden.

wav_duration

string

Dauer des generierten WAV-Audios in Sekunden.

name

string

Name des generierten Materials.

owned_by

string

Quelle des Materials. „kling“ bezeichnet die offizielle Bibliothek; Zahlen sind Ersteller-IDs.

status

string

Status des Materials. Einer von „succeeded“ oder „deleted“.

### KlingV2QueryTaskResponse

Antwort, die beim Abfragen von Kling v2-Aufgaben anhand der ID zurückgegeben wird. **Felder**

code

integer

Fehlercode. 0 zeigt Erfolg an.

message

string

Fehlermeldung.

request_id

string

Vom System generierte Request-ID.

data

array of object

Zur Abfrage passende Aufgaben.

### KlingV2Task

Ein einzelner Kling-v2-Task-Datensatz. **Felder**

id

string

Die Task-ID.

status

string

Task-Status. Einer von „submitted“, „processing“, „succeeded“ oder „failed“.

message

string

Statusinformationen zum Task. Zeigt bei einem fehlgeschlagenen Task den Grund für das Fehlschlagen an.

create_time

integer

Erstellungszeit des Tasks. Unix-Zeitstempel in Millisekunden.int64

update_time

integer

Aktualisierungszeit des Tasks. Unix-Zeitstempel in Millisekunden.int64

external_id

string

Die benutzerdefinierte Task-ID für diesen Task, falls vorhanden.

outputs

array of object

Generierte Ausgänge für den Task.

billing

array of object

Abrechnungsdetails für den Task.

### KlingV4Content

Ein Eintrag eines Kling 4.0 `contents`-Arrays. Die vorhandenen Felder hängen von `type` ab: Ein “prompt”-Eintrag enthält `text`; ein Frame-, “refer_image”-, “feature_video”- oder “base_video”-Eintrag enthält `url`; ein “element”-Eintrag enthält `element_id` und ein “voice”-Eintrag enthält `voice_id`, jeweils mit eigener `id`, damit der Prompt darauf verweisen kann. **Felder**

type

string

erforderlich

Eingabetyp. Bild zu Video akzeptiert nur “prompt”, “first_frame”, “middle_frame” und “last_frame” und lehnt jeden anderen Typ ab. Omni-Video akzeptiert außerdem “refer_image”, “feature_video” (ein Referenzvideo), “base_video” (das zu bearbeitende Video, höchstens eines), “element” (ein Motiv, benannt durch `element_id`) und “voice” (eine Stimme, benannt durch `voice_id`). Kling 4.0 Flash akzeptiert sowohl auf seinen /proxy-Routen für Bild zu Video und Omni-Video als auch als Comfy-Router-ID kling/kling-4.0-flash eine engere Auswahl als Kling 4.0: “prompt” und “first_frame” für Bild zu Video sowie “prompt”, “first_frame”, “refer_image”, “feature_video”, “base_video” und “element” für Omni-Video, jedoch kein “voice”.

text

string

Text-Prompt, wenn der Typ “prompt” ist. Bis zu 26.000 englische Zeichen oder 11.000 nicht-englische Zeichen; comfy-api erzwingt 1 bis 26.000 Zeichen, und Kling selbst lehnt längeren nicht-englischen Text ab. Verweisen Sie auf einen anderen Eintrag, indem Sie @ gefolgt von der `id` dieses Eintrags schreiben: Mit einem Element-Eintrag, dessen `id` “hero” ist, und einem Voice-Eintrag, dessen `id` “narrator” ist, schreiben Sie beispielsweise „@hero betritt den Raum und @narrator sagt Hallo“.

url

string

Bild- oder Video-URL, wenn der Typ ein Frame, “refer_image”, “feature_video” oder “base_video” ist. Bilder können auch Base64 sein. Bilder sind .jpg, .jpeg oder .png mit bis zu 30MB, mindestens 300px pro Seite und einem Seitenverhältnis zwischen 2:5 und 5:2. Videos sind .mp4 oder .mov mit bis zu 300MB und einer Länge von 3 bis 30 Sekunden.

id

string

Referenz-ID für diese Eingabe, vom Aufrufer gewählt, die der Prompt als @id verwendet. Muss innerhalb der Aufgabe eindeutig sein. Erforderlich für “element” und “voice”.

element_id

string

Kling-Element-ID, wenn der Typ “element” ist. Ein Element ist ein Motiv (eine Figur oder ein Objekt), das bereits auf Kling existiert; dieser Eintrag benennt es und lädt es nicht hoch. Kling beschränkt Element-IDs auf das Kling-Konto, das sie erstellt hat; eine ID, die in einem anderen Kling-Konto erstellt wurde, wird daher nicht aufgelöst. Bis zu 7 Elemente pro Omni-Video-Anfrage. Ein Video-Charakter-Element wird zum Video-Eingabe-Tarif abgerechnet; die Schätzung verwendet den gespeicherten reference_type des eigenen Elements des Aufrufers, um die beiden zu unterscheiden, sodass ein Body, der eine andere ID nennt, keine Schätzung erhält. Kling 4.0 Flash (seine /proxy-Routen und die Router-ID kling/kling-4.0-flash) löst Elemente für die Schätzung nicht auf; ein Flash-Body, der ein Element nennt, erhält daher keine Schätzung.

voice_id

string

Kling-Voice-ID, wenn der Typ “voice” ist: eine Kling-Preset-Stimme oder eine benutzerdefinierte Stimme. Kling beschränkt benutzerdefinierte Voice-IDs auf das Kling-Konto, das sie erstellt hat. Bis zu 3 Stimmen pro Omni-Video-Anfrage. Kling 4.0 Flash (seine /proxy-Routen und die Router-ID kling/kling-4.0-flash) akzeptiert keine Voice-Einträge.

### KlingV4FlashImage2VideoRequest

Anfragetext für eine Kling 4.0 Flash Bild-zu-Video-Generierung aus einem Bild für den ersten Frame. Das Seitenverhältnis folgt dem Bild. `settings.duration` und `settings.resolution` sind erforderlich, damit die Anfrage niemals auf die eigenen Standardwerte von Kling zurückfällt. **Felder**

contents

array of object

erforderlich

Der Prompt und ein Bild für den ersten Frame. Der Typ jedes Elements ist „prompt“ oder „first_frame“.

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung und Dauer.

options

object

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt: Beide werden auf der obersten Ebene und innerhalb von `options` entfernt, bevor die Anfrage Kling erreicht. Fragen Sie anhand der Task-ID in der Antwort auf das Absenden den Status ab. Ein explizit mit null angegebenes `options` wird als nicht vorhanden behandelt.

### KlingV4FlashOmniVideoRequest

Request body for a Kling 4.0 Flash Omni video generation. Insgesamt bis zu 15 Eingänge, mit höchstens 10 Bildern, 5 Videos (höchstens 1 „base_video“) und 7 Elementen. Eine Anfrage mit einem „feature_video“, einem „base_video“ oder einem Video-Charakterelement wird mit dem Tarif für Videoeingaben abgerechnet. `settings.resolution` ist erforderlich, ebenso `settings.duration`, es sei denn, `contents` enthält ein „base_video“; sodass die Anfrage niemals auf die eigenen Standardwerte von Kling zurückfällt. **Felder**

contents

array of object

erforderlich

Der Prompt und die Referenzeingaben, bis zu 15. Der Typ jedes Elements ist einer von „prompt“, „first_frame“, „refer_image“, „feature_video“, „base_video“ oder „element“.

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer.

options

object

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt: Beide werden entfernt, auf oberster Ebene und innerhalb von `options`, bevor die Anfrage Kling erreicht. Fragen Sie den Status anhand der Task-ID in der Antwort auf das Absenden ab. Ein explizites null bei `options` wird als nicht vorhanden behandelt.

### KlingV4FlashText2VideoRequest

Anfragetext für eine Kling 4.0 Flash Text-zu-Video-Generierung. `settings.duration` und `settings.resolution` sind erforderlich, damit die Anfrage nie auf die Standardwerte von Kling zurückfällt. Kling 4.0 Flash rendert nur in 720p, für 3 bis 20 Sekunden. **Felder**

prompt

string

erforderlich

Prompt, der positive und negative Beschreibungen enthalten kann. Bis zu 26.000 englische Zeichen oder 11.000 nicht-englische Zeichen; comfy-api erzwingt 1 bis 26.000 Zeichen, und Kling selbst lehnt längere nicht-englische Texte ab.1–26.000 Zeichen

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer.

options

object

Allgemeine Konfiguration wie Wasserzeichen-Optionen. `callback_url` und `external_task_id` werden nicht unterstützt: beide werden entfernt, auf oberster Ebene und innerhalb von `options`, bevor die Anfrage Kling erreicht. Fragen Sie den Status über die Task-ID in der Antwort auf das Absenden ab. Ein explizites `null` für `options` wird als nicht vorhanden behandelt.

### KlingV4Image2VideoRequest

Anfragetext für eine Kling 4.0-Bild-zu-Video-Generierung aus Bildern für den ersten, mittleren und letzten Frame. Das Seitenverhältnis folgt den Bildern. Der Prompt ist ein `contents`-Element vom Typ “prompt”; ein `prompt` auf oberster Ebene wird abgelehnt und nicht ignoriert. `settings.duration` und `settings.resolution` sind erforderlich, damit die Anfrage nie auf Kling-eigene Standardwerte zurückfällt, die die teuerste Konfiguration darstellen. **Felder**

contents

array of object

erforderlich

Der Prompt sowie bis zu 10 Frame-Bilder. Der Typ jedes Elements ist eines von “prompt”, “first_frame”, “middle_frame” oder “last_frame”.

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung und Dauer.

options

object

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt: Beide werden auf oberster Ebene und innerhalb von `options` entfernt, bevor die Anfrage Kling erreicht. Fragen Sie den Status anhand der Task-ID in der Antwort auf das Absenden ab. Ein explizites null für `options` wird als nicht vorhanden behandelt.

### KlingV4OmniVideoRequest

Anfragekörper für eine Kling 4.0 Omni-Videogenerierung. Der Prompt ist ein `contents`-Element vom Typ „prompt“; ein `prompt` auf oberster Ebene wird abgelehnt und nicht ignoriert. Insgesamt bis zu 15 Eingänge, mit höchstens 10 Bildern, 5 Videos, 7 Elementen und 3 Stimmen. Eine Anfrage mit einem „feature_video“, einem „base_video“ oder einem Video-Charakterelement wird zum Tarif für Videoeingaben abgerechnet. `settings.resolution` ist erforderlich, ebenso `settings.duration`, sofern `contents` kein „base_video“ enthält, damit die Anfrage nie auf Klings eigene Standardwerte zurückfällt, die die teuerste Konfiguration darstellen. **Felder**

contents

array of object

erforderlich

Der Prompt und die Referenzeingaben, bis zu 15.

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer.

options

object

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt: Beide werden entfernt, auf oberster Ebene und innerhalb von `options`, bevor die Anfrage Kling erreicht. Rufen Sie den Status anhand der Task-ID in der Antwort auf das Absenden ab. Ein explizites null für `options` wird als nicht vorhanden behandelt.

### KlingV4Text2VideoOptions

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt. `/v2/models` lehnt eine Anfrage ab, die eines der beiden in `options` setzt; `/v2/native` und `/proxy` entfernen beide, bevor die Anfrage Kling erreicht. **Felder**

watermark_info

object

Ob gleichzeitig Ergebnisse mit Wasserzeichen generiert werden sollen. Benutzerdefinierte Wasserzeichen werden nicht unterstützt. Ein explizit angegebenes null wird als nicht vorhanden behandelt, wie es die Prüfung auf Kling 4.0 in /proxy und Kling selbst tun.

### KlingV4Text2VideoRequest

Request-Body für eine Kling 4.0 Text-zu-Video-Generierung. `settings.duration` und `settings.resolution` sind erforderlich, damit die Anfrage nie auf Klings eigene Standardwerte zurückfällt, die die teuerste Konfiguration darstellen. **Felder**

prompt

string

erforderlich

Prompt, der positive und negative Beschreibungen enthalten kann. Bis zu 26.000 englische Zeichen oder 11.000 nicht-englische Zeichen; comfy-api erzwingt 1 bis 26.000 Zeichen, und Kling selbst lehnt längere nicht-englische Texte ab.1–26.000 Zeichen

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer.

options

object

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt: Beide werden entfernt, sowohl auf oberster Ebene als auch innerhalb von `options`, bevor die Anfrage Kling erreicht. Fragen Sie den Status anhand der Task-ID in der Antwort auf das Absenden ab. Ein explizites null für `options` wird als nicht vorhanden behandelt, genau wie es die Kling 4.0-Prüfung von /proxy und Kling tun.

### RouterAsset

Eine gespeicherte Ausgabe, benannt nach der Asset-ID, unter der sie importiert wurde, in `RouterQueueStatusFields.assets`. Ein Komfortfeld zusätzlich zu `asset_outputs`, das einen Eintrag für jede Ausgabe enthält, deren `RouterAssetOutput.status` `saved` ist, und zwar in derselben Reihenfolge. **Felder**

asset_id

string

erforderlich

Die ID des Assets in der Cloud-Asset-Bibliothek.

### RouterAssetOutput

Das eigene Speicherergebnis einer generierten Ausgabe, auf `RouterQueueStatusFields.asset_outputs`. Nur vom Router verfasst: `reason` ist niemals Partnertext, Ausgabeinhalt oder eine URL. **Felder**

output_index

integer

erforderlich

Die Position der Ausgabe im eigenen Ausgabedokument der Anfrage, derselbe Index, über den diese Ausgabe auch an anderer Stelle in diesem Dokument adressiert wird.

status

RouterAssetOutputStatus

erforderlich

Ob eine generierte Ausgabe gespeichert wurde, auf `RouterAssetOutput.status`. Immer eine endgültige Antwort für genau diese eine Ausgabe: niemals `pending` oder `saving`, die den Speichervorgang als Ganzes (`RouterAssetSaveStatus`) beschreiben und nicht das eigene Ergebnis einer einzelnen Ausgabe.Typ: `RouterAssetOutputStatus`

asset_id

string

Die ID des Assets, als das diese Ausgabe in der Cloud-Asset-Bibliothek gespeichert wurde. Nur vorhanden, wenn `status` `saved` ist.

reason

string

Ein vom Router verfasster Grund, warum diese Ausgabe nicht gespeichert wurde. Nur vorhanden, wenn `status` nicht `saved` ist.

### RouterAssetOutputStatus

Gibt an, ob eine generierte Ausgabe gespeichert wurde, in `RouterAssetOutput.status`. Für diese eine Ausgabe ist dies stets eine endgültige Antwort: niemals `pending` oder `saving`, die den Speichervorgang als Ganzes beschreiben (`RouterAssetSaveStatus`) und nicht das Ergebnis einer einzelnen Ausgabe. Typ: `string`

### RouterAssetSaveStatus

Wo der Speichervorgang der generierten Ausgabe einer Anfrage mit `persist_outputs` steht, im Feld `RouterQueueStatusFields.asset_save_status`. `pending` \- angenommen, der Speichervorgang hat nicht begonnen. `saving` \- begonnen, nicht abgeschlossen. `saved` \- jede Ausgabe wurde gespeichert. `failed` \- keine Ausgabe wurde gespeichert. `partial` \- einige Ausgaben wurden gespeichert und einige nicht; in `asset_outputs` sehen Sie, welche und warum. `not_applicable` \- es gab nichts zu speichern: Der Lauf ist fehlgeschlagen oder wurde abgebrochen, der Workspace unterliegt der Null-Datenaufbewahrung, oder bei einem Eintrag von `GET /v2/models/requests` wurde die Anfrage ohne `persist_outputs: true` gesendet. Ein Speichervorgang, der `failed` oder `partial` ist, ändert niemals den eigenen `status` oder `error_type` der Anfrage, die Abbuchung oder das gespeicherte Ergebnis - eine Anfrage, die erfolgreich generiert wurde, bleibt `COMPLETED` ohne `error_type`, unabhängig davon, wie ihr Speichervorgang endete. Typ: `string`

### RouterBilledWorkspace

Die Wallet, die ein abgelehnter Aufruf belastet hätte, auf `RouterErrorResponse.billed_workspace`. Beantwortet die Frage „Welche Wallet ist leer?“: Sie ist nicht unbedingt der Workspace, den die UI des Aufrufers aktuell ausgewählt hat, und die persönlichen Zugangsdaten eines Teammitglieds nennen hier ihre persönliche Wallet, selbst wenn ein Team mit Guthaben geöffnet ist. Nur zusammen mit `denied_reason` vorhanden. **Felder**

id

string

Die ID des Cloud-Workspace. Bei der Legacy-Rail nicht vorhanden.

type

string

erforderlich

`personal` oder `team`. Ein offener String: Behandeln Sie jeden anderen Wert als persönlich.

rail

string

`legacy`, wenn der Aufruf dem Metronome-Kunden des Aufrufers aus der Zeit vor Workspaces anstelle eines Cloud-Workspace in Rechnung stellt; dieser Kunde hat keine Workspace-ID. Bei einem Cloud-Workspace nicht vorhanden.

### RouterChargesOnPolicyRejection

Ob eine Ablehnung wegen der Inhaltsrichtlinien für dieses Modell berechnet wird. Behandeln Sie einen unbekannten Wert als möglicherweise berechnet. Typ: `string`

### RouterCostEstimate

Eine Vorab-Schätzung der Kosten dieses Aufrufs in US-Dollar, die vor dem Absenden zu Comfys Standardlistenpreis berechnet wird, oder bei einem Modell, das mit den vom Anbieter gemeldeten Kosten abgerechnet wird, aus der veröffentlichten Preisliste des Anbieters. In diesem vom Anbieter gemeldeten Fall wird `source: exact` nur für eine kleine Gruppe von Modellen mit Opt-in zurückgegeben, und nur, wenn die veröffentlichte Preisliste den Wert vollständig bestimmt (jedes preisbestimmende Feld wurde angegeben oder auf einem Standardwert belassen, der ihn nicht ändern kann); jedes andere vom Anbieter gemeldete Angebot ist `estimated`, einschließlich einiger, die die Liste vollständig bestimmen würde. In beiden Fällen wird der Lauf weiterhin mit dem Betrag abgerechnet, den der Anbieter nach Abschluss meldet, niemals mit dem genannten Wert wörtlich. Sie spiegelt keine Vertrags- oder kundenspezifischen Tarife wider: Ein Workspace mit ausgehandelten Preisen wird zum Listenpreis angeboten und zum Vertragstarif abgerechnet, und `source: exact` bedeutet dann exakt zum Listenpreis, nicht die Abbuchung dieses Workspace. Es ist nicht die endgültige Abbuchung: Die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsdaten Ihres Workspace ist der Betrag, den Sie zahlen. `X-Comfy-Credits-Used`, nach dem Lauf gemeldet, ist ein gerundeter nachträglicher Wert und keine Quittung. `source` gibt an, wie sehr dem Wert zu trauen ist: `exact` enthält `amount`; `free` enthält `amount` “0” (die Tarifkarte bepreist diese Anfrage mit null); `estimated` enthält `min_amount` und `max_amount` und kein `amount`; `unknown` enthält keines von beiden und einen `reason`. Fehlt `amount`, ist das niemals als kostenlos zu verstehen. Keine Preisgarantie: Siehe `pricing_as_of`. **Felder**

source

string

erforderlich

`exact` | `estimated` | `free` | `unknown`; behandeln Sie jeden anderen Wert als `unknown`. `exact` und `estimated` kennzeichnen beide eine Schätzung; keiner davon ist die endgültige Abbuchung. `free` bedeutet, dass die Tarifkarte diese Anfrage mit null bepreist, daher ist `amount` “0”. `unknown` enthält keinen Wert.

currency

string

erforderlich

Immer `USD`.

amount

string

Die geschätzten Kosten in Dollar als Dezimalzeichenfolge, z. B. “0.04”, mit bis zu 8 Dezimalstellen und ohne Exponent. Ein abrechenbarer Sub-Cent-Preis wird niemals als “0” dargestellt; nur ein `free`-Angebot lautet “0”. Nur vorhanden, wenn `source` `exact` oder `free` ist. Nicht die endgültige Abbuchung: Maßgeblich ist die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsdaten Ihres Workspace.

min_amount

string

Das untere Ende der Schätzung in Dollar als Dezimalzeichenfolge. Es ist eine Schätzung und keine garantierte Untergrenze: Ein Aufruf kann niedriger abgerechnet werden, beispielsweise wenn der Anbieter weniger zurückgibt, als die Anfrage verlangt hat (etwa keine Bilder), wenn die Schätzung ein typischer Preis ist, der aus früheren Aufrufen gelernt wurde, oder wenn der Preis nicht gleichmäßig mit der angeforderten Menge steigt. Nur vorhanden, wenn `source` `estimated` ist.

max_amount

string

Das obere Ende der Schätzung in Dollar als Dezimalzeichenfolge. Es ist eine Schätzung und keine garantierte Obergrenze: Ein Aufruf kann höher abgerechnet werden, beispielsweise wenn der Anbieter mehr zurückgibt, als angefordert wurde (etwa mehr Bilder als verlangt), wenn die Schätzung aus früheren Aufrufen gelernt wurde, oder wenn der Preis nicht gleichmäßig mit der angeforderten Menge steigt. Nur vorhanden, wenn `source` `estimated` ist.

amount_cents

number

Derselbe Wert in US-Cent, ungerundet, für Berechnungen. Vorhanden zusammen mit `amount`.double

min_amount_cents

number

`min_amount` in US-Cent, ungerundet. Vorhanden zusammen mit `min_amount`.double

max_amount_cents

number

`max_amount` in US-Cent. Vorhanden zusammen mit `max_amount`.double

credits

number

`amount` in Comfy Credits mit der Plattformumrechnung ($1 = 211 Credits), auf 2 Dezimalstellen gerundet: der Wert, den `X-Comfy-Credits-Used` für ein `exact`-Angebot von mindestens 0,005 Credits tragen soll (darunter behält der Header bis zu 6 Dezimalstellen, sodass er dort einen Wert ungleich null enthalten kann, wo hier `0` steht). Dieser Header ist ein gerundeter nachträglicher Wert und keine Quittung; die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsdaten Ihres Workspace ist endgültig.double

provider

string

erforderlich

Der Anbieter-Teil, für den dieses Angebot gilt. Bei einem Absenden in der Warteschlange ist es der Teil, der ausgeführt wird. Wenn der Aufrufer keinen `model_provider` angegeben hat, wählt Comfy Router den ausführenden Anbieter aus; dieser Wert kann dann `comfy` sein (Comfy Router hat den Teil ausgewählt) und nicht der Name eines bestimmten Anbieters.

model

RouterModelId

erforderlich

Eine kanonische Comfy Router Modell-ID, `{provider}/{model}`, genau der Wert, der das Modell bei `POST /v2/models/{provider}/{model}` adressiert, sodass ein Aufrufer sie in diesen Pfad interpolieren kann, ohne sie aus etwas anderem abzuleiten. Ihr `pattern` ist `RouterProviderSegment` und `RouterModelSegment`, verbunden durch ein einzelnes `/`, und `maxLength` ist deren Summe plus dieses Trennzeichen.Typ: `RouterModelId`, Modell-ID, z. B. `anthropic/claude-opus-4-6`, bis zu 193 Zeichen

pricing_as_of

string

erforderlich

Wann die Tarifkarte abgerufen wurde, anhand derer dieses Angebot bepreist wurde. Die Schätzung ist keine Preisgarantie: Der Lauf wird zu den Tarifen abgerechnet, die gelten, wenn er tarifiert wird, nicht in diesem Moment. Ein `estimated`-Angebot aus der veröffentlichten Preisliste des Anbieters (ein Modell, das mit den vom Anbieter gemeldeten Kosten abgerechnet wird) trägt stattdessen das Datum, an dem die Liste gelesen wurde. Ein Angebot, dessen abgerechnete Menge aus einem veröffentlichten Anbieterplan vorhergesagt und dann anhand der Tarifkarte bepreist wird, trägt den älteren der beiden Zeitpunkte aus dem Lesedatum dieses Plans und dem Abrufzeitpunkt der Karte, und zwar für eine `exact`\- und eine `estimated`-Antwort gleichermaßen (ein Modell, das mit den vom Anbieter gemeldeten Credits abgerechnet wird, ist der `estimated`-Fall). Wann immer keine Tarifkarte gelesen wurde (`reason: pricing_unavailable`, `byok` oder ein `not_quotable`-Aufruf, der anhand keiner Karte bepreist werden kann), ist dies der Zeitpunkt, zu dem das Angebot beantwortet wurde.date-time

reason

string

Nur vorhanden, wenn `source` `unknown` ist: `not_quotable` (der Router kann diesen Aufruf vor der Ausführung nicht bepreisen: Sein Preis hängt davon ab, was der Anbieter zurückmeldet, oder der Body begrenzt keine abgerechnete Menge), `unpriced_model` (die Tarifkarte bepreist diese Anfrage nicht), `byok` (nur beim Absenden in die Warteschlange: der Lauf verwendet Ihren eigenen Anbieterschlüssel, daher rechnet Comfy nichts dafür ab) oder `pricing_unavailable` (nur beim Absenden in die Warteschlange: die Tarifkarte konnte beim Annehmen der Anfrage nicht gelesen werden; dies ist vorübergehend, und der Lauf wird trotzdem wie üblich abgerechnet). Behandeln Sie jeden anderen Wert als `not_quotable`.

warnings

array of RouterWarning

Nicht blockierende Hinweise dazu, wie die Eingänge dieser Anfrage kombiniert werden. Wird weggelassen, wenn keine vorhanden sind oder wenn die Prüfung deaktiviert ist. Wird nur in der Antwort der Schätzroute selbst gesetzt; ein Absenden über die Warteschlange gibt sie neben seinem `estimate` zurück.Typ: Array von `RouterWarning`

### RouterErrorResponse

Fehler-Body für Authentifizierung, Zugriff, Modellabfrage, Kontingent und Transportfehler des Anbieters. **Felder**

detail

string

erforderlich

Für Menschen lesbare Beschreibung des Fehlers, die einem Endbenutzer sicher angezeigt werden kann. Wird nicht maschinell ausgewertet: Verzweigen Sie stattdessen anhand von `error_type`. Bei `model_not_found` für ein zurückgezogenes Modell lautet `detail` `<id> was retired on <YYYY-MM-DD>; use <successor>`, wenn ein Nachfolger verzeichnet und für den Aufrufer sichtbar ist, andernfalls nur `<id> was retired on <YYYY-MM-DD>`, statt der üblichen Vorschlagsliste. Ein hier genannter Nachfolger ist immer eine aktive Katalog-ID, auf die der Aufruf umgelenkt werden kann. Ein Modell, dessen Abschaltdatum noch in der Zukunft liegt, ist nicht zurückgezogen: Es bleibt unter `GET /v2/models` aufgeführt und bis zu diesem Datum ausführbar. Wie der Rest von `detail` dient diese Formulierung zur Zurückziehung nur der Anzeige und trägt keine Kompatibilitätsgarantie. Zwei dokumentierte Ausnahmen von der Regel zur nicht maschinellen Auswertung: Bei `POST /v2/models/{provider}/{model}` wird der `409` für drei unabhängige Bedingungen beantwortet, die sich denselben `invalid_input`-Bucket teilen, und nur `detail` trennt sie: Ein `detail`, das mit „this request’s `image` selects the edit operation“ beginnt, ist die Ablehnung des Multipart-`model_provider`, und ein `detail`, das mit `this request resolved a BYOK credential` beginnt, ist die BYOK-`model_provider`-Ablehnung; keine der beiden verschwindet mit einem neuen `Idempotency-Key`. Jeder andere `invalid_input`-`409` auf dieser Route ist der Konflikt beim Idempotency-Key. Beide Präfixe sind stabile Vertragsbestandteile und dürfen abgeglichen werden. An keiner anderen Stelle bietet die Verzweigung anhand von `detail` eine Kompatibilitätsgarantie.

error_type

RouterErrorType

erforderlich

Grober, maschinenlesbarer Bucket für einen Router-Fehler, gespiegelt im Antwortheader `X-Comfy-Error-Type`, damit ein Aufrufer verzweigen kann, ohne den Body auszuwerten. Die Menge ist auf sechsundzwanzig Werte geschlossen: die sieben Buckets auf Anfrageebene `invalid_input`, `content_policy_violation`, `provider_error`, `provider_timeout`, `insufficient_credits`, `budget_exceeded` und `model_not_found`, hinzu kommen die Transport-Buckets `unauthorized`, `forbidden`, `concurrency_limit_exceeded`, `client_disconnected`, `internal_error`, `deadline_exceeded`, `not_enabled`, `service_unavailable`, `budget_check_unavailable`, `rate_limited`, `cancelled`, `queue_timeout`, `request_not_found`, `queue_backlog_full` und `result_expired`, sowie die Anfrage-Buckets `byok_credential_rejected`, `no_output`, `persist_outputs_forbidden` und `persist_outputs_save_failed`. Der letzte Wert wird nur zurückgegeben, wenn Sie eine Anfrage nachschlagen, und zwar als `asset_save_error_type`, niemals in der Antwort auf den Lauf selbst. Geschlossen beschreibt die Menge in der heutigen Dokumentation, nicht eine dauerhaft gültige Grenze: Es wird erwartet, dass die Menge wächst. Deshalb ist dies bewusst eine einfache Zeichenkette und kein `enum`; ein Client muss einen unbekannten Wert daher wie `internal_error` behandeln, statt erschöpfend über die obige Liste zu verzweigen und bei der nächsten Ergänzung zu brechen.Typ: `RouterErrorType`

upstream_detail

string

Ein begrenzter, bereinigter Grund für eine `invalid_input`-Ablehnung oder der Moderationssatz des Anbieters für eine `content_policy_violation`. Auf der synchronen Route ist er der Grund, den der Modellanbieter angegeben hat, und er ist nur vorhanden, wenn `X-Comfy-Upstream-Status` ein `4xx` oder `2xx` des Anbieters ist und eine der beiden folgenden Bedingungen zutrifft. Entweder ist `error_type` gleich `invalid_input`, das heißt, der Anbieter hat die Anfrage als fehlerhaft abgelehnt und den Grund genannt, oder `error_type` ist `content_policy_violation` und die Ablehnung des Anbieters ist einer aus einer festen Menge von Moderationssätzen, die Router erkennt, etwa `Azure MAI blocked this request through content moderation.`. Bei Gemini ist er, wenn Googles Ablehnungstext keiner ist, den Router erkennt, eine Bezeichnung, die Googles Grund nennt, etwa `Google finish reason: IMAGE_SAFETY.` oder `Google block reason: PROHIBITED_CONTENT.`. Router gibt niemals den Freitext einer Ablehnung weiter. Meist ist dieser Status ein `4xx`; bei einem Anbieter, der eine abgelehnte Generierung in einem Erfolgs-Envelope meldet, ist er ein `2xx` (eine fehlgeschlagene Task-Abfrage bei BytePlus ist HTTP `200` mit dem Grund im Body). Router liest den Grund nur bei einigen Anbietern, daher sollten Sie anhand seines Vorhandenseins verzweigen. Bei jedem anderen Fehler fehlt er, einschließlich `5xx` des Anbieters, Transportfehlern, anderen Inhaltsrichtlinien-Ablehnungen und jeder Ablehnung, die Router selbst ausgesprochen hat; er spiegelt den Header `X-Comfy-Upstream-Detail`. Der Collect in der Warteschlange (`GET /v2/models/{provider}/{model}/requests/{request_id}`) für einen Lauf, der mit `invalid_input` oder `content_policy_violation` geendet hat, trägt denselben Grund in diesem Feld bei jedem Collect, solange die Anfrage aufbewahrt wird, und die Statusabfrage trägt ihn als `RouterQueueStatusFields.upstream_detail`. Eine Anfrage aus einem Workspace mit Null-Datenaufbewahrung ist die Ausnahme: Ihr erster Collect löscht den Grund, sodass ein späterer Collect oder eine Statusabfrage dieselbe `error_type` (und beim Collect `detail`) ohne ihn beantwortet. Diese Abfragen senden keinen der beiden Header. Der Collect in der Warteschlange verwendet dieses Feld auch für Routers eigenen Grund, wenn Router die Anfrage abgelehnt hat, bevor er sie an den Anbieter gesendet hat, und den Grund in einem Satz angeben kann; die synchrone Route beantwortet ihn in `detail`. Eine Ablehnung, die einzelne Felder nennt, trägt keinen.

refusal_subject

string

Welche Eingabe oder Ausgabe eine Ablehnung wegen der Inhaltsrichtlinie betraf, als geschlossenes Vokabular der Router-Ebene: `input`, `output`, `input_text`, `input_image`, `input_video`, `input_audio`, `output_text`, `output_image`, `output_video`, `output_audio`. Die reinen Werte `input` / `output` benennen die Seite, wenn der Anbieter keine Modalität genannt hat. Nur vorhanden, wenn `error_type` `content_policy_violation` ist und der Anbieter das abgelehnte Subjekt mit einem maschinenlesbaren Code benannt hat; andernfalls nicht gesetzt. Niemals Anbietertext. Heute benannt für Ablehnungen von BytePlus, Runway, BFL, Gemini, Veo, Vertex, xAI und Wan sowie für Gemini-Ablehnungen der Nano-Banana-Zweige des MiniMax Routers; bei einem Anbieter, dessen Ablehnung nicht angibt, um welche Seite es ging, bleibt es nicht gesetzt. Das Abrufen des Ergebnisses einer Anfrage in der Warteschlange nennt es ebenfalls, außer bei BytePlus, dessen Ablehnungen in der Warteschlange es nicht setzen. Es spiegelt den Header `X-Comfy-Refusal-Subject`.

refusal_category

string

Warum eine Ablehnung wegen der Inhaltsrichtlinie ausgelöst wurde, als geschlossenes Vokabular der Router-Ebene: `real_person`, `copyright`, `sexual`, `violence`, `minor_safety`. Nur vorhanden, wenn `error_type` `content_policy_violation` ist und der Anbieter den Grund mit einem maschinenlesbaren Code benannt hat; andernfalls nicht gesetzt, auch bei einer generischen Ablehnung, die keinen Grund nennt. Niemals Anbietertext. Heute benannt für BytePlus-Ablehnungen (`.PrivacyInformation` ist `real_person`, `.PolicyViolation` ist `copyright`) und Wan-Ablehnungen (`FaceDetectionSuspect` ist `real_person`, `IPInfringementSuspect` ist `copyright`); `sexual`, `violence` und `minor_safety` sind für Anbieter reserviert, deren Codes sie benennen. Wird auf der synchronen Route und beim Abrufen des Ergebnisses einer Anfrage in der Warteschlange gesendet, und nur, sofern das Deployment es aktiviert. Wenn vorhanden, endet `detail` meist mit einem Satz, der den Grund nennt, aber ein spezifischerer Router-Satz kann ihn ersetzen; lesen Sie den Grund daher aus diesem Feld und nicht aus `detail`. Es spiegelt den Header `X-Comfy-Refusal-Category`.

budget

RouterSpendBudgetDetail

Das aufgebrauchte Budget. Kennungen, Modus und Beträge sind für Workspace-Inhaber sichtbar.Typ: `RouterSpendBudgetDetail`

blocking_budgets

array of RouterSpendBudgetDetail

Alle aufgebrauchten harten Budgets, sichtbar für den Workspace-Inhaber.Typ: Array von `RouterSpendBudgetDetail`

denied_reason

string

Die Richtlinien-Verzweigung der Abrechnung bei der Ablehnung von Ausgaben für einen Partner-Node: `no_funds`, wenn das abgerechnete Wallet leer ist, `unspecified`, wenn der Aufruf abgelehnt wurde, ohne dass eine Guthabenprüfung dies bestätigt. Nur vorhanden, wenn `error_type` `insufficient_credits` ist und das Deployment Wallet-Fakten meldet; andernfalls nicht gesetzt. Ein maschinenlesbarer Code, kein Anzeigetext: Zeigen Sie `detail` an und verzweigen Sie anhand dieses Feldes.

billed_workspace

RouterBilledWorkspace

Das Wallet, das ein abgelehnter Aufruf belastet hätte, im Feld `RouterErrorResponse.billed_workspace`. Beantwortet die Frage „Welches Wallet ist leer?“: Es ist nicht unbedingt der Workspace, den die UI des Aufrufers derzeit ausgewählt hat, und die persönlichen Zugangsdaten eines Teammitglieds nennen hier dessen persönliches Wallet, selbst wenn gerade ein Team mit Guthaben geöffnet ist. Nur zusammen mit `denied_reason` vorhanden.Typ: `RouterBilledWorkspace`

credential_kind

string

Wie sich die abgelehnte Anfrage authentifiziert hat: `personal_api_key`, `team_api_key`, `personal_session` oder `team_session`. Beantwortet die Frage „Auf welche Zugangsdaten wechsle ich, um das andere Wallet abzurechnen?“ Es ist keine Berechtigung und gewährt keine Rechte. Nur zusammen mit `denied_reason` vorhanden.

### RouterErrorType

Maschinenlesbare Fehlerkategorie des Routers, die auch im Header `X-Comfy-Error-Type` gesendet wird. Typ: `string`

### RouterGenerationAnswers

Die Fragen, die ein Aufrufer zu einer Generierung stellt, beantwortet zum Zeitpunkt dieses Abrufs. **Felder**

still_running

boolean

erforderlich

Beantwortet „Läuft es noch?“. Wahr, bis `status` `COMPLETED` ist. Falsch nach einem Abbruch, selbst wenn der Anbieter bereits gestartet ist und weiterhin berechnet.

retrievable

boolean

erforderlich

Beantwortet „Kann ich das Ergebnis jetzt abrufen?“. Wahr, wenn das Ergebnis gespeichert ist und `response_url` es zurückgeben würde. Falsch, solange die Anfrage läuft, nach einem Fehler, der kein Ergebnis hinterlassen hat, sobald das Ergebnis abgelaufen oder gelöscht wurde (`response_url` antwortet dann mit `410`), und bei einem synchronen Lauf, dessen Ergebnis seine eigene Antwort war. Der Wert wird aus dem Datensatz der Anfrage gelesen; daher kann `response_url` im seltenen Fall, dass eine gespeicherte Datei verloren gegangen ist, immer noch `410` antworten, wenn dieser Wert wahr ist.

retry_submit

RouterGenerationRetrySubmit

erforderlich

Beantwortet „Was passiert, wenn ich erneut absende?“. `same_key_replays`: Wenn Sie dieselbe Anfrage erneut mit ihrem ursprünglichen `Idempotency-Key` senden, wird diese Generierung zurückgegeben; ein anderer Schlüssel oder kein Schlüssel startet eine neue. `always_new_generation`: Comfy speichert keinen Schlüssel für diese Anfrage, weil keiner gesendet wurde oder er nach dem Aufbewahrungsfenster freigegeben wurde, sodass jede Übermittlung eine neue startet. `not_recorded`: ein synchroner Lauf, dessen Datensatz nicht angibt, ob er mit einem Schlüssel gesendet wurde.Typ: `RouterGenerationRetrySubmit`

retry_creates_billable_generation

RouterGenerationRetryBilling

erforderlich

Beantwortet „Würde ein erneutes Absenden eine weitere Generierung kosten?“, und zwar für jede Möglichkeit. Wahr bedeutet, dass eine neue Generierung startet und wie jede andere abgerechnet wird.Typ: `RouterGenerationRetryBilling`

charge

RouterGenerationChargeState

erforderlich

Beantwortet „Wurde ich belastet?“. Immer vorhanden. `pending` bei jeder Anfrage, die noch läuft und nicht bereits `charged` oder `unknown` ist; `unknown` bei einer abgeschlossenen ohne Abrechnungsdatensatz.Typ: `RouterGenerationChargeState`

### RouterGenerationChargeState

Ob die Generierung abgebucht wurde. `charged` \- die Abrechnung hat die Abbuchung akzeptiert; sie ist endgültig. `not_charged` \- Comfy hat nichts abgebucht, was auch einen Lauf mit dem eigenen Anbieterschlüssel des Aufrufers einschließt. `pending` \- noch nicht abgerechnet; lesen Sie später erneut. `unknown` \- die Abbuchung konnte nicht bestätigt werden; sie kann noch `charged` werden, daher dürfen Sie sie nicht als kostenlos interpretieren. Typ: `string`

### RouterGenerationCompletionOutcome

Beantwortet die Frage: „Wie ist es ausgegangen?“. `timed_out` bedeutet, dass die Anfrage über ihr Limit hinaus in der Warteschlange gewartet hat; jeder andere Fehler, einschließlich eines Anbieters, der zu lange gebraucht hat, gilt als `failed`. Der konkrete Grund ist `error_type`. Typ: `string`

### RouterGenerationLifecycle

Ein unabhängiger Datensatz pro Schritt einer Generierung. Jedes Feld wird geschrieben, wenn dieser Schritt stattfindet, und nie aus einem anderen abgeleitet. Ein fehlendes Feld bedeutet daher „nicht aufgezeichnet“ und nicht „nicht passiert“: Anfragen, die gestellt wurden, bevor es diese Datensätze gab, lassen einige davon vermissen, obwohl sie abgeschlossen wurden. **Felder**

accepted_at

string

Beantwortet die Frage „Hat Comfy meine Anfrage angenommen, und wann?“: wann die Anfrage angenommen wurde.date-time

dispatched_at

string

Beantwortet die Frage „Wurde sie an den Modellanbieter gesendet?“: wann Comfy sich zuletzt verbindlich dazu entschieden hat, den Anbieter aufzurufen. Fehlt, solange die Anfrage in der Warteschlange wartet, und bei einer Anfrage, die endete, bevor ein Anbieter aufgerufen wurde.date-time

completed_at

string

Beantwortet die Frage „Wann wurde sie fertiggestellt?“: wann die Anfrage endete, ob erfolgreich oder nicht.date-time

completion_outcome

RouterGenerationCompletionOutcome

Beantwortet die Frage „Wie endete sie?“. `timed_out` bedeutet, dass die Anfrage über ihre Frist hinaus in der Warteschlange wartete; jeder andere Fehler, einschließlich eines Anbieters, der zu lange brauchte, ist `failed`. Der konkrete Grund ist `error_type`.Typ: `RouterGenerationCompletionOutcome`

stored_at

string

Beantwortet die Frage „Hat Comfy das Ergebnis gespeichert?“: wann das Ergebnis zum ersten Mal gespeichert wurde. Es sagt nicht aus, dass das Ergebnis noch vorhanden ist; das tut `answers.retrievable`.date-time

delivered_at

string

Beantwortet die Frage „Wurde mir das Ergebnis gesendet?“: wann Comfy das Ergebnis erstmals ohne Fehler an einen Aufrufer geschrieben hat. Es kann nicht zeigen, dass der Aufrufer es erhalten hat.date-time

collected_at

string

Beantwortet die Frage „Hat das Ergebnis jemand abgeholt?“: wann das Ergebnis zum ersten Mal von `response_url` dieser Anfrage abgerufen wurde. Fehlt bei einem synchronen Lauf immer.date-time

charged_at

string

Beantwortet die Frage „Wann wurde ich belastet?“: wann die Abrechnung die Abbuchung angenommen hat. Nur vorhanden, wenn `charge_state` den Wert `charged` hat.date-time

charge_state

RouterGenerationChargeState

Was die Abrechnung bisher aufgezeichnet hat. Fehlt, wenn noch nichts aufgezeichnet wurde; `answers.charge` macht daraus eine Antwort, die immer vorhanden ist.Typ: `RouterGenerationChargeState`

### RouterGenerationRetryBilling

Beantwortet die Frage „Würde eine erneute Übermittlung eine weitere Generierung kosten?“, und zwar für jede Möglichkeit, dies zu tun. Wahr bedeutet, dass eine neue Generierung startet und wie jede andere abgerechnet wird. **Felder**

same_idempotency_key

boolean

Für dieselbe Anfrage, die erneut mit ihrem ursprünglichen `Idempotency-Key` gesendet wird. Fehlt, wenn `retry_submit` `not_recorded` ist.

new_idempotency_key

boolean

erforderlich

Für eine Übermittlung mit einem anderen `Idempotency-Key` oder ohne einen solchen. Immer wahr.

### RouterGenerationRetrySubmit

Beantwortet die Frage „Was passiert, wenn Sie erneut absenden?“. `same_key_replays`: Wenn Sie dieselbe Anfrage erneut mit ihrem ursprünglichen `Idempotency-Key` senden, wird diese Generierung zurückgegeben; ein anderer Schlüssel oder kein Schlüssel startet eine neue. `always_new_generation`: Comfy hat keinen Schlüssel für diese Anfrage, weil keiner gesendet wurde oder er nach Ablauf des Aufbewahrungsfensters freigegeben wurde, sodass jedes Absenden eine neue startet. `not_recorded`: ein synchroner Lauf, dessen Aufzeichnung nicht angibt, ob er mit einem Schlüssel gesendet wurde. Typ: `string`

### RouterModelBilling

Abrechnungsverhalten, das Sie vor dem Aufrufen eines Modells prüfen sollten. Es enthält keine Preise oder Angaben zur Nutzung. **Felder**

charges_on_policy_rejection

RouterChargesOnPolicyRejection

erforderlich

Ob ein Aufruf, den dieses Modell aus Gründen der Inhaltsrichtlinie ablehnt, beim Aufrufer dennoch abgebucht wird. Anbieter unterscheiden sich, der Unterschied ist zum Zeitpunkt des Aufrufs nicht erkennbar, und ein Benutzer, der für denselben Aufruf einen Fehler und eine Abbuchung sieht, hat keine Möglichkeit, dies zu wissen. Deshalb wird es pro Modell vor dem Aufruf angegeben, statt es anbieterspezifischem Erfahrungswissen zu überlassen. Wenn der Wert `yes` ist, kann ein Fehler `content_policy_violation` auf der synchronen Route `X-Comfy-Credits-Used` enthalten: Das ist dann der Fall, wenn der Anbieter die generierte Ausgabe des Modells abgelehnt und Comfy die Nutzung für diese abgelehnte Generierung aufgezeichnet hat; der Header gibt dann diese Menge an. Eine Wiederholung derselben Ablehnung mit demselben Schlüssel (`Idempotent-Replayed: true`) nennt erneut dieselbe Menge und wird nicht erneut abgebucht. Eine Ablehnung auf der Eingabeseite enthält ihn nicht; eine Ablehnung ohne diesen Header wird nicht ausgewiesen und ist kein Beweis dafür, dass sie kostenlos war.Typ: `RouterChargesOnPolicyRejection`

### RouterModelDetail

Details pro Modell für ein Comfy Router-Modell: alles, was das Kataloglisting dafür meldet, sowie die modellspezifischen Felder, die nur die Einzelmodell-Route enthält. Setzt sich zusammen aus `RouterModelListEntry`, `RouterModelDetailFields`. Typ: `object`

### RouterModelDetailFields

Optionale Felder, die vom Endpunkt für Modelldetails zurückgegeben werden. **Felder**

input_schema_url

string

URL des OpenAPI-Dokuments dieses Modells, einschließlich seiner Eingabe- und Ausgabeschemata.HTTPS-URL, z. B. `https://api.comfy.org/v2/models/bfl/flux-2-pro/openapi.json`, bis zu 2048 Zeichen

### RouterModelId

Die Modell-ID, die in `POST /v2/models/{provider}/{model}` verwendet wird. Typ: `string`. Modell-ID, z. B. `anthropic/claude-opus-4-6`, bis zu 193 Zeichen

### RouterModelInput

Das Eingabeobjekt für das Modell. Lesen Sie im OpenAPI-Dokument des ausgewählten Modells nach, welche Felder und Validierungen gelten. Typ: `object`

### RouterModelInputSchemaDocument

Ein eigenständiges OpenAPI-Dokument für die Eingaben und Ausgaben eines Modells. Typ: `object`

### RouterModelListEntry

Die ID eines Modells und seine Abrechnungsdaten. **Felder**

id

RouterModelId

erforderlich

Eine kanonische Comfy Router Modell-ID, `{provider}/{model}`. Genau der Wert, der das Modell unter `POST /v2/models/{provider}/{model}` adressiert, sodass ein Aufrufer ihn in diesen Pfad interpolieren kann, ohne ihn aus etwas anderem neu ableiten zu müssen. Ihr `pattern` besteht aus `RouterProviderSegment` und `RouterModelSegment`, verbunden durch einen einzelnen `/`, und `maxLength` ist ihre Summe plus dieses Trennzeichen.Typ: `RouterModelId`. Modell-ID, z. B. `anthropic/claude-opus-4-6`, bis zu 193 Zeichen

provider

RouterProviderSegment

erforderlich

Das Segment `provider` in Kleinbuchstaben der kanonischen Modell-ID `{provider}/{model}`, also der Partner, dessen Modell adressiert wird. Der `provider`-Pfadparameter der Aufrufroute und das `provider`-Feld eines Katalogeintrags verweisen beide auf dieses eine Schema. Dadurch wird verhindert, dass die aufgeführten IDs und die akzeptierten IDs auseinanderdriften.Typ: `RouterProviderSegment`. Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Das Segment `model` in Kleinbuchstaben der kanonischen Modell-ID `{provider}/{model}`, also das Modell, das innerhalb dieses Anbieters ausgeführt wird. Es wird sowohl vom `model`-Pfadparameter der Aufrufroute als auch vom `model`-Feld eines Katalogeintrags verwendet, aus demselben Grund wie `RouterProviderSegment`, damit nichts auseinanderdriftet.Typ: `RouterModelSegment`. Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

billing

RouterModelBilling

erforderlich

Abrechnungsdaten pro Modell, die ein Aufrufer vor dem Aufruf benötigt, keine Preise. Nutzungs- und Kostenwerte erscheinen hier nie.Typ: `RouterModelBilling`

schema_etag

string

Der aktuelle starke `ETag` des Dokuments `GET /v2/models/{provider}/{model}/openapi.json` dieses Modells. Senden Sie ihn bei diesem Lesezugriff als `If-None-Match`, um ein `304` zu erhalten, solange das Schema unverändert ist, oder vergleichen Sie ihn mit dem zuletzt gesehenen Wert, um zu erkennen, welche Modelle ihre Schemas geändert haben, ohne jedes Dokument abzurufen. Er fehlt, wann immer dieser Lesezugriff für diesen Aufrufer in diesem Moment nicht mit `200` antworten würde: Der Schema-Dienst ist nicht verfügbar, das Dokument des Modells kann nicht gerendert werden, oder das Modell war für diesen Aufrufer nicht mehr verfügbar, während die Antwort erstellt wurde. Ein fehlendes Tag ist keine Schemaänderung. Lesen Sie das Dokument des Modells erneut, um sein aktuelles Tag zu erfahren.

realtime

RouterModelRealtime

Wie eine Sitzung mit einem Realtime-Modell geöffnet wird. Nur bei Realtime-Modellen vorhanden und bei jedem Modell nicht vorhanden, das über `POST /v2/models/{provider}/{model}` ausgeführt wird: Ein Realtime-Modell wird nicht über diese Route ausgeführt, die seine ID mit `model_not_found` ablehnt. Lesen Sie die Verbindungsdetails hier statt sie im Client aus einer Tabelle der Serving-Anbieter oder Übertragungsformate zusammenzubauen.Typ: `RouterModelRealtime`

### RouterModelListResponse

Eine Seite des Router-Modellkatalogs. **Felder**

data

array of RouterModelListEntry

erforderlich

Die Modelle auf dieser Seite, höchstens `limit` davon.Typ: Array aus `RouterModelListEntry`

has_more

boolean

erforderlich

Ob eine weitere Seite nach dieser existiert. Gehen Sie weiter, solange dies wahr ist; leiten Sie das Ende des Katalogs nicht aus einem kurzen oder leeren `data` ab.

next_cursor

RouterPageCursor

Ein undurchsichtiger Cursor in eine Router-Liste. Er wird vom Server erzeugt und nur unverändert weitergereicht: Er ist kein Offset, keine Modell-ID, nicht geordnet und nicht stabil über Neuerstellungen des Katalogs hinweg. Daher liegen das Parsen, Inkrementieren oder dauerhafte Speichern eines Cursors über den Durchlauf hinaus, aus dem er stammt, außerhalb des Vertrags. Cursor statt Offset, weil der Katalog eine sich bewegende Liste ist: Ein Offset-Durchlauf überspringt oder wiederholt stillschweigend Einträge, wenn während des Durchlaufs Einträge hinzugefügt oder entfernt werden, und ein Aufrufer kann nicht erkennen, dass dies geschehen ist.Typ: `RouterPageCursor`: Undurchsichtiger Cursor, der als `next_cursor` zurückgegeben wird, 1–512 Zeichen

limit

integer

erforderlich

Die tatsächlich ausgelieferte Seitengröße. Ein angeforderter `limit` oberhalb des Maximums wird auf das Maximum begrenzt statt abgelehnt, sodass dieser Wert kleiner sein kann als der angeforderte Wert: Paginieren Sie mit dieser Zahl, nicht mit der von Ihnen gesendeten, sonst gehen Sie von Einträgen aus, die Sie nie erhalten haben.1–100

### RouterModelOutput

Das Ergebnisobjekt des Modells. Lesen Sie im Ausgabe-Schema des ausgewählten Modells nach, welche genaue Form es hat. Typ: `object`

### RouterModelRealtime

So öffnen Sie eine Sitzung mit einem Echtzeitmodell. Nur bei Echtzeitmodellen vorhanden und bei jedem Modell nicht vorhanden, das über `POST /v2/models/{provider}/{model}` läuft: Ein Echtzeitmodell wird nicht über diese Route ausgeführt, die seine ID mit `model_not_found` ablehnt. Beziehen Sie die Verbindungsdetails von hier, statt sie im Client aus einer Tabelle von Serving-Anbietern oder Wire-Formaten zusammenzustellen. **Felder**

connect_url

string

erforderlich

Der Pfad auf demselben Host, der diesen Katalog ausgeliefert hat, der eine Sitzung mit diesem Modell öffnet. Es ist ein Pfad, keine vollständige URL: Übernehmen Sie Schema und Host aus der Basis-URL, mit der `GET /v2/models` gelesen wurde, und verwenden Sie `wss` (oder `ws`) für ein `GET`-WebSocket-Upgrade und behalten Sie `https` für ein `POST` bei. Verwenden Sie ihn unverändert; er benennt bereits die Serving-Route, die Comfy für das Modell gewählt hat, und der Client wird nicht aufgefordert, eine auszuwählen.

method

string

erforderlich

Die HTTP-Methode, mit der `connect_url` aufgerufen wird: `GET` für ein WebSocket-Upgrade, `POST` für eine Route, die eine Sitzung erzeugt oder WebRTC-Signalisierung über HTTP transportiert.

transport

string

erforderlich

Wie die Sitzung läuft. `websocket` \- ein WebSocket, der die Nachrichten der Sitzung transportiert. `websocket_media_frames` \- ein WebSocket, dessen Nachrichten auch Bild- oder Video-Frames transportieren. `webrtc` \- Medien laufen über WebRTC, ausgehandelt entweder über den WebSocket unter `connect_url` (`GET`) oder über HTTP-Signalisierungsaufrufe an ihn (`POST`). `session_post` \- ein `POST`, der eine Sitzung erzeugt und mit den Details zum Beitritt antwortet.

wire_format

string

erforderlich

Die Kodierung der Nachrichten, die der Client auf `connect_url` sendet und empfängt: `json` oder `msgpack`. Bei einer `POST`-Route ist es die Kodierung von Anfrage- und Antworttext.

auth

array of string

erforderlich

Die Möglichkeiten, wie `connect_url` die Anmeldedaten des Aufrufers akzeptiert. `x-api-key` \- ein Comfy API-Schlüssel im Header `X-API-Key`. `comfy-realtime.v1` \- der `Sec-WebSocket-Protocol`-Wert, den der Client anbietet und den das Upgrade auswählt. `comfy-bearer` \- ein Firebase-ID-Token, das als `Sec-WebSocket-Protocol`-Eintrag `comfy-bearer.<token>` neben `comfy-realtime.v1` angeboten wird, für einen Browser, der keine Header auf einem WebSocket setzen kann. Eine Methode, die die Route nicht akzeptiert, wird nicht aufgeführt.

billing_unit

string

erforderlich

Die Einheit, in der eine Sitzung abgerechnet wird. `per_second` \- Sekunden einer offenen Sitzung nach Wanduhrzeit.

max_session_seconds

integer

erforderlich

Die maximale Dauer, die eine Sitzung laufen kann, in Sekunden. Eine Sitzung endet auch früher, wenn das Guthaben des Aufrufers aufgebraucht ist.Mindestens 1

### RouterModelSegment

Der Modellteil einer `{provider}/{model}`-Modell-ID. Typ: `string`: Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

### RouterNativeErrorResponse

Der Fehler-Body der nativen Pass-through-Funktion: `RouterErrorResponse`, wenn die Pass-through-Funktion die Ablehnung ausgelöst hat (`X-Comfy-Error-Type` ist gesetzt), `RouterNativeKlingErrorResponse`, wenn Klings eigener Fehler zurückgegeben wird, andernfalls `RouterNativeGatewayErrorResponse`.

### RouterNativeGatewayError

Die Ablehnung, wenn die Gateway-Prüfung sie als Objekt meldet. **Felder**

message

string

Menschenlesbare Beschreibung der Ablehnung.

code

string

Maschinenlesbarer Ablehnungscode, wenn die Prüfung einen setzt.

type

string

Maschinenlesbarer Ablehnungstyp, wenn die Prüfung einen setzt.

provider

string

Der Anbieter, auf den sich die Ablehnung bezieht, wenn die Prüfung einen nennt.

### RouterNativeGatewayErrorResponse

Der allgemeine Fehler-Body, mit dem eine gemeinsame Gateway-Prüfung beim nativen Passthrough antwortet, bevor die Anfrage ihn erreicht, sowie der Body der `404` bei der Abfrage einer Aufgabe, die der Aufrufer nicht abgesendet hat. Er enthält entweder eine `message` auf oberster Ebene oder ein `error`-Objekt; er hat kein `error_type`, und `X-Comfy-Error-Type` wird nicht gesendet. **Felder**

message

string

Für Menschen lesbare Beschreibung der Ablehnung.

error

RouterNativeGatewayError

Die Ablehnung, wenn die Gateway-Prüfung sie als Objekt meldet.Typ: `RouterNativeGatewayError`

### RouterNativeKlingErrorResponse

Klings eigener Fehler-Body, so zurückgegeben, wie Kling ihn gesendet hat, sobald ein nativer Aufruf Kling erreicht hat. `X-Comfy-Error-Type` wird nicht gesendet. **Felder**

code

integer

Klings Fehlercode.

message

string

Klings menschenlesbare Fehlermeldung.

request_id

string

Klings Request-ID für den fehlgeschlagenen Aufruf.

### RouterPageCursor

Ein opaker Katalog-Cursor. Geben Sie ihn unverändert als `cursor` zurück. Typ: `string`. Opaker Cursor, der als `next_cursor` zurückgegeben wird, 1–512 Zeichen

### RouterProviderSegment

Der Anbieter-Teil einer `{provider}/{model}`-Modell-ID. Typ: `string`. Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen.

### RouterQueueCancelInFlightResponse

**Felder**

request_id

RouterQueueRequestId

erforderlich

Kennung einer einzelnen Router-Anfrage in der Warteschlange: das Handle, über das ein Aufrufer abfragt, abbricht und ein Ergebnis abruft.Typ: `RouterQueueRequestId` — `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, Bis zu 36 Zeichen

status

string

erforderlich

detail

string

Warum der Abbruch abgelehnt wurde.

### RouterQueueCancelResponse

Die Antwort auf eine Abbruchanfrage bei den beiden Status, die eine von dieser Route aufgelöste Anfrage beschreiben: den `202` und den `409`. Eine gemeinsame Body-Form für beide statt einer Erfolgshülle plus einer Fehlerhülle, denn beide treffen dieselbe Aussage: was der Abbruch vorgefunden hat. Ein Client, der pro Statuscode einen anderen Typ parsen muss, gewinnt durch die Aufteilung nichts. **Felder**

request_id

RouterQueueRequestId

erforderlich

Bezeichner einer einzelnen Router-Anfrage in der Warteschlange: die Kennung, über die ein Aufrufer den Status abfragt, die Anfrage abbricht und ein Ergebnis abruft.Typ: `RouterQueueRequestId` — `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, Bis zu 36 Zeichen

status

RouterQueueCancelStatus

erforderlich

Der Zustand, den eine Abbruchantwort meldet. `CANCELLATION_REQUESTED` bestätigt die Abbruchanfrage. `ALREADY_COMPLETED` meldet eine Anfrage in einem Endzustand.Typ: `RouterQueueCancelStatus`

### RouterQueueCancelStatus

Der Status, den eine Antwort auf eine Abbruchanforderung meldet. `CANCELLATION_REQUESTED` bestätigt die Abbruchanforderung. `ALREADY_COMPLETED` meldet eine Anfrage in einem Endzustand. Typ: `string`

### RouterQueuePosition

Wie viele Anfragen zum Zeitpunkt der Erstellung der Antwort in der Warteschlange vor dieser liegen. Null bedeutet, dass diese Anfrage ganz vorne steht. Typ: `integer`, mindestens 0

### RouterQueueRecoveryAsset

Eine Ausgabe der Anfrage, die in Ihrem Workspace gespeichert wurde. **Felder**

asset_id

string

erforderlich

Die ID des Assets in der Cloud-Asset-Bibliothek.

output_index

integer

erforderlich

Welche generierte Ausgabe dies ist, wie in `asset_outputs` beim Statusabruf.

content_url

string

erforderlich

Wo das Asset heruntergeladen werden kann. Senden Sie denselben API-Schlüssel, den Sie hier verwenden; die URL prüft Ihren Zugriff und leitet zu einem kurzlebigen Download-Link weiter.

### RouterQueueRecoveryResponse

Was für eine übermittelte Anfrage jetzt wiederhergestellt werden kann und wo. **Felder**

request_id

RouterQueueRequestId

erforderlich

Bezeichner einer in der Warteschlange stehenden Router-Anfrage: die Kennung, mit der ein Aufrufer den Status abfragt, die Anfrage abbricht und ein Ergebnis abholt.Typ: `RouterQueueRequestId` mit `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

status

RouterQueueStatus

erforderlich

Der Zustand einer in der Warteschlange stehenden Router-Anfrage. Er hat genau drei Werte, und anders als `RouterErrorType` ist dieser ein geschlossenes `enum`, weil die beiden Schemas absichtlich in entgegengesetzte Richtungen geschlossen sind. `RouterErrorType` klassifiziert Fehler, und es wird erwartet, dass seine Wertemenge wächst; ein generierter Client, der einen unbekannten Wert strikt ablehnen würde, würde daher genau dann am härtesten versagen, wenn bereits etwas schiefgegangen ist. Dieser Zustand ist ein Lebenszyklus, und ein Lebenszyklus, dem später ein vierter Zustand hinzugefügt wird, ist eine Breaking Change für jede gegen ihn geschriebene Polling-Schleife, unabhängig davon, ob er als Enum deklariert ist oder nicht. Deshalb ist er als eines deklariert, und die Einschränkung wird dort angegeben, wo ein Client sie sehen kann.Typ: `RouterQueueStatus`

status_url

string

erforderlich

Die Status-URL der Anfrage, dieselbe, die bei ihrer Übermittlung zurückgegeben wurde.

recovery

RouterQueueRecoveryState

erforderlich

Was für die Anfrage jetzt wiederhergestellt werden kann. `in_progress`: Sie ist noch nicht abgeschlossen; fragen Sie ihren Status weiter ab. `available`: Holen Sie es aus `result`, `assets` oder aus beiden. `awaiting_late_result`: Die Anfrage hat ihr Zeitlimit vor weniger als 24 Stunden überschritten, ein spätes Ergebnis ist noch nicht eingegangen, und der Anbieter könnte es noch liefern; prüfen Sie daher später erneut. Eine erneute Übermittlung der Anfrage kann ein zweites Mal berechnet werden. `failed`: Sie endete ohne ein abrufbares Ergebnis, und `error_type` nennt den Grund; ein spät eingegangenes Ergebnis, das aber nicht mehr abgerufen werden kann, wird ebenfalls als `failed` geführt. `expired`: Sie war erfolgreich, aber ihr Ergebnis wird nicht mehr vorgehalten, und kein Ausgang wurde gespeichert.Typ: `RouterQueueRecoveryState`

error_type

RouterErrorType

Nur bei einer `COMPLETED`-Anfrage vorhanden, die nicht erfolgreich war, mit derselben Bedeutung wie beim Lesen des Status. Es kann neben `recovery: available` vorhanden sein: Eine Anfrage, die abgebrochen wurde, nachdem der Anbieter sie bereits ausgeführt und dafür berechnet hatte, behält ihr Ergebnis.Typ: `RouterErrorType`

result

RouterQueueRecoveryResult

Wo das gespeicherte Ergebnis abgeholt werden kann. Nur vorhanden, solange der Abholvorgang es ausliefern kann. Die gespeicherte Datei selbst wird hier nicht geprüft: Fehlt sie, antwortet der Abholvorgang mit `410` und `error_type: result_expired`.Typ: `RouterQueueRecoveryResult`

assets

array of RouterQueueRecoveryAsset

Die Ausgänge dieser Anfrage, die in Ihrem Workspace gespeichert wurden, in der Reihenfolge der Ausgänge. Nicht vorhanden, wenn keine gespeichert wurden. Sie bleiben verfügbar, nachdem das gespeicherte Ergebnis nicht mehr vorhanden ist.Typ: Array aus `RouterQueueRecoveryAsset`

### RouterQueueRecoveryResult

Wo das gespeicherte Ergebnis abgerufen werden kann. Nur vorhanden, solange die Collect-Anfrage es ausliefern kann. Die gespeicherte Datei selbst wird hier nicht geprüft: Fehlt sie, antwortet die Collect-Anfrage mit `410` und `error_type: result_expired`. **Felder**

url

string

erforderlich

Die Collect-URL der Anfrage, dieselbe wie ihre `response_url`.

expires_at

string

Das Ergebnis wird mindestens bis zu diesem Zeitpunkt aufbewahrt; es kann länger abrufbar bleiben. Fehlt der Wert, wenn kein solcher Zeitpunkt zugesichert werden kann, auch nachdem er verstrichen ist; ein fehlender Wert bedeutet daher nicht, dass das Ergebnis unbegrenzt aufbewahrt wird.Datum und Uhrzeit

### RouterQueueRecoveryState

Was für die Anfrage jetzt wiederhergestellt werden kann. `in_progress`: Sie ist noch nicht abgeschlossen; fragen Sie den Status weiter ab. `available`: Rufen Sie es aus `result`, `assets` oder aus beiden ab. `awaiting_late_result`: Bei der Anfrage ist vor weniger als 24 Stunden die Zeit abgelaufen, ein verspätetes Ergebnis ist noch nicht eingegangen und der Anbieter kann es möglicherweise noch liefern; prüfen Sie daher später erneut. Wenn Sie die Anfrage erneut übermitteln, kann dies ein zweites Mal berechnet werden. `failed`: Sie wurde ohne ein abrufbares Ergebnis beendet, und `error_type` nennt den Grund; ein verspätet eingetroffenes Ergebnis, das nicht mehr abgerufen werden kann, wird ebenfalls als `failed` angezeigt. `expired`: Sie war erfolgreich, aber ihr Ergebnis wird nicht mehr vorgehalten und es wurde keine Ausgabe gespeichert. Typ: `string`

### RouterQueueRequestId

Kennung einer einzelnen Router-Anfrage in der Warteschlange: die Referenz, mit der ein Aufrufer den Status abfragt, die Anfrage abbricht und ein Ergebnis abruft. Typ: `string` — `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

### RouterQueueRequestList

Eine Seite der Anfragen des Aufrufers im gewählten `scope`, Neueste zuerst. `next_cursor` ist genau dann vorhanden, wenn eine weitere Seite existiert, und ist die einzige Stoppbedingung für einen Durchlauf. **Felder**

requests

array of RouterQueueRequestSummary

erforderlich

Die Anfragen auf dieser Seite, Neueste zuerst. Leer, wenn keine vorhanden sind.Typ: Array von `RouterQueueRequestSummary`

next_cursor

RouterPageCursor

Ein opaker Cursor in eine Router-Liste. Er wird vom Server erzeugt und ausschließlich unverändert weitergereicht: Er ist kein Offset, keine Modell-ID, nicht sortiert und nicht stabil über Katalog-Neuaufbauten hinweg. Daher liegen das Parsen eines Cursors, das Inkrementieren eines Cursors oder das Persistieren eines Cursors über den Durchlauf hinaus, aus dem er stammt, außerhalb des Vertrags. Cursor statt Offset, weil der Katalog eine bewegliche Liste ist: Ein Offset-Durchlauf überspringt Einträge stillschweigend oder wiederholt sie, wenn Einträge während des Durchlaufs hinzugefügt oder entfernt werden, und ein Aufrufer kann nicht erkennen, dass dies geschehen ist.Typ: `RouterPageCursor`, ein opaker Cursor, zurückgegeben als `next_cursor`, 1–512 Zeichen

### RouterQueueRequestSummary

Ein Eintrag der Anfragehistorie: die Identität und der Status einer Anfrage, die drei URLs, die auf sie verweisen, und der Stand der Speicherung ihrer Ausgänge. Setzt sich zusammen aus `RouterQueueUrls`, `RouterQueueRequestSummaryFields`. Typ: `object`

### RouterQueueRequestSummaryFields

Die Hälfte von `RouterQueueRequestSummary`, die nicht der URL-Block ist. Sie enthält kein `queue_position` (dafür lesen Sie die Status-URL der Anfrage) und niemals die Eingabe der Anfrage oder ihre generierte Ausgabe. **Felder**

request_id

RouterQueueRequestId

erforderlich

Bezeichner einer einzelnen Router-Anfrage in der Warteschlange: die Kennung, über die ein Aufrufer die Anfrage abfragt, abbricht und ein Ergebnis abruft.Typ: `RouterQueueRequestId`; `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

model_id

RouterModelId

erforderlich

Eine kanonische Comfy Router-Modell-ID, `{provider}/{model}`: genau der Wert, der das Modell unter `POST /v2/models/{provider}/{model}` adressiert, sodass ein Aufrufer sie in diesen Pfad interpolieren kann, ohne sie aus irgendetwas anderem neu abzuleiten. Ihr `pattern` ist `RouterProviderSegment` und `RouterModelSegment`, verbunden durch ein einzelnes `/`, und `maxLength` ist deren Summe zuzüglich dieses Trennzeichens.Typ: `RouterModelId`; Modell-ID, z. B. `anthropic/claude-opus-4-6`, bis zu 193 Zeichen

provider

RouterProviderSegment

erforderlich

Kleingeschriebenes `provider`-Segment der kanonischen `{provider}/{model}`-Modell-ID: der Partner, dessen Modell adressiert wird. Der `provider`-Pfadparameter der Aufrufroute und das `provider`-Feld eines Katalogeintrags verweisen beide auf dieses eine Schema, wodurch die aufgeführten IDs und die akzeptierten IDs nicht auseinanderdriften.Typ: `RouterProviderSegment`; Alphanumerischer Slug, z. B. `anthropic`, bis zu 64 Zeichen

model

RouterModelSegment

erforderlich

Kleingeschriebenes `model`-Segment der kanonischen `{provider}/{model}`-Modell-ID: das Modell, das innerhalb dieses Anbieters ausgeführt wird. Wird vom `model`-Pfadparameter der Aufrufroute und vom `model`-Feld eines Katalogeintrags gemeinsam verwendet, aus demselben Grund der Vermeidung von Abweichungen wie bei `RouterProviderSegment`.Typ: `RouterModelSegment`; Alphanumerischer Slug, z. B. `claude-opus-4-6`, bis zu 128 Zeichen

status

RouterQueueStatus

erforderlich

Der Zustand einer Router-Anfrage in der Warteschlange. Er hat genau drei Werte, und anders als `RouterErrorType` ist dieser ein geschlossenes `enum`, weil die beiden Schemas absichtlich in entgegengesetzte Richtungen geschlossen sind. `RouterErrorType` klassifiziert Fehler, und sein Wertevorrat wird voraussichtlich wachsen; ein generierter Client, der eine unbekannte Kategorie hart ablehnen würde, würde daher ausgerechnet dann am härtesten scheitern, wenn bereits etwas schiefgegangen ist. Bei diesem handelt es sich um einen Lebenszyklus, und ein Lebenszyklus, dem später ein vierter Zustand hinzugefügt wird, ist eine Breaking Change für jede dagegen geschriebene Polling-Schleife, ob er nun als Enum deklariert ist oder nicht. Deshalb wird er als Enum deklariert, und die Einschränkung wird dort angegeben, wo ein Client sie sehen kann.Typ: `RouterQueueStatus`

error_type

RouterErrorType

Nur bei einer `COMPLETED`-Anfrage vorhanden, die nicht erfolgreich war, mit derselben Bedeutung wie bei der Statusabfrage.Typ: `RouterErrorType`

enqueued_at

string

erforderlich

Wann die Anfrage in die Warteschlange aufgenommen wurde oder wann ein synchroner Lauf gestartet wurde. Die Liste ist danach sortiert, neueste zuerst.date-time

started_at

string

Wann die Anfrage die Warteschlange verlassen hat und gestartet ist. Fehlt, solange sie das nicht getan hat, und bei einer Anfrage, die vor ihrem Start beendet wurde.date-time

completed_at

string

Wann die Anfrage `COMPLETED` erreicht hat. Fehlt, solange sie diesen Zustand nicht erreicht hat.date-time

recovery_url

string

Wo Sie nachfragen können, was für diese Anfrage noch abgerufen werden kann, ohne etwas auszuführen oder abzurechnen. Fehlt, solange die Ergebniswiederherstellung nicht aktiviert ist, und bei einem synchronen Lauf.

asset_save_status

RouterAssetSaveStatus

erforderlich

Der Stand der Speicherung der Ausgaben dieser Anfrage. Hier immer vorhanden: `not_applicable` bei einer Anfrage, die ohne `persist_outputs: true` gesendet wurde. Der Wert bleibt lesbar, nachdem das gespeicherte Ergebnis abgelaufen ist.Typ: `RouterAssetSaveStatus`

persist_outputs

boolean

erforderlich

Ob die Anfrage mit `persist_outputs: true` gesendet wurde. Immer `true`, wenn `scope` den Wert `saved` hat.

submit_request_id

string

Die `X-Comfy-Request-Id` des Aufrufs, der diese Anfrage erstellt hat. Sie ist nicht die `request_id`, die die URLs der Anfrage verwenden. Fehlt, wenn sie nicht erfasst wurde.

credits_used

string

Was diese Anfrage in Comfy Credits gekostet hat: derselbe Betrag im selben Format wie der Header `X-Comfy-Credits-Used` bei ihrer Statusabfrage. Es ist ein Preis, kein abgerechneter Ledger-Eintrag. Nur bei einer Anfrage vorhanden, die erfolgreich war und deren Kosten bekannt sind. Wenn es fehlt, sind die Kosten nicht bekannt; Fehlen bedeutet niemals, dass die Anfrage nicht berechnet wurde.

asset_save_error_type

RouterErrorType

Warum die Speicherung eines synchronen Laufs `failed` oder `partial` ist, mit derselben Bedeutung wie bei der Statusabfrage.Typ: `RouterErrorType`

failure_stage

string

Wo der Fehler aufgetreten ist, den `asset_save_error_type` benennt, mit derselben Bedeutung wie bei der Statusabfrage.

asset_outputs

array of RouterAssetOutput

Ein Eintrag pro generierter Ausgabe, mit derselben Bedeutung wie bei der Statusabfrage: fehlt oder ist leer, solange `asset_save_status` den Wert `pending` hat.Typ: Array aus `RouterAssetOutput`

assets

array of RouterAsset

Die IDs der Assets, die diese Anfrage gespeichert hat, mit derselben Bedeutung wie bei der Statusabfrage.Typ: Array von `RouterAsset`

### RouterQueueStatus

Der Zustand einer Router-Anfrage in der Warteschlange. Er hat genau drei Werte, und anders als `RouterErrorType` ist dieser hier ein geschlossenes `enum`, weil die beiden Schemas absichtlich in entgegengesetzte Richtungen geschlossen sind. `RouterErrorType` klassifiziert Fehler, und es ist zu erwarten, dass seine Menge wächst. Ein generierter Client, der einen unbekannten Bucket hart ablehnen würde, würde daher genau dann am stärksten versagen, wenn bereits etwas schiefgegangen ist. Bei diesem hier handelt es sich um einen Lebenszyklus, und ein Lebenszyklus, dem später ein vierter Zustand hinzugefügt wird, ist eine Breaking Change für jede gegen ihn geschriebene Polling-Schleife, egal ob er als Enum deklariert ist oder nicht. Deshalb wird er als solcher deklariert, und die Einschränkung wird dort genannt, wo ein Client sie sehen kann. Typ: `string`

### RouterQueueStatusFields

Die Hälfte von `RouterQueueStatusResponse`, die nicht der URL-Block ist: die Identität einer einzelnen Anfrage in der Warteschlange, ihr aktueller Zustand und, wenn dieser Zustand ein Endzustand ist und der Lauf nicht erfolgreich war, die grobe Kategorie, die den Grund angibt, plus bei einem Fehler `invalid_input` oder `content_policy_violation` der bereinigte Grund, sofern einer vorhanden ist. **Felder**

request_id

RouterQueueRequestId

erforderlich

Bezeichner einer einzelnen Router-Anfrage in der Warteschlange: die Kennung, über die ein Aufrufer abfragt, abbricht und ein Ergebnis abholt.Typ: `RouterQueueRequestId`, `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, bis zu 36 Zeichen

status

RouterQueueStatus

erforderlich

Der Zustand einer Router-Anfrage in der Warteschlange. Er hat genau drei Werte, und anders als `RouterErrorType` ist dieser ein geschlossenes `enum`, weil die beiden Schemas absichtlich in entgegengesetzte Richtungen geschlossen sind. `RouterErrorType` klassifiziert Fehler, und es wird erwartet, dass seine Wertemenge wächst. Ein generierter Client, der eine unbekannte Kategorie hart ablehnen würde, würde daher genau dann am stärksten scheitern, wenn bereits etwas schiefgegangen ist. Dieser hier ist ein Lebenszyklus, und ein Lebenszyklus, dem später ein vierter Zustand hinzugefügt wird, ist eine Breaking Change für jede gegen ihn geschriebene Polling-Schleife, unabhängig davon, ob er als Enum deklariert ist oder nicht. Deshalb ist er als ein solches deklariert, und die Einschränkung wird dort angegeben, wo ein Client sie sehen kann.Typ: `RouterQueueStatus`

queue_position

RouterQueuePosition

Wie viele Anfragen in der Warteschlange vor dieser stehen, in dem Moment, in dem die Antwort zusammengestellt wurde. Null bedeutet, dass diese Anfrage vorne steht.Typ: `RouterQueuePosition`, mindestens 0

error_type

RouterErrorType

Nur bei einer `COMPLETED`-Anfrage vorhanden, die nicht erfolgreich war, und trägt dieselbe grobe Kategorie, die der Ergebnisabruf auf `X-Comfy-Error-Type` setzt, wenn er diesen Fehler zurückgibt. Er unterscheidet eine Anfrage in einem Endzustand, die erfolgreich war, von einer, die fehlgeschlagen oder abgebrochen wurde: Für beides gibt es keinen separaten Endstatus. Bei Erfolg fehlt er und ist nicht null, verzweigen Sie daher anhand seines Vorhandenseins.Typ: `RouterErrorType`

upstream_detail

string

Nur bei einer `COMPLETED`-Anfrage vorhanden, deren `error_type` `invalid_input` oder `content_policy_violation` ist und die einen Grund gespeichert hat: derselbe begrenzte, bereinigte Grund, den der Ergebnisabruf in `RouterErrorResponse.upstream_detail` zurückgibt und den auch die synchrone Route für denselben Fehler zurückgibt. Er wird bei jedem Abruf zurückgegeben, solange die Anfrage aufbewahrt wird, mit der Ausnahme, dass eine Anfrage aus einem Workspace ohne Datenaufbewahrung ihn nach ihrem ersten Abruf verwirft. Bei jeder anderen Anfrage fehlt er und ist nicht null, einschließlich Erfolg, jeder anderen Kategorie und einer Ablehnung, die keinen Grund gespeichert hat; verzweigen Sie daher anhand seines Vorhandenseins. Vom Anbieter verfasst (oder die eigene Begründung von Router in einem Satz für eine Ablehnung, die er vor dem Dispatch ausgelöst hat), auf 200 Zeichen begrenzt und von URLs, Hostnamen, E-Mails, Tokens und ID-artigen Werten bereinigt; niemals der rohe Body des Anbieters, sondern ein menschenlesbarer Hinweis und kein maschinell ausgewerteter Wert: Verzweigen Sie stattdessen anhand von `error_type`.

asset_save_status

RouterAssetSaveStatus

Nur bei einer Anfrage vorhanden, die mit `persist_outputs: true` angenommen wurde; bei jeder anderen Anfrage fehlt es und ist nicht null, da diese keine Speicherung angefordert hat und hier nichts zu melden hat. Es und `asset_outputs`/`assets` bleiben lesbar, wenn das gespeicherte Ergebnis einer Anfrage inzwischen abgelaufen ist, einschließlich einer Anfrage, auf die die Abrufroute jetzt mit `410 result_expired` antwortet. So bleibt das Ergebnis einer Speicherung hier sichtbar, nachdem die generierte Ausgabe selbst aus Comfy verschwunden ist. Ein Aufrufer, der die `request_id` nicht mehr hat, findet sie über die Verlaufsliste `GET /v2/models/requests` wieder, die jede mit `persist_outputs: true` gesendete Anfrage mit denselben Feldern auflistet. Eine Speicherung, die `failed` oder `partial` ist, ändert nie den `status` oder `error_type` dieser Anfrage, die Abbuchung oder das gespeicherte Ergebnis.Typ: `RouterAssetSaveStatus`

asset_save_error_type

RouterErrorType

Nur bei einem synchronen Lauf vorhanden, dessen `asset_save_status` `failed` oder `partial` ist, und dann `persist_outputs_save_failed`. Es ist der Fehler der Speicherung und nie der des Laufs: `status` bleibt `COMPLETED` und `error_type` bleibt nicht vorhanden. Führen Sie die Anfrage nicht erneut aus, um die Speicherung zu wiederholen, denn dadurch wird eine neue Generierung gestartet und abgebucht. Eine Anfrage in der Warteschlange meldet eine fehlgeschlagene Speicherung ausschließlich über `asset_save_status` und `asset_outputs`.Typ: `RouterErrorType`

failure_stage

string

Wo der Fehler, den `asset_save_error_type` nennt, aufgetreten ist. Nur zusammen mit ihm vorhanden, und heute `save`. Ein Client muss einen Wert tolerieren, den er nicht erkennt.

asset_outputs

array of RouterAssetOutput

Nur zusammen mit `asset_save_status` vorhanden und erst, wenn die Speicherung das Ausgabedokument geprüft hat: fehlt oder ist leer, solange `asset_save_status` `pending` ist. Ein Eintrag pro generierter Ausgabe, der angibt, ob diese Ausgabe gespeichert wurde und, wenn nicht, einen von Router verfassten Grund. Enthält dieselben Ausgaben wie `assets` samt diesem Grund.Typ: Array aus `RouterAssetOutput`

assets

array of RouterAsset

Nur zusammen mit `asset_save_status` vorhanden. Ein Eintrag für jede Ausgabe, die `asset_outputs` als `saved` meldet, in derselben Reihenfolge, und nennt nur die Asset-ID: eine Vereinfachung für einen Aufrufer, der nicht mehr als die IDs des Gespeicherten benötigt. Ein Aufrufer, der auch über eine Ausgabe Bescheid wissen muss, die nicht gespeichert wurde, liest stattdessen `asset_outputs`.Typ: Array aus `RouterAsset`

lifecycle

RouterGenerationLifecycle

Wann jeder Schritt dieser Generierung aufgezeichnet wurde. Nur beim Status-Abruf vorhanden und nur dort, wo es für den Workspace des Aufrufers aktiviert ist; überall sonst nicht vorhanden, nicht null.Typ: `RouterGenerationLifecycle`

answers

RouterGenerationAnswers

Direkte Antworten auf die Fragen eines Aufrufers zu einer Generierung: Läuft sie noch, kann das Ergebnis abgerufen werden, ist es sicher, erneut abzusenden, und wurde sie berechnet. Genau dann vorhanden, wenn auch `lifecycle` vorhanden ist.Typ: `RouterGenerationAnswers`

### RouterQueueStatusResponse

Der aktuelle Zustand einer Anfrage in der Warteschlange, zusammengesetzt mit denselben drei URLs, die bei der Übermittlung zurückgegeben wurden. Setzt sich zusammen aus `RouterQueueUrls`, `RouterQueueStatusFields`. Typ: `object`

### RouterQueueSubmitFields

Die Hälfte von `RouterQueueSubmitResponse`, die nicht der URL-Block ist: die Identität der neuen Anfrage und ihr Zustand im Moment ihrer Annahme. **Felder**

request_id

RouterQueueRequestId

erforderlich

Bezeichner einer einzelnen Router-Anfrage in der Warteschlange: das Handle, über das ein Aufrufer sie abfragt, abbricht und ein Ergebnis abholt.Typ: `RouterQueueRequestId` — `pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, uuid, Bis zu 36 Zeichen

status

RouterQueueStatus

erforderlich

Der Zustand einer Router-Anfrage in der Warteschlange. Er hat genau drei Werte, und anders als `RouterErrorType` ist dieser ein geschlossenes `enum`, weil die beiden Schemata absichtlich in entgegengesetzte Richtungen geschlossen sind. `RouterErrorType` klassifiziert Fehler, und sein Wertesatz wird voraussichtlich wachsen. Ein generierter Client, der einen unbekannten Wert hart ablehnen würde, würde daher genau dann am härtesten scheitern, wenn bereits etwas schiefgegangen wäre. Dieser hier ist ein Lebenszyklus, und ein Lebenszyklus, dem später ein vierter Zustand hinzugefügt wird, ist eine Breaking Change für jede dagegen geschriebene Polling-Schleife, unabhängig davon, ob er als Enum deklariert ist oder nicht. Deshalb ist er als eines deklariert, und die Einschränkung ist dort angegeben, wo ein Client sie sehen kann.Typ: `RouterQueueStatus`

queue_position

RouterQueuePosition

Wie viele Anfragen in der Warteschlange vor dieser stehen, im Moment der Erstellung der Antwort. Null bedeutet, dass diese Anfrage vorne steht.Typ: `RouterQueuePosition` — Mindestens 0

estimate

RouterCostEstimate

Die Vorab-Kostenschätzung für diese Anfrage, vorhanden bei einer neuen Annahme, wenn die Kostenschätzung für den Aufrufer aktiviert ist. Sie nennt den Anbieterzweig, an den diese Anfrage angeheftet war (die Warteschlange hat keine Fallback-Schleife, daher ändert `fallback_provider` niemals den ausgeführten Zweig). Wenn keine Zahl angegeben werden kann, ist sie dennoch vorhanden, mit `source: unknown`; die Übermittlung schlägt niemals wegen der Schätzung fehl. Bei einer idempotenten Wiederholung (`Idempotent-Replayed: true`) wird sie weggelassen, weil das ursprüngliche Angebot nicht gespeichert wird. Sie ist eine Schätzung, nicht die endgültige Abbuchung und keine Preisgarantie: Der Lauf wird zu den Sätzen abgerechnet, die zum Zeitpunkt der Abrechnung gelten, und die abgerechnete Abbuchung in den Nutzungs- und Abrechnungsdaten Ihres Workspaces ist endgültig.Typ: `RouterCostEstimate`

warnings

array of RouterWarning

Nicht blockierende Hinweise dazu, wie die Eingänge dieser Anfrage kombiniert werden. Entfällt, wenn keine vorhanden sind oder wenn die Prüfung deaktiviert ist. Die Anfrage wird in beiden Fällen in die Warteschlange gestellt.Typ: Array von `RouterWarning`

### RouterQueueSubmitResponse

Das Handle, das zurückgegeben wird, wenn ein Lauf in die Warteschlange aufgenommen wird: die Identität und der Zustand der Anfrage, zusammengesetzt mit den drei URLs, die den Rest seiner Lebensdauer adressieren. Setzt sich zusammen aus `RouterQueueUrls`, `RouterQueueSubmitFields`. Typ: `object`

### RouterQueueUrls

Die drei URLs, die den restlichen Lebenszyklus einer Anfrage in der Warteschlange abbilden. Sie werden bei jeder Antwort mit einem aktiven Handle zurückgegeben, damit ein Client niemals selbst eine Warteschlangen-URL zusammensetzen muss. **Felder**

status_url

string

erforderlich

Absolute URL zum Abrufen des Status dieser Anfrage.URI

response_url

string

erforderlich

Absolute URL, von der das Ergebnis dieser Anfrage abgerufen wird.URI

cancel_url

string

erforderlich

Absolute URL, unter der ein Abbruch angefordert wird.URI

### RouterSpendBudgetDetail

Das ausgeschöpfte Budget. Kennungen, Modus und Beträge sind für Workspace-Owner sichtbar. **Felder**

scope_kind

string

erforderlich

resets_at

string

erforderlich

date-time

set_by

string

erforderlich

id

string

scope_id

string

mode

string

limit_micro_usd

integer

int64

spent_micro_usd

integer

int64

limit_credits

integer

int64

spent_credits

integer

int64

### RouterValidationErrorContext

Vom Anbieter bereitgestellte Details zur Validierungsregel, die fehlgeschlagen ist. Typ: `object`

### RouterValidationErrorDetail

Ein Validierungsfehler auf Feldebene. **Felder**

loc

array of any

erforderlich

Pfad zum betroffenen Feld, äußerster Abschnitt zuerst: zum Beispiel `["body", "image_url"]` oder `["body", "images", 0]`, wobei eine Ganzzahl einen Array-Index angibt.

msg

string

erforderlich

Menschenlesbare Beschreibung dieses einzelnen Fehlers.

type

string

erforderlich

Spezifischer, maschinenlesbarer Grund für diesen Fehler, unverändert vom Anbieter durchgereicht. Dies ist der Wert, an dem eine typisierte SDK-Ausnahmehierarchie verzweigt; `error_type` im Antwort-Header ist nur die grobe Kategorie dafür.

ctx

RouterValidationErrorContext

Die verletzte Grenze für ein `RouterValidationErrorDetail`, wörtlich vom Anbieter übernommen: zum Beispiel `{"limit_value": 8}` zusammen mit `greater_than`, `{"min_width": 512}` zusammen mit `image_too_small` oder `{"max_size_bytes": 10485760}` zusammen mit `file_too_large`. Der Schlüsselsatz ist spezifisch für den Anbieter und den Fehlertyp, daher ist dies bewusst ein offenes Objekt: Es auf eine feste Feldliste zu verengen oder in den String `msg` zu falten, ist genau die Art und Weise, wie eine portierte Integration kompiliert und dann still die Verzweigung verliert, die die Grenze gelesen hat. Nicht vorhanden, wenn der Fehlertyp keine Grenze mit sich führt.Typ: `RouterValidationErrorContext`

input

RouterValidationErrorInput

Der betroffene Eingabewert, wörtlich zurückgegeben, damit der Aufrufer sehen kann, was abgelehnt wurde, ohne es aus `loc` neu ableiten zu müssen. Jeder JSON-Typ, Zeichenkette, Zahl, boolescher Wert, Array, Objekt oder null, daher ist dieses Schema bewusst untypisiert belassen und nicht auf ein Objekt verengt. Nicht vorhanden, wenn der Anbieter die Eingabe nicht zurückgibt.Typ: `RouterValidationErrorInput`

### RouterValidationErrorInput

Der abgelehnte Eingabewert, wenn der Anbieter ihn mitliefert.

### RouterValidationErrorResponse

Der Body des Validierungsfehlers `422`. Die Kategorie lesen Sie in `X-Comfy-Error-Type`. **Felder**

detail

array of RouterValidationErrorDetail

erforderlich

Jeder bei der Anfrage gefundene Validierungsfehler, ein Eintrag pro fehlerhaftem Feld.Typ: Array von `RouterValidationErrorDetail`

### RouterWarning

Ein nicht blockierender Hinweis zu einer akzeptierten Anfrage. Er ändert nie den Antwortstatus und wiederholt nie einen Wert, den die Anfrage gesendet hat. **Felder**

code

string

erforderlich

Ein stabiler Grundcode, wie `setting_conflict`, `inputs_conflict` oder `too_few_items`. Neue Codes können hinzugefügt werden; behandeln Sie einen unbekannten Code daher als allgemeine Warnung.

field

string

erforderlich

Das Anfragefeld, auf das sich der Hinweis bezieht, als Pfad wie `body.duration`.

message

string

erforderlich

Eine für Menschen lesbare Erklärung. Parsen Sie sie nicht.

Zuletzt geändert am 27. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/reference.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/reference)

[Grok Imagine Video](https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-video/code)[Header](https://docs.comfy.org/de/development/comfy-router/headers)
