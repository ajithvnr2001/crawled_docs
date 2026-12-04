---
url: https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-avatar-6/
title: HeyGen Avatar 6 in ComfyUI: Aus Foto und Identit\u00e4t wird ein Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.841687+00:00
---

# HeyGen Avatar 6 in ComfyUI: Aus Foto und Identität wird ein Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-avatar-6/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Foto oder Video zu Video
    * Identität zu Video
  * Node-Steuerung
  * Tipps zum Prompting
  * Loslegen



HeyGen

# HeyGen Avatar 6 in ComfyUI: Aus Foto und Identität wird ein Video

Seite kopierenSeite kopieren

Lassen Sie ein Foto, eine stilisierte Figur oder einen HeyGen-Avatar in ComfyUI mit Avatar 6 sprechen: eigenes Audio, ein Skript, 1080p und 2K.

Seite kopierenSeite kopieren

**HeyGen Avatar 6** verwandelt ein Foto, ein kurzes Charakter-Video oder einen HeyGen-Avatar-Look in einen sprechenden Clip, lippensynchron zu Sprache, die Sie bereitstellen oder als Text verfassen. In ComfyUI läuft es über zwei Partner-Nodes. **HeyGen Avatar 6 Reference to Video** animiert ein Foto oder eine stilisierte Figur mit Ihrer eigenen Audiospur. **HeyGen Avatar 6 Identity to Video** rendert einen vorgefertigten oder benutzerdefinierten Avatar aus einem geschriebenen Skript, in einer Stimme Ihrer Wahl. Beide sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden kein lokales Modell herunter. Die Preise finden Sie auf der [Preisseite für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing). Jeder Lauf rendert in 1080p oder 2K, in 16:9, 9:16, 1:1, 4:5 oder 5:4, und die Cliplänge richtet sich nach der Sprache. `heygen-avatar-6` ist die Standard-Engine; `heygen-avatar-6-turbo` ist die schnellere, günstigere Option.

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

### Foto oder Video zu Video

Verwandelt ein Foto, ein kurzes Video einer stilisierten Figur oder beides in einen sprechenden Clip mit Ihrem eigenen Audio. Das Audio bestimmt die Länge des Renderings.

  * Das Foto legt Identität und Szene fest. Es wird nicht als erstes Frame verwendet: Das Modell stellt die Pose neu, sodass ein Foto mit verschränkten Armen neu posiert zurückkommt.
  * Das Referenzvideo zeigt, wie die Figur spricht und sich bewegt, und ist mindestens 2 Sekunden lang. Längere Clips werden auf die ersten 30 Sekunden gekürzt. Videos realistischer Personen werden abgelehnt; verbinden Sie stattdessen ein Foto der Person.
  * Audio dauert zwischen 1.5 Sekunden und 10 Minuten.



## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “HeyGen Avatar 6: Photo to Video” suchen

**Eingabematerialien**

## pink_hair_portrait.png

In die `image`-Eingabe laden

## avatar6_narration.mp3

In die `audio`-Eingabe laden

### Identität zu Video

Erzeugt einen Präsentator ohne Dreh: Wählen Sie einen Stock-Look oder einen von Ihnen erstellten Avatar, schreiben Sie den Text und wählen Sie eine Stimme. Wenn `speech` auf `script` gesetzt ist, muss am Node nichts verbunden sein; bei `audio` verbinden Sie einen Load Audio-Node mit der `audio`-Eingabe. `speech` hat zwei Modi. **script** schreibt den Text in `text` (bis zu 5000 Zeichen) und spricht ihn mit der ausgewählten `voice` und einem optionalen `voice_speed`-Multiplikator. **audio** verwendet Ihren eigenen Clip von 0.5 Sekunden bis 10 Minuten, und die Cliplänge wird zur Länge des Renderings.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “HeyGen Avatar 6: Identity to Video” suchen

