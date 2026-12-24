---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-3-8-flash-tts/
title: Gemini 3.8 Flash TTS in ComfyUI: Sprachausgabe und Zwei-Sprecher-Dialog - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.392947+00:00
---

# Gemini 3.8 Flash TTS in ComfyUI: Sprachausgabe und Zwei-Sprecher-Dialog - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-3-8-flash-tts/

## Auf dieser Seite

Nach oben

  * Was Gemini 3.8 Flash TTS gut kann
  * Google Gemini Text-zu-Sprache
  * Google Gemini Text zu Dialog
  * Loslegen
  * Verwandte Seiten



Google

# Gemini 3.8 Flash TTS in ComfyUI: Sprachausgabe und Zwei-Sprecher-Dialog

Seite kopierenSeite kopieren

Skripte mit Gemini 3.8 Flash in ComfyUI in Audio umwandeln: Stimmen nach Muttersprach-Akzent, Stilvorgaben, Inline-Ton-Tags und ein Zwei-Sprecher-Dialog-Node.

Seite kopierenSeite kopieren

**Gemini 3.8 Flash TTS** verwandelt ein geschriebenes Skript in Sprache. Zwei Partner-Nodes decken dies ab: `Google Gemini Text to Speech` liest ein Skript mit einer Stimme, und `Google Gemini Text to Dialog` teilt ein Skript für zwei Personen in Sprechanteile auf und mischt beide Stimmen in eine einzelne Spur. Beide sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden keine Modelldateien herunter.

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

## Was Gemini 3.8 Flash TTS gut kann

  * **Stimmen nach Muttersprachakzent gruppiert** : Das Dropdown `language` bündelt Stimmen nach Sprache und Akzent, und `voice` wählt eine Stimme daraus aus. Jede Stimme kann andere Sprachen lesen und behält dabei ihren Akzent
  * **Vortrag in einem eigenen Feld** : Die Regieanweisung gehört in `style` (zum Beispiel `warm and calm` oder `whispering`); eine in `text` geschriebene Anweisung wird als Teil des Satzes vorgelesen
  * **Ton-Tags werden umgesetzt** : `<laugh>`, `<sigh>` und `<short pause>` werden zu Audio statt zu Wörtern
  * **Zwei Modelle in einem Dropdown** : `gemini-3.8-flash-tts` für hohe Wiedergabetreue und `gemini-3.8-flash-lite-tts` für Geschwindigkeit und geringere Kosten, allerdings um den Preis, dass das Ende langer chinesischer oder japanischer Texte abgeschnitten und lange Zahlenlisten falsch gelesen werden
  * **Dialog in einem Durchgang** : Der Dialog-Node gibt jedem Sprecher einen eigenen Namen, eine eigene Stimme und einen eigenen Stil und mischt die Beiträge dann zu einer Datei
  * **Lange Skripte** : Bis zu 5.000 Zeichen pro Durchlauf



## Google Gemini Text-zu-Sprache

Die Vorlage enthält ein kurzes Begrüßungsskript, das von der Stimme `Kore (female, firm)` in `English (US)` gesprochen wird. Ersetzen Sie den Text, und das Audio wird von `Save Audio (Advanced)` in `output/audio/` geschrieben. ![Gemini 3.8 Flash Text-zu-Sprache-Workflow in ComfyUI](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_gemini_38_flash_text_to_speech.png)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Gemini 3.8 Flash: Text to Speech” suchen

**Das Skript schreiben** Schreiben Sie es so, wie ein Schauspieler es sprechen würde: kurze Sätze, Satzzeichen dort, wo die Pausen liegen, ein Gedankenstrich, um eine Zeile abzubrechen. Behalten Sie eine Idee pro Absatz bei, da die Prosodie bei Leerzeilen zurückgesetzt wird, und schreiben Sie Zahlen und Abkürzungen aus, die auf eine bestimmte Weise gelesen werden müssen. **Wissenswertes**

  * **Textlänge** : `text` wird Wort für Wort gesprochen, bis zu 5.000 Zeichen
  * **Seed** : `seed` entscheidet nur, ob der Node erneut ausgeführt wird; derselbe Seed ist nicht derselbe Take
  * **Ausgabeformat** : `Save Audio (Advanced)` schreibt mp3 mit V0. Wechseln Sie `format` auf wav oder flac, um die unveränderte Datei zu behalten
  * **Abrechnung** : wird pro Minute generiertes Audio abgerechnet, siehe [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing)



## Google Gemini Text zu Dialog

Die Vorlage enthält einen Dialog aus zwei Zeilen zwischen `Speaker 1` und `Speaker 2`, jeweils mit eigener Stimme. Beide Sprecher werden der Reihe nach gerendert und zu einer Spur gemischt. ![Gemini 3.8 Flash Text-zu-Dialog-Workflow in ComfyUI](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_gemini_38_flash_text_to_dialog.png)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Gemini 3.8 Flash: Text to Dialog“ suchen

**Die Redebeiträge schreiben**

  * Eine Zeile pro Redebeitrag, geschrieben als `Name: line`, und die Namen müssen mit `speaker_1_name` und `speaker_2_name` übereinstimmen
  * `Name (whispering): line` gibt genau dieser einen Zeile eine eigene Sprechweise, während `speaker_1_style` und `speaker_2_style` den Standard für alles festlegen, was die sprechende Person sagt
  * Eine Zeile ohne Namen setzt den Redebeitrag darüber fort, sodass ein Absatz unter einer sprechenden Person stehen kann
  * `speaker_1_language` und `speaker_2_language` sind unabhängig, sodass die beiden sprechenden Personen im selben Dialog unterschiedliche Sprachen sprechen können

**Wissenswertes**

  * **Textlänge** : das gesamte Skript ist auf 5.000 Zeichen begrenzt
  * **Modell** : dieselbe Auswahl aus `gemini-3.8-flash-tts` und `gemini-3.8-flash-lite-tts` wie beim Sprach-Node
  * **Ausgabeformat** : standardmäßig mp3 mit V0; ändern Sie `format` auf wav oder flac, um die unveränderte Datei zu erhalten
  * **Abrechnung** : beide Nodes berechnen denselben Minutenpreis für dasselbe Modell



## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.47.3 oder höher, das beide Gemini-TTS-Nodes enthält
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Gemini 3.8 Flash`, oder laden Sie die JSON-Datei aus den Karten oben herunter
  3. Wählen Sie das Modell und dann die Sprache und Stimme (oder die beiden Sprecherstimmen im Dialog-Node)
  4. Schreiben Sie das Skript oder die Dialogbeiträge und klicken Sie dann auf **Queue**



## Verwandte Seiten

  * [Google Gemini](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini) behandelt den Text- und multimodalen Gemini-Node
  * [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) listet die Minutenpreise für beide Gemini-TTS-Modelle auf
  * [Nano Banana 3](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-3) behandelt die Gemini-Bildmodelle



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini-3-8-flash-tts.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini-3-8-flash-tts)

[Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed TTS 3.0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-tts-3)
