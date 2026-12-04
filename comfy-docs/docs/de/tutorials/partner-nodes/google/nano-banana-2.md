---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2/
title: Nano Banana 2 - Schnelle KI-Bildgenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.254865+00:00
---

# Nano Banana 2 - Schnelle KI-Bildgenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2/

## Auf dieser Seite

Nach oben

  * Was Nano Banana 2 besonders gut kann
  * Beispielausgaben
  * Verwenden
  * Bildbearbeitungs-Workflow mit Nano Banana 2
  * Workflow für Charakter-Turnaround-Sheets
  * Welches Modell sollten Sie wählen?
  * Loslegen



Google

# Nano Banana 2 - Schnelle KI-Bildgenerierung

Seite kopierenSeite kopieren

Hochwertige Bilder in Pro-Qualität mit Flash-Geschwindigkeit dank Nano Banana 2 in ComfyUI

Seite kopierenSeite kopieren

Nano Banana 2 ist jetzt in ComfyUI über Partner-Nodes verfügbar. Dieses Release ändert die Standardwahl für die meisten Kreativen grundlegend: Es liefert Qualität auf Pro-Niveau mit Flash-Geschwindigkeit.

## Was Nano Banana 2 besonders gut kann

  * **Qualität auf Profi-Niveau mit Flash-Geschwindigkeit** : Reichhaltigere Texturen, schärfere Details, stärkere Beleuchtung und bessere Prompt-Treue ohne Kompromisse bei der Latenz
  * **Durch Suche gestütztes Weltwissen** : Aktiviert intelligent Google Image Search-Grounding, um die faktische Genauigkeit bei weniger bekannten Sehenswürdigkeiten, Nischenobjekten oder Details aus der realen Welt zu verbessern
  * **Konsistenz von Motiven** : Behält die Ähnlichkeit von bis zu 5 Charakteren und die Detailtreue von bis zu 14 Objekten in einem einzigen Workflow bei
  * **Konfigurierbare Denkstufen** : Steuern Sie, wie stark das Modell vor dem Generieren „nachdenkt“ (Minimal für schnelle Erkundung, High/Dynamic für komplexe Layouts)
  * **Präzises Text-Rendering und Übersetzung** : Generieren Sie genaue, gut lesbare Texte für Marketing-Mockups, Grußkarten und lokalisierte Assets



## Beispielausgaben

