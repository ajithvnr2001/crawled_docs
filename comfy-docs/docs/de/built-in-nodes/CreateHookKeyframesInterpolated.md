---
url: https://docs.comfy.org/de/built-in-nodes/CreateHookKeyframesInterpolated/
title: Hook-Keyframes interpoliert erstellen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:12.587212+00:00
---

# Hook-Keyframes interpoliert erstellen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CreateHookKeyframesInterpolated/

Scheduling

# Hook-Keyframes interpoliert erstellen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugt eine Sequenz von Hook-Keyframes mit interpolierten Stärkewerten zwischen einem Start- und Endpunkt.

Seite kopierenSeite kopieren

Erzeugt eine Sequenz von Hook-Keyframes mit interpolierten Stärkewerten zwischen einem Start- und Endpunkt. Der Node generiert mehrere Keyframes, die den Stärke-Parameter über einen angegebenen Prozentbereich des Generierungsprozesses sanft übergehen lassen, wobei verschiedene Interpolationsmethoden zur Steuerung der Übergangskurve verwendet werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`strength_start`| Der Startstärkewert für die Interpolationssequenz (Standard: 1.0)| FLOAT| Ja| 0.0 - 10.0  
`strength_end`| Der Endstärkewert für die Interpolationssequenz (Standard: 1.0)| FLOAT| Ja| 0.0 - 10.0  
`interpolation`| Die Interpolationsmethode, die für den Übergang zwischen den Stärkewerten verwendet wird (Standard: LINEAR)| COMBO| Ja| `LINEAR`  
`EASE_IN`  
`EASE_OUT`  
`EASE_IN_OUT`  
`EASE_OUT_IN`  
`SINE`  
`CUBIC`  
`QUARTIC`  
`QUINTIC`  
`EXPO`  
`CIRC`  
`BACK`  
`BOUNCE`  
`ELASTIC`  
`start_percent`| Die Startprozentposition im Generierungsprozess (Standard: 0.0)| FLOAT| Ja| 0.0 - 1.0  
`end_percent`| Die Endprozentposition im Generierungsprozess (Standard: 1.0)| FLOAT| Ja| 0.0 - 1.0  
`keyframes_count`| Die Anzahl der zu generierenden Keyframes in der Interpolationssequenz (Standard: 5)| INT| Ja| 2 - 100  
`print_keyframes`| Ob generierte Keyframe-Informationen im Log ausgegeben werden sollen (Standard: False)| BOOLEAN| Ja| True/False  
`prev_hook_kf`| Optionale vorherige Gruppe von Hook-Keyframes, an die angehängt werden soll| HOOK_KEYFRAMES| Nein| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`HOOK_KF`| Die generierte Gruppe von Hook-Keyframes mit der interpolierten Sequenz| HOOK_KEYFRAMES  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateHookKeyframesInterpolated/de.md)

* * *

**Source fingerprint (SHA-256):** `f90c96745ca1f02bbb02e08d2d82be1bbb1f3c80ac5d53a4c6bc07a0e2b8d76f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CreateHookKeyframesInterpolated.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CreateHookKeyframesInterpolated)

[Hook-Keyframes aus Floats erstellen](https://docs.comfy.org/de/built-in-nodes/CreateHookKeyframesFromFloats)[Hook-Keyframes festlegen](https://docs.comfy.org/de/built-in-nodes/SetHookKeyframes)
