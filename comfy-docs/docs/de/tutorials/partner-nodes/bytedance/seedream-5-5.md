---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-5/
title: Seedream 5.5 in ComfyUI: Text zu Bild und Image Edit - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.229327+00:00
---

# Seedream 5.5 in ComfyUI: Text zu Bild und Image Edit - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-5/

## Auf dieser Seite

Nach oben

  * Funktionsumfang
  * Seedream 5.5 Text zu Bild
  * Seedream 5.5 Bildbearbeitung
  * Größe und Transparenz
  * Loslegen



ByteDance

# Seedream 5.5 in ComfyUI: Text zu Bild und Image Edit

Seite kopierenSeite kopieren

ByteDance Seedream 5.5 in ComfyUI über die Partner-API nutzen: Text zu Bild, Multi-Referenz-Editing und transparente Ausgabe in 1K bis 2K.

Seite kopierenSeite kopieren

Seedream 5.5 ist das Bildmodell von ByteDance Seed und wurde am 9. November 2026 als Nachfolger von Seedream 5.0 Pro veröffentlicht. Es läuft in ComfyUI über die Partner-API, Sie müssen also nichts herunterladen: Jede Ausführung wird Ihrem Comfy-API-Konto in Rechnung gestellt. Drei Dinge haben sich gegenüber 5.0 Pro geändert. Unbearbeitete Bereiche bleiben auch über lange Bearbeitungsketten hinweg auf Pixelebene erhalten, sodass ein Bild Dutzende Runden ohne Farbdrift oder Qualitätsverlust bei Gesichtern übersteht. Das Modell liefert echte Transparenz statt eines vorgetäuschten Hintergrunds. Und Text im Bild wird zuverlässiger gerendert, was für Poster, Verpackungen und Sticker wichtig ist. ByteDance zufolge wird eine Pro-Version der 5.5-Serie folgen.

## Funktionsumfang

  * **Text zu Bild** : ein Prompt hinein, ein Bild heraus, in jeder Voreinstellung von 1K bis 2K
  * **Bildbearbeitung** : bis zu 10 Referenzbilder, eine Ausgabe, die Quellauflösung bleibt erhalten, wenn Sie die Größe wieder übergeben
  * **Transparente Ausgabe** : wählen Sie `transparent` am Node, und das zurückgegebene Bild enthält einen Alpha-Kanal
  * **Typografie** : Bildunterschriften, Beschriftungen und Überschriftentext werden direkt im Bild gerendert, kein separater Schritt zum Ineinanderkopieren nötig
  * **Ein Bild pro Lauf** : Batch- und sequenzielle Generierung sind für dieses Modell nicht verfügbar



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

## Seedream 5.5 Text zu Bild

Ein Prompt wird eingegeben, und ein Bild kommt zurück. Die Vorlage öffnet sich mit `(1K) 1024x1024 (1:1)`. ![Vorschau des Workflows Seedream 5.5 Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seedream_5_5_t2i-1.webp)

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seedream 5.5: Text to Image“ suchen

## Seedream 5.5 Bildbearbeitung

Laden Sie ein Bild, beschreiben Sie die Änderung und wiederholen Sie, was unverändert bleiben soll. Die Vorlage liest die Größe der Quelle mit `Get Image Size` aus und gibt sie zurück, sodass das Ergebnis in der Auflösung und im Seitenverhältnis der Quelle ausgegeben wird. ![Vorschau des Workflows zur Bildbearbeitung mit Seedream 5.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seedream_5_5_image_edit-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Seedream 5.5: Image Edit“

**Eingabematerialien** Laden Sie das Beispielbild herunter, um die Bearbeitung so auszuprobieren, wie sie ausgeliefert wird:

## api_bytedance_seedream_5_5_image_edit_input.png

Quellporträt, das die Vorlage bearbeitet

## Größe und Transparenz

Das Größen-Preset umfasst 1K, 1.5K und 2K in jeweils acht Seitenverhältnissen, plus `Custom`. Drei `Auto`-Presets, `(1K) Auto`, `(1.5K) Auto` und `(2K) Auto`, lassen das Modell das Seitenverhältnis wählen: Es behält in der Regel die Form eines einzelnen Referenzbildes bei und wählt ansonsten eines, das zum Prompt passt. Benutzerdefinierte Breite und Höhe akzeptieren 240 bis 8594 px, aber das Modell rendert nur zwischen 0.92 MP und 4.62 MP, daher wird ein kleiner Canvas abgelehnt, bevor die Anfrage gesendet wird. Das Seitenverhältnis muss zwischen 1:16 und 16:1 bleiben. Bei der Obergrenze von 4.62 MP erreicht ein Quadrat maximal etwa 2150 x 2150 px, weshalb das größte quadratische Preset `(2K) 2048x2048` ist. Die Bearbeitungsvorlage erbt diese Untergrenze: Ein Quellbild unter 0.92 MP muss hochskaliert werden, bevor es bearbeitet werden kann. `background` hat drei Werte: `auto` entscheidet anhand des Prompts und liefert Transparenz hauptsächlich für Sticker und Logos, `opaque` malt einen Hintergrund, und `transparent` erzwingt einen Alpha-Kanal. Transparent funktioniert am besten, wenn der Prompt ein isoliertes Motiv auf einem einfachen Hintergrund beschreibt. Speichern Sie das Ergebnis als PNG, um den Alpha-Kanal zu behalten; JPEG verwirft ihn.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version. Die Auto-Voreinstellungen sind neuer als 0.47.0.
  2. Öffnen Sie die Vorlagenbibliothek, suchen Sie nach `Seedream 5.5` und öffnen Sie einen der beiden Workflows.
  3. Wählen Sie im Node das Modell `seedream 5.5` und eine Voreinstellung für die Größe aus und starten Sie dann die Ausführung.

Wechseln Sie im Modell-Dropdown des Nodes zu einer anderen Seedream-Version, um denselben Workflow weiterzuverwenden. Seedream 5.0 Pro bietet `(1K) Auto` und `(2K) Auto`, 5.0 Flash alle drei Auto-Stufen, während 5.0 Lite und 4.5 stattdessen 3K- und 4K-Zeilen anzeigen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedream-5-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedream-5-5)

[Seedream 5 Flash](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-flash)[Seedream 5 Pro](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-pro)
