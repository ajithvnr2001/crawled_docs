---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-tts-3/
title: ByteDance Seed TTS 3.0 in ComfyUI: Text zu Sprache - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:22.571026+00:00
---

# ByteDance Seed TTS 3.0 in ComfyUI: Text zu Sprache - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-tts-3/

## Auf dieser Seite

Nach oben

  * Text zu Sprache
  * Wissenswertes



ByteDance

# ByteDance Seed TTS 3.0 in ComfyUI: Text zu Sprache

Seite kopierenSeite kopieren

Mit Seed TTS 3.0 in ComfyUI wird aus einem Skript fertige Sprache: 538 Stimmen, 119 Sprachen, Audio-Tags und SRT-Untertitel aus einem Node.

Seite kopierenSeite kopieren

Seed TTS 3.0 macht aus einem Skript fertige Sprache. Jede der 538 Stimmen kann jede der 119 unterstützten Sprachen und Dialekte sprechen: `language` legt den Akzent fest, übersetzt den Text aber nicht. Audio-Tags steuern die Vortragsweise: ein Emotions- oder Vortrags-Tag wie `[excited]` oder `[whispering]` prägt die Wörter, die darauf folgen, während ein Vokal-Tag wie `[laughs]` oder `[sighs]` den Laut an genau dieser Stelle einfügt. Alles in eckigen Klammern wird nie gesprochen, und die Tags bleiben englisch, unabhängig von der Sprache des Skripts.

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

## Text zu Sprache

Schreiben Sie das Skript in **ByteDance Seed TTS 3.0** und führen Sie den Workflow aus. Der Lauf speichert die MP3-Datei und die Untertitel; die Vorlage schreibt das SRT über `SaveText` in eine `.txt`-Datei, daher vor dem Laden in Player oder Editor die Endung in `.srt` ändern. ![Vorschau des Seed TTS 3.0 Workflows für Text zu Sprache](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_tts3-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seed TTS 3.0: Text to Speech“ suchen

## Wissenswertes

  * Bis zu 10.000 Zeichen pro Durchlauf. Teilen Sie längere Skripte in Abschnitte auf.
  * `markdown_filter` ist standardmäßig aktiviert, daher werden `#` und `**` entfernt und nicht vorgelesen.
  * `subtitles` bleibt leer für Sprachen ohne Unterstützung für Zeitangaben. Auch bei langen Texten kommen keine Untertitel zurück, wenn das letzte Stück ohne Zeitangaben fünf Sekunden überschreitet.
  * Die vollständige Liste der 82 Tags steht im [Seed TTS 3.0 Guide von ByteDance](https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3).



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seed-tts-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seed-tts-3)

[Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1.5](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-audio-1-5)
