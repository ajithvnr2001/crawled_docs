---
url: https://docs.comfy.org/de/tutorials/partner-nodes/viggle/viggle-remake/
title: Viggle Remake in ComfyUI: Personen durch Charaktere ersetzen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:31.979539+00:00
---

# Viggle Remake in ComfyUI: Personen durch Charaktere ersetzen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/viggle/viggle-remake/

## Auf dieser Seite

Nach oben

  * Video Remake: Viggle
  * Modi
  * Wissenswertes
  * Weitere Viggle-Nodes
  * Loslegen



Viggle

# Viggle Remake in ComfyUI: Personen durch Charaktere ersetzen

Seite kopierenSeite kopieren

Personen in einem Clip per Viggle Remake in ComfyUI durch Charaktere aus Bildern ersetzen: 5 bis 60 Sekunden, drei Modi und 24 fps.

Seite kopierenSeite kopieren

**Viggle Remake** ersetzt Personen in einem Video durch Charaktere aus Bildern. Der Clip behält seine Bewegung, Kamera, Timing und Audio, sodass die Performance bleibt und die Besetzung wechselt. Es handelt sich um einen Cloud-API-Node: Er benötigt ein Comfy-Konto mit Credits und lädt keine Modelldateien lokal herunter.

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

## Video Remake: Viggle

Die Vorlage ersetzt in einem kurzen Clip eine tanzende Person durch ein Charakterbild im `planner`-Modus.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagen-Bibliothek nach „Video Remake: Viggle“ suchen

**Eingabematerialien**

## viggle_remake_ballet_driving.mp4

In den `LoadVideo`-Node laden. Der Driving-Clip, 5 bis 16 Sekunden

## viggle_remake_goose_character.png

In den `LoadImage`-Node laden. Die Figur, die die Person ersetzt

## Modi

Modus| Clip-Länge| Ausgabe| So steuern Sie die Bearbeitung  
---|---|---|---  
`planner` (Standard)| 5 bis 16 Sekunden| Etwa 736p, bis zu 10 Figuren| `targets` enthält eine Zeile pro Figur in Verbindungsreihenfolge und benennt die Person, die sie ersetzt  
`normal`| 5 bis 16 Sekunden| 480p, am günstigsten, eine Figur| Nur das Figurenbild. Kein Text-Prompt  
`agent`| 5 bis 60 Sekunden| Etwa 736p, bis zu 10 Figuren| `instruction` beschreibt die Bearbeitung in einfachen Worten  
  
  * **Planner** : Schreiben Sie eine Zeile pro Figur, zum Beispiel `the dancer in the white dress`. Lassen Sie `targets` leer, um die Hauptperson durch Figur 1 zu ersetzen; die übrigen Figuren bleiben dann ungenutzt.
  * **Normal** : der schnellste und günstigste Modus. Er kann die Szene umstilisieren, verwenden Sie ihn daher für Entwürfe und nicht für einen sauberen Austausch.
  * **Agent** : eine Anweisung wie `replace the dancer in white with the first character` führt die gesamte Bearbeitung aus. Er akzeptiert Driving-Clips mit bis zu 60 Sekunden.



## Wissenswertes

  * **Grenzen** : Der steuernde Clip kann bis zu 100 MB groß sein. `normal` und `planner` nehmen Clips von 5 bis 16 Sekunden an; `agent` nimmt Clips von 5 bis 60 Sekunden an. Die Ausgabe hat 24 fps und ist so lang wie der steuernde Clip.
  * **Ungerade Größen** : Eine Quelle mit ungerader Breite oder Höhe wird vor dem Hochladen um ein Pixel beschnitten.
  * **Seed** : Entscheidet nur, ob der Node erneut ausgeführt wird. Die Ergebnisse bleiben nicht deterministisch, sodass derselbe Seed eine neue Aufnahme und keine Kopie liefert.



## Weitere Viggle-Nodes

**Viggle Video Remix** und **Viggle Video Remix (Transparent)** ersetzen die Hauptperson in einem Clip durch eine Figur aus einem einzelnen Bild, ohne Vorlage. Fügen Sie sie aus der Node-Bibliothek hinzu. `model` wählt `V4` (Standard, behält die Proportionen und Details der Figur bei) oder `V3` (macht die Figur schlanker in Richtung menschlicher Proportionen). **Viggle Video Remix** akzeptiert Clips bis zu 90 Sekunden und gibt ein Video mit der ursprünglichen Szene oder einer einfarbigen Hintergrundfarbe zurück. Die transparente Variante akzeptiert Clips bis zu 60 Sekunden und gibt Frames mit 25 fps sowie eine Maskierung für **Join Image with Alpha** und **Save WEBM** zurück.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.47.4 oder neuer: Dieser Workflow verwendet den Node Viggle Remake
  2. Wechseln Sie zur Vorlagenbibliothek und suchen Sie nach `Viggle`
  3. Laden Sie einen Clip und ein Charakterbild, legen Sie den Modus und seine Felder fest und klicken Sie dann auf **Queue**



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/viggle/viggle-remake.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/viggle/viggle-remake)

[Vidu Q4 Preview](https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q4-preview)[HappyWan](https://docs.comfy.org/de/tutorials/partner-nodes/wan/happywan)
