---
url: https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-video-1/
title: HeyGen Video 1.0 in ComfyUI: Text, Bild und Referenz zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.007116+00:00
---

# HeyGen Video 1.0 in ComfyUI: Text, Bild und Referenz zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-video-1/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Text zu Video
    * Bild zu Video
    * Referenz zu Video
  * Node-Steuerung
  * Tipps zum Prompting
  * Loslegen



HeyGen

# HeyGen Video 1.0 in ComfyUI: Text, Bild und Referenz zu Video

Seite kopierenSeite kopieren

Erzeugen Sie 5 bis 30 Sekunden lange HeyGen Video 1.0-Clips mit synchronisiertem Dialog aus einem Prompt, erstem Frame oder bis zu 15 Referenzen in ComfyUI

Seite kopierenSeite kopieren

**HeyGen Video 1.0** ist ein Allzweck-Videomodell von HeyGen, das Bild, gesprochene Zeile und Atmosphäre in einem Durchgang erzeugt. Sie beschreiben die Einstellung und den Dialog im Prompt, und der Clip kommt mit synchronisierter Sprache zurück. Ein Talking-Head- oder Produktvideo benötigt daher keinen Dreh, keinen Presenter und keinen separaten Schritt für die Voice-over-Vertonung. In ComfyUI läuft das Modell über zwei Partner-Nodes. **HeyGen Video 1.0 Reference to Video** übernimmt Text zu Video eigenständig und Referenz zu Video, sobald Bilder, Videos oder Audio verbunden sind; **HeyGen Video 1.0 Image to Video** startet von einem ersten Frame. Beide sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden kein lokales Modell herunter. Die sekundengenauen Preise finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing). Jeder Lauf liefert einen Clip von 5 bis 30 Sekunden in 480p, 768p, 1080p oder 2K, wobei Dialog, Raumklang und eventuelle Musik bereits im Video enthalten sind. Clips mit mehr als 15 Sekunden sind nur ohne Referenzbilder oder Referenzvideos verfügbar.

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

## Verfügbare Workflows

### Text zu Video

Generieren Sie einen Clip allein aus einem Prompt. Der Prompt enthält die Aktion, den gesprochenen Text und den Ton, sodass ein einzelner Node-Lauf einen fertigen sprechenden Clip liefert.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HeyGen Video 1.0: Text to Video“ suchen

Die Vorlage Text zu Video führt den Node Reference to Video aus, ohne dass etwas verbunden ist. Das ist der Text-zu-Video-Modus dieses Nodes.

### Bild zu Video

Animieren Sie ein Bild. Das Bild ist das erste Einzelbild des Clips, und die Ausgabe behält dessen Seitenverhältnis bei. Schneiden Sie das Bild daher zu, wenn Sie eine andere Form benötigen. Der Prompt bestimmt, was passiert und was gesagt wird.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HeyGen Video 1.0: Image to Video“ suchen

**Eingabematerial**

## model_red_curls_ring.png

In den `LoadImage`-Node laden, der den Node HeyGen Video 1.0 Image to Video versorgt

### Referenz zu Video

Halten Sie Personen, Produkte und Orte über die gesamte Aufnahme hinweg konsistent, indem Sie sie als Referenzen verbinden: bis zu 9 Bilder, 3 Videos und 3 Audioclips, insgesamt 15. Referenzvideos teilen sich ein Budget von 15 Sekunden Filmmaterial: Passt ihre kombinierte Länge hinein, wird das gesamte Material verwendet. Andernfalls behält jedes Video höchstens seine ersten 5 Sekunden, und das verbleibende Budget wird gleichmäßig auf die Videos verteilt, die noch Material übrig haben. Der Prompt spricht sie dann als `@Image1`, `@Video1` und `@Audio1` an, pro Typ in Eingabereihenfolge nummeriert.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HeyGen Video 1.0: Reference to Video“ suchen

**Eingabematerialien**

## model_black_blazer_red_earrings.png

In den ersten Referenzbild-Slot laden · `@Image1`

## cognac_leather_handbag.png

In den zweiten Referenzbild-Slot laden · `@Image2`

## Node-Steuerung

