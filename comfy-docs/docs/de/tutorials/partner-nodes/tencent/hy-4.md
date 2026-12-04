---
url: https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-4/
title: Tencent HY4 in ComfyUI: Bild zu Prompt und Bildanalyse - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.260433+00:00
---

# Tencent HY4 in ComfyUI: Bild zu Prompt und Bildanalyse - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-4/

## Auf dieser Seite

Nach oben

  * Wofür der Tencent HY Node geeignet ist
  * Tencent HY4: Workflow für Bild zu Prompt
    * Schritte zum Ausführen des Workflows
    * Tipps zum Prompting
  * Loslegen



Tencent

# Tencent HY4 in ComfyUI: Bild zu Prompt und Bildanalyse

Seite kopierenSeite kopieren

Tencent HY4 in ComfyUI: Referenzbild zu Kunst-Prompt, Bildbeschreibung oder Diagrammanalyse, mit Reasoning-, Multi-Image- und Token-Steuerung.

Seite kopierenSeite kopieren

**Tencent HY4** ist das große Sprachmodell von Tencent, verfügbar in ComfyUI über den Partner-Node `Tencent HY`. Der Node nimmt einen Text-Prompt und bis zu 20 Bilder entgegen und gibt Text zurück: einen aus einem Referenzbild geschriebenen Kunst-Prompt, eine Bildbeschreibung, eine Diagramm-Aufschlüsselung oder jede andere Antwort, die Sie anfordern. Hy4 wurde am 4. November 2026 veröffentlicht. Es ist die erste Hy-Generation mit visuellem Verständnis, und Tencent meldet Verbesserungen gegenüber Hy4 preview bei der Befolgung von Anweisungen, beim Verständnis langer Kontexte und bei langfristigen agentischen Aufgaben. Der Node ruft das Modell über die Comfy API auf, daher sind weder Modell-Downloads noch eine lokale GPU erforderlich. Die hier behandelte Vorlage ist das Beispiel „Image to Prompt“: Sie liest ein Foto und schreibt einen durch Kommas getrennten Prompt, den Sie in ein Bildmodell einfügen können.

## Wofür der Tencent HY Node geeignet ist

  * **Bild zu Prompt** : schreibt einen strukturierten Prompt, der Motiv, Komposition, Kamera, Beleuchtung, Farbe, Textur und Stil abdeckt
  * **Bildverständnis** : Bildunterschriften, Analysen von Diagrammen und Schemata sowie Detailprüfungen von Fotos, Screenshots und Dokumenten
  * **Mehrere Bilder pro Anfrage** : bis zu 20 Bilder in einem Aufruf, wobei jedes Bild in einem Batch einmal zählt
  * **Anweisungssteuerung** : `system_prompt` enthält eine feste Rolle, während `prompt` die Aufgabe für diesen Lauf übernimmt
  * **Reasoning-Umschalter** : `reasoning` lässt das Modell vor der Antwort nachdenken, für Aufgaben, die das erfordern
  * **Lange Antworten** : `max_tokens` akzeptiert bis zu 64000 Tokens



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

## Tencent HY4: Workflow für Bild zu Prompt

Die Vorlage lädt ein Referenzfoto, fragt Tencent HY nach einem Standard-Kunst-Prompt und kann den Prompt und die Antwort optional mit dem Lauf speichern. ![Vorschau des Workflows „Tencent HY4“ für Bild zu Prompt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tencent_hy4-1.webp)

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Tencent: Hy4“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## blue_poppies_field.png

`LoadImage`-Node · `blue_poppies_field.png`

### Schritte zum Ausführen des Workflows

Dieser Workflow zeigt, wie Sie mit Tencent HY eine Antwort generieren und diese Konversation optional in ComfyUI speichern. Laden Sie ein Referenzbild, führen Sie den Graphen aus und lesen Sie die Antwort anschließend in `Preview Any`. Wenn Sie eine gespeicherte Kopie möchten, behalten Sie `Save Text`, damit der Prompt und die Antwort unter `output/Hy4/` geschrieben werden; überspringen oder entfernen Sie diesen Node, wenn Sie nicht speichern müssen.

### Tipps zum Prompting

  * Geben Sie das Ausgabeformat an. Die Zeile `Only output positive prompt, no extra explanations` in der Vorlage sorgt dafür, dass sich die Antwort direkt einfügen lässt
  * Wenn Sie mehrere Bilder verbinden, verweisen Sie der Reihenfolge nach auf sie (`the first image`, `the second image`), damit die Details beim richtigen Bild landen
  * Legen Sie wiederkehrende Anweisungen in `system_prompt` ab und lassen Sie `prompt` für die Aufgabe, zum Beispiel `You write photography prompts for a stock library`
  * `seed` entscheidet nur, ob der Node erneut ausgeführt wird. Die Antworten variieren weiterhin zwischen den Läufen



## Loslegen

Aktualisieren Sie ComfyUI, suchen Sie in der Vorlagenbibliothek nach `Tencent: Hy4` und öffnen Sie den Workflow Image to Prompt. Die Abrechnung von Tencent HY4 basiert auf der API-Token-Nutzung. Die Preise für Hy4 finden Sie in der [Preistabelle](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/tencent/hy-4.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/tencent/hy-4)

[Bildgenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/runway/image-generation)[HY Image 3.5](https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-image-3-5)