Textersetzung in einem vorhandenen Bild bei unveränderter Qualität: ![Qualitätsvergleich](https://substack-post-media.s3.amazonaws.com/public/images/1f92ae2e-14d8-4a3b-9ed7-e57dacd2584f_1825x1696.png) _Ersetzen Sie den Text im Eingabebild durch: Nano Banana 2 Available on ComfyUI Cheaper and Faster_ Durch Suche gestütztes Weltwissen für faktisch korrekte Infografiken: ![Lehrreiche Infografik](https://substack-post-media.s3.amazonaws.com/public/images/edfe3b6b-8942-472e-8772-a3700946fc23_1024x559.png) _Infografik im Comic-Stil für Bildungszwecke, die fünf weniger bekannte in Nordamerika heimische Arten erklärt, mit Search-Grounding, um genaue Darstellungen seltener Lebensräume und ökologischer Rollen sicherzustellen._ ![Infografik zur Skateboard-Kultur](https://substack-post-media.s3.amazonaws.com/public/images/536b845b-b278-4924-b8e4-114e5e5defa9_2752x1536.png) _Infografik im Comic-Stil zur Entwicklung der US-amerikanischen Skateboard-Kultur von den 1970er- bis zu den 2020er-Jahren._ Motivkonsistenz über eine Storyboard-Sequenz hinweg: ![Motivkonsistenz](https://substack-post-media.s3.amazonaws.com/public/images/e38f7afb-9752-49a1-9e6c-1ea99dba42ff_4908x2626.png) _Ähnlichkeit der Charaktere und Objekttreue über Storyboard-Sequenzen hinweg beibehalten._ Konfigurierbare Thinking-Level für unterschiedliche Denktiefe: ![Vergleich der Thinking-Level](https://substack-post-media.s3.amazonaws.com/public/images/6d0d4773-3ff5-4319-bc00-8afb62c2a1ad_4608x1332.png) _Filmisches Porträt mit unterschiedlichen Thinking-Leveln: Minimal für schnelle Iterationen, High für detaillierte Ausgaben._ ![Porträt im Jugendstil](https://substack-post-media.s3.amazonaws.com/public/images/49e5f98a-b375-4fda-b280-7b695f535807_4608x1332.png) _Von Jugendstil inspiriertes Porträt mit konfigurierbarer Argumentationstiefe._ Textdarstellung und Übersetzung in lokalisierte Varianten: ![Textdarstellung](https://substack-post-media.s3.amazonaws.com/public/images/808ca8d0-acac-470d-a666-23e411254276_1376x768.png) _Amateurfoto mit dem Handy und stilisierter Graffiti-Textdarstellung._ ![Spanische Übersetzung](https://substack-post-media.s3.amazonaws.com/public/images/6af9b091-7bbe-49da-b70f-e766394039ef_2784x1536.png) _Text ins Spanische übersetzen._ ![Hindi-Übersetzung](https://substack-post-media.s3.amazonaws.com/public/images/548d44f6-d43e-484f-a8d8-37638f9ff482_2784x1536.png) _Text ins Hindi übersetzen._ ![Mandarin-Übersetzung](https://substack-post-media.s3.amazonaws.com/public/images/5f4a52f9-1995-440f-8394-245e43f3a9a2_2784x1536.png) _Text ins Mandarin-Chinesische übersetzen._

## Verwenden

## Aus Code aufrufen

Rufen Sie es per HTTP über Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft auf demselben Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung unten in ComfyUI. Die Preise pro Modell finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing), und unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

## Bildbearbeitungs-Workflow mit Nano Banana 2

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Nano Banana 2: Image Edit“ suchen

![Vorschau des Nano Banana 2 Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_nano_banana2_image_edit-1.webp)

## Beispiel-Eingabebild herunterladen

Das Beispiel-Eingabebild für diesen Workflow erhalten

## Workflow für Charakter-Turnaround-Sheets

Generieren Sie ein Charakter-Turnaround-Sheet aus einem einzigen Referenzbild: Vorder-, Seiten- und Rückansicht derselben Figur auf einem Blatt. Das Sheet lässt sich direkt im Workflow [Pixal3D Multi Views to 3D](https://docs.comfy.org/de/tutorials/3d/pixal3d#pixal3d-multi-views) weiterverwenden, oder Sie nutzen es als Charakter-Referenzblatt für die Video- und Bildgenerierung.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Character Turnaround Sheet Generator“ suchen

![Vorschau des Workflows für Charakter-Turnaround-Sheets](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_nano_banana_create_turnaround_sheet-1.webp)

## Beispiel-Eingabebild herunterladen

Rufen Sie das Beispiel-Eingabebild für diesen Workflow ab

## Welches Modell sollten Sie wählen?

Modell| Ideal für  
---|---  
**Nano Banana 2**|  Die meisten Creator: schnell genug zum Ausprobieren, intelligent genug zum Verfeinern, ausgereift genug zum Veröffentlichen  
**Nano Banana Pro**|  Maximale Faktenpräzision und kritische Grenzfälle  
  
## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Doppelklicken Sie auf den Canvas und suchen Sie nach dem Node „Nano Banana 2“
  3. Oder gehen Sie zur Vorlagenbibliothek, um den fertigen Workflow zu verwenden
  4. Wählen Sie Ihre Auflösung, legen Sie das Seitenverhältnis fest und entscheiden Sie, ob der Prompt ein tiefergehendes Reasoning benötigt



Die neue Modellversion wurde auch dem bisherigen Node „Nano Banana Pro“ hinzugefügt. Wenn Sie alte Workflows mit diesem Node haben, müssen Sie sie nicht neu erstellen: Wählen Sie einfach die Modellversion erneut aus.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/nano-banana-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/nano-banana-2)

[Nano Banana Pro](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-pro)[Nano Banana 2 Lite](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-lite)
