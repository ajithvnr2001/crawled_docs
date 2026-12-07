---
url: https://docs.comfy.org/de/built-in-nodes/WanMoveConcatTrack/
title: WanMoveConcatTrack - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:30.913300+00:00
---

# WanMoveConcatTrack - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/WanMoveConcatTrack/

Move

# WanMoveConcatTrack - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der WanMoveConcatTrack-Node kombiniert zwei Sätze von Bewegungsverfolgungsdaten zu einer einzigen, längeren Sequenz.

Seite kopierenSeite kopieren

Der WanMoveConcatTrack-Node kombiniert zwei Sätze von Bewegungsverfolgungsdaten zu einer einzigen, längeren Sequenz. Er funktioniert, indem er die Track-Pfade und Sichtbarkeitsmasken aus den Eingabe-Tracks entlang ihrer jeweiligen Dimensionen zusammenfügt. Wenn nur eine Track-Eingabe bereitgestellt wird, reicht er diese Daten einfach unverändert durch.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`tracks_1`| Der erste Satz Bewegungsverfolgungsdaten, der verkettet werden soll.| TRACKS| Ja|   
`tracks_2`| Ein optionaler zweiter Satz von Bewegungsverfolgungsdaten. Wenn nicht angegeben, wird `tracks_1` direkt an die Ausgabe übergeben.| TRACKS| Nein|   
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`tracks`| Die verketteten Bewegungsverfolgungsdaten, die den kombinierten `track_path` und `track_visibility` aus den Eingaben enthalten. Gibt `tracks_1` unverändert zurück, wenn `tracks_2` nicht verbunden ist.| TRACKS  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/WanMoveConcatTrack/de.md)

* * *

**Source fingerprint (SHA-256):** `0507c42dce5d481fe5dc5aa1116c9df279f236419f548ea3eff5d824d0d22653`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/WanMoveConcatTrack.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/WanMoveConcatTrack)

[Videospuren generieren](https://docs.comfy.org/de/built-in-nodes/GenerateTracks)[WanMoveTracksFromCoords](https://docs.comfy.org/de/built-in-nodes/WanMoveTracksFromCoords)