Die Vorlage enthält außerdem zwei umgangene Gruppen, mit denen Sie Ihren eigenen Avatar und Ihre eigene Stimme erstellen. Wählen Sie die Nodes einer Gruppe aus, drücken Sie **Ctrl+B** , um die Umgehung aufzuheben, führen Sie den Graphen dann mit **Run** oder **Ctrl+Enter** aus und verwenden Sie die gespeicherte ID erneut. Leeren Sie zuerst das Präfix `string_a` in **Concatenate Text** , oder kopieren Sie die rohe ID aus der Ausgabe des Erstellungs-Nodes, denn der gespeicherte Text besteht aus dem Präfix gefolgt von der ID:

  * **Avatar** : `HeyGen Create Avatar` mit `source` auf `photo` gesetzt gibt eine Look-ID zurück. Setzen Sie `avatar` auf dem Haupt-Node auf `custom avatar` und fügen Sie die ID in `custom_avatar_id` ein. `pink_hair_portrait.png` ist in der Vorlage enthalten.
  * **Voice** : `HeyGen Voice 1.0 Instant Clone` gibt eine Voice-ID aus mindestens 10 Sekunden sauberem Audio eines einzelnen Sprechers zurück. Fügen Sie sie in `custom_voice_id` ein; sie überschreibt das `voice`-Dropdown, solange es nicht leer ist. `avatar6_voice_sample.mp3` ist in der Vorlage enthalten.



## Node-Steuerung

Steuerung| Werte| Gilt für| Wirkung  
---|---|---|---  
`model`| `heygen-avatar-6`, `heygen-avatar-6-turbo`| beide Nodes| Engine. Turbo ist günstiger und schneller  
`resolution`| `1080p`, `2k`| beide Nodes| 16:9 rendert 1920x1080 bei `1080p` und 2880x1620 bei `2k`  
`aspect_ratio`| `auto`, `16:9`, `9:16`, `1:1`, `4:5`, `5:4`| beide Nodes| `auto` folgt dem Foto oder, wenn kein Foto verbunden ist, dem Video und bei Identity to Video dem Quellmaterial des Avatars. Andere Werte rahmen die Szene neu ein  
`motion_prompt`| Text, bis zu 1200 Zeichen| beide Nodes| Gesten, Mimik, Körperhaltung und Kamerabewegung  
`motion_expressiveness`| `less`, `default`| beide Nodes| `less` dämpft die Gesten. Der Motion-Prompt hat Vorrang, wo sie sich überschneiden  
`seed`| Ganzzahl| beide Nodes| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse variieren ohnehin zwischen den Läufen  
`image`| ein Foto| Reference to Video| Identität und Szene für den Clip. Wird nicht als erstes Frame verwendet  
`video`| ein Clip, 2 bis 30 Sekunden| Reference to Video| Wie die Figur spricht und sich bewegt. Realistische Personen werden abgelehnt  
`audio`| 1.5 Sekunden bis 10 Minuten| Reference to Video| Die Sprachaufnahme für das Lip-Sync und die Länge des Clips  
`avatar`| Stock-Looks, `custom avatar`| Identity to Video| Der Präsentator. `custom avatar` blendet `custom_avatar_id` ein  
`speech`| `script`, `audio`| Identity to Video| Eine geschriebene Zeile mit einer gewählten Stimme oder ein eigener Audioclip  
  
Reference to Video benötigt ein verbundenes Bild, ein verbundenes Video oder beides. Identity to Video benötigt im `script`-Modus keine Eingaben; der `audio`-Modus benötigt eine Audio-Eingabe.

## Tipps zum Prompting

  * **Steuern Sie die Performance in`motion_prompt`**. Sagen Sie, wie der Avatar spricht und sich bewegt: Gesten zu den Schlüsselwörtern, entspannte Schultern, eine leichte Kopfneigung und ein langsamer Push-in mit der Kamera. Lassen Sie es für eine neutrale Darbietung leer.
  * **Halten Sie die Gesten klein, wenn der Bildausschnitt eng ist**. Setzen Sie `motion_expressiveness` für Kopf-Schulter-Ausschnitte auf `less`, bei denen ausladende Gesten aus dem Bild fallen.
  * **Verwenden Sie sauberes Audio mit nur einem Sprecher**. Hintergrundmusik oder eine zweite Stimme in der Tonspur macht sich im Lip-Sync bemerkbar. Für das Klonen einer Stimme reichen 10 Sekunden durchgehender Sprache aus.
  * **Wählen Sie den Bildausschnitt des Fotos, bevor Sie es verbinden**. `auto` behält die Form des Fotos bei, schneiden Sie es also auf das gewünschte Seitenverhältnis zu, statt es anschließend neu einzurahmen.



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `HeyGen Avatar 6`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/heygen/heygen-avatar-6.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/heygen/heygen-avatar-6)

[Happyhorse1 0](https://docs.comfy.org/de/tutorials/partner-nodes/happyhorse/happyhorse1-0)[HeyGen Video 1.0](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-video-1)