Steuerung| Werte| Gilt für| Wirkung  
---|---|---|---  
`prompt`| Text, bis zu 16000 Zeichen| beide Nodes| Die Aufnahme, die gesprochene Zeile und der Ton. Referenzmedien werden als `@Image1`, `@Video1`, `@Audio1` adressiert  
`duration`| 5 bis 30 Sekunden| beide Nodes| Schieberegler, Standard 5. Bei Reference to Video erfordern mehr als 15 Sekunden, dass keine Referenzbilder und keine Referenzvideos verbunden sind  
`resolution`| `480p`, `768p`, `1080p`, `2K`| beide Nodes| Ausgabeauflösung. Bei Reference to Video setzen `1080p` und `2K` ein `aspect_ratio` von `16:9` oder `9:16` voraus, und `auto` funktioniert bei diesen Auflösungen nur, wenn keine Referenzmedien verbunden sind  
`auto_duration`| `disabled`, `enabled`| beide Nodes| Folgt dem zitierten Dialog anstelle von `duration`: 8 bis 30 Sekunden oder 8 bis 15 Sekunden mit Referenzbildern oder -videos bei Reference to Video. Standard `disabled`  
`aspect_ratio`| `auto`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`| Reference to Video| `auto` ist 16:9, wenn nichts verbunden ist. Mit Referenzen folgt es dem ersten Referenzbild oder dem ersten Referenzvideo, wenn keine Bilder verbunden sind  
`seed`| Ganzzahl| beide Nodes| Die Ergebnisse können bei gleichem Seed von Durchlauf zu Durchlauf variieren  
`reference_images`| bis zu 9| Reference to Video| Ein Bild pro Slot. Eine Batch-Eingabe auf einem einzelnen Slot wird abgelehnt  
`reference_videos`| bis zu 3| Reference to Video| Ein Video pro Slot  
`reference_audios`| bis zu 3| Reference to Video| Erfordert mindestens ein verbundenes Referenzbild oder -video. Eine Stimmreferenz benötigt einige Sekunden klarer Sprache  
  
Der Node Image to Video nimmt das Bild, den Prompt, die Dauer, die Auflösung und den Seed entgegen. Er verfügt über keine Steuerung für das Seitenverhältnis, weil das erste Einzelbild die Form des Clips festlegt.

## Tipps zum Prompting

  * **Schreiben Sie den gesprochenen Satz in den Prompt**. Setzen Sie den Dialog in Anführungszeichen als Teil der Beschreibung der Einstellung, damit das Modell ihn spricht und die Lippenbewegung dazu passt. Beide Vorlagen enthalten lange Beispiel-Prompts, die die Form zeigen: zuerst die Einstellung und das Motiv, dann der Satz in Anführungszeichen und schließlich der Ton und die Kamerasprache.
  * **Beschreiben Sie den Ton zusammen mit dem Bild**. Raumton, ein Musikstück oder das Geräusch, das eine Aktion erzeugt, werden in den Prompt geschrieben, statt über ein Steuerelement festgelegt zu werden. Die Beispiel-Prompts enden mit der Atmosphäre, zum Beispiel leiser Raumton mit einem schwachen Pfeifen eines Wasserkochers oder ein sanftes Klirren von Glas, wenn ein Objekt abgestellt wird.
  * **Halten Sie ein Produkt oder eine präsentierende Person konsistent**. Verbinden Sie das Produkt oder die Person als Referenzbild und nennen Sie es im Prompt, und beschreiben Sie anschließend, wie es unverändert bleiben soll, etwa indem die exakte Farbe, die Proportionen und die Beschläge einer Tasche aus `@Image2` beibehalten werden.
  * **Gestalten Sie die Einstellung mit Referenzen**. Wenn `aspect_ratio` auf `auto` gesetzt ist, folgt der Bildausschnitt dem ersten Referenzbild, daher bestimmt die zuerst verbundene Referenz die Form des Videos.
  * **Rechnen Sie mit Abweichungen zwischen Durchläufen**. Der Seed legt das Ergebnis nicht fest; dieselben Einstellungen können trotzdem eine andere Aufnahme erzeugen.



## Loslegen

  1. ComfyUI aktualisieren auf die neueste Version
  2. In der Vorlagenbibliothek nach `HeyGen Video 1.0` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/heygen/heygen-video-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/heygen/heygen-video-1)

[HeyGen Avatar 6](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-avatar-6)[Higgsfield Genjutsu](https://docs.comfy.org/de/tutorials/partner-nodes/higgsfield/genjutsu-motion-transfer)
