---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft/
title: Seedance 2.5 Draft-Modus: Vorschau in 480p, dann final in 1080p oder 4K rendern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.418133+00:00
---

# Seedance 2.5 Draft-Modus: Vorschau in 480p, dann final in 1080p oder 4K rendern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft/

## Auf dieser Seite

Nach oben

  * So funktionieren die beiden Phasen
  * Workflow-Vorlagen
  * Eingangsmaterialien
  * Tipps



ByteDance

# Seedance 2.5 Draft-Modus: Vorschau in 480p, dann final in 1080p oder 4K rendern

Seite kopierenSeite kopieren

Mit dem Seedance 2.5 Draft-Modus in ComfyUI günstig testen: 480p-Vorschau rendern, dann das 1080p- oder 4K-Finale über die draft_task_id.

Seite kopierenSeite kopieren

Der Draft-Modus von Seedance 2.5 rendert eine schnelle, kostengünstige 480p-Vorschau, bevor Sie sich für ein vollständiges 1080p- oder 4K-Rendering entscheiden. So können Sie einen Prompt, ein erstes Frame oder eine Reihe von Referenzbildern überarbeiten, ohne für Generierungen in voller Auflösung zu bezahlen. Der Draft-Modus ist in drei Seedance 2.5-Workflows verfügbar. Wählen Sie **Seedance 2.5 Draft** als Modell im Node Text to Video, First-Last-Frame to Video oder Reference to Video:

  * **Text to video (T2V)** : Prompt und Dauer überarbeiten
  * **Image to video (I2V)** : das erste Frame überarbeiten
  * **Reference to video (R2V)** : Referenzbilder und Storyboard überarbeiten

Im Draft-Modus ist die Auflösung auf 480p festgelegt, und jeder Lauf liefert sowohl die Vorschau als auch eine `draft_task_id`, die das finale Rendering verwendet. Der Node für das finale Rendering bietet 1080p und 4K.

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

## So funktionieren die beiden Phasen

Jeder Draft-Workflow läuft in zwei Phasen ab:

  1. **Draft erstellen** : Führen Sie den Node Seedance 2.5 mit dem Modell **Seedance 2.5 Draft** aus, um die 480p-Vorschau und die zugehörige `draft_task_id` zu erhalten. Der Node **Save Text** schreibt diese in eine `.txt`-Datei im Ausgabeordner. Führen Sie den Vorgang mit einem anderen Prompt oder einer anderen Eingabe erneut aus, bis der Draft passt.
  2. **Finale rendern** : Kopieren Sie die `draft_task_id` aus dieser `.txt`-Datei in das Feld `draft_task_id` des Nodes **ByteDance Seedance 2.5 Draft to Final Video** , setzen Sie `resolution` auf 1080p oder 4K und führen Sie ihn aus. Der Node rendert das Finale und übernimmt alles, womit der Draft erstellt wurde, einschließlich Prompt, Eingabe, Dauer, Seitenverhältnis und Audio-Einstellung, sodass nichts erneut eingegeben werden muss.

Jede Vorlage legt die beiden Phasen in getrennten Node-Gruppen ab, benannt **Stage 1: Create and preview the draft video** und **Stage 2: Render the final video from the draft task ID**. Lassen Sie Stage 1 im Bypass, sobald Sie mit dem Draft zufrieden sind, denn ein zweiter Lauf des Draft-Nodes erstellt einen neuen Draft, statt den geprüften wiederzuverwenden.

## Workflow-Vorlagen

## Draft Text-zu-Video in der Cloud ausführen

Testen Sie den Draft Text-zu-Video-Workflow direkt auf Comfy Cloud.

## Draft Text-zu-Video-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

## Draft Bild-zu-Video in der Cloud ausführen

Testen Sie den Draft Bild-zu-Video-Workflow direkt auf Comfy Cloud.

## Draft Bild-zu-Video-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

## Draft Referenz-zu-Video in der Cloud ausführen

Testen Sie den Draft Referenz-zu-Video-Workflow direkt auf Comfy Cloud.

## Draft Referenz-zu-Video-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

## Eingangsmaterialien

Die Vorlagen für Bild zu Video als Entwurf und Referenz zu Video als Entwurf verwenden diese Beispieleingänge:

## Erstes Einzelbild

Beispiel für das erste Einzelbild herunterladen

## Referenzbild

Beispiel für das Referenzbild herunterladen

## Storyboard

Beispiel-Storyboard herunterladen

## Tipps

  * **Führen Sie nur die Phase aus, die Sie benötigen** : Wählen Sie die Nodes aus Stage 1 aus und drücken Sie `Ctrl+B` (`Cmd+B` unter macOS), um sie zu umgehen. Wählen Sie dann die Nodes aus Stage 2 aus und drücken Sie erneut `Ctrl+B`, um sie zu aktivieren, sodass nur das finale Rendering ausgeführt wird
  * **Behalten Sie die Task-ID des Entwurfs** : Der **Save Text** -Node schreibt sie in eine `.txt`-Datei im Ausgabeordner, und Stage 2 liest sie von dort
  * **Entwürfe bleiben 7 Tage nach ihrer Erstellung renderbar** , rendern Sie das finale Ergebnis also innerhalb dieses Zeitraums

Unter [Seedance 2.5](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5) finden Sie die Modellübersicht, die Standard-Workflows und die Videobearbeitung.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft)

[Seedance 2 5](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5)[Seedance 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0)
