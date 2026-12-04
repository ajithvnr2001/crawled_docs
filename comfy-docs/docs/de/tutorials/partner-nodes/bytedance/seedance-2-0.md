---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0/
title: Seedance 2.0 - KI-Videogenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.291682+00:00
---

# Seedance 2.0 - KI-Videogenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0/

## Auf dieser Seite

Nach oben

  * Was Seedance 2.0 gut kann
  * Verfügbare Workflows
    * Text zu Video (T2V)
    * Referenz zu Video (R2V)
    * Vom Start- und Endbild zum Video (FLF2V)
    * Referenz zu Video 4K (R2V 4K)
    * Storyboard zu Video
  * Seedance 2.0 Mini
    * Seedance 2.0 Mini Text zu Video
    * Seedance 2.0 Mini Referenz zu Video
  * Echte Personen und KI-generierte Porträts in ComfyUI für Seedance 2.0 verwenden
    * KI-generiertes Porträt
    * Porträt einer echten Person



ByteDance

# Seedance 2.0 - KI-Videogenerierung

Seite kopierenSeite kopieren

Erzeugen Sie mit Seedance 2.0 in ComfyUI Videos aus Text, Bildern, Video und Audio: synchrones Audio, konsistente Charaktere und filmische Kameraführung.

Seite kopierenSeite kopieren

Seedance 2.0 ist ByteDances multimodales Video-Generierungsmodell der nächsten Generation und jetzt in ComfyUI verfügbar. Es akzeptiert Text, Bilder, Video und Audio als einheitliche Eingänge und erzeugt in einem einzigen Durchlauf hochwertige Videos mit synchronisiertem Audio, konsistenten Charakteren und filmischer Kamerabewegung.

## Was Seedance 2.0 gut kann

  * **Multimodale Eingabe** : Prompt mit Text plus Bildern, Video und Audio
  * **Audio-Video-Synchronisation** : Video und Audio zusammen generieren
  * **Regieführung** : Kamerabewegungen und Shot-Timing bleiben steuerbar
  * **Konsistenz** : Charaktere und Szenen über einen Clip hinweg stabil halten
  * **Bearbeiten und Verlängern** : Footage bearbeiten oder Clips verlängern, ohne von vorn zu beginnen

Mit diesen Fähigkeiten eignet sich Seedance 2.0 für ein breites Spektrum an Anwendungsfällen, darunter Werbung, Kurzserien-Drama, Film-Previsualisierung, Produktpräsentationen, virtuelle Charakterinhalte sowie Assets für Spiele und Animation.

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

### Text zu Video (T2V)

Generieren Sie ein Video aus einem Text-Prompt, während Seedance 2.0 Szene, Bewegung und Timing übernimmt. ![Vorschau des Seedance 2.0 Text-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_t2v-1.webp)

## Text zu Video in der Cloud ausführen

Testen Sie den Text-zu-Video-Workflow direkt in Comfy Cloud.

## Text-zu-Video-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

### Referenz zu Video (R2V)

Verwenden Sie Referenzbilder, Videos oder Audio, um Aussehen, Bewegung und Rhythmus zu steuern und gleichzeitig kohärente Ergebnisse zu erzielen. ![Vorschau des Seedance 2.0 Referenz-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_r2v-1.webp)

## Referenz-zu-Video in der Cloud ausführen

Probieren Sie den Referenz-zu-Video-Workflow sofort auf Comfy Cloud aus.

## Referenz-zu-Video-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

### Vom Start- und Endbild zum Video (FLF2V)

Geben Sie ein Start- und ein Endbild an, und Seedance 2.0 erzeugt die Bewegung und die Übergänge dazwischen. ![Vorschau des Seedance 2.0 FLF2V-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_flf2v-1.webp)

## FLF2V in der Cloud ausführen

Probieren Sie den Workflow für Start- und Endbild zu Video sofort in Comfy Cloud aus.

## FLF2V-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

### Referenz zu Video 4K (R2V 4K)

Generieren Sie mit Seedance 2.0 4K-Video aus Referenzbildern. Der 4K-Workflow folgt demselben Referenzablauf wie Standard-R2V: Geben Sie Motiv-, Outfit- oder Szenenreferenzen an, und das Modell rendert den finalen Clip in 4K-Auflösung für große Bildschirme und Ausschnitte in der Postproduktion. ![Vorschau des Seedance 2.0 Reference-to-Video-4K-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_r2v_4k-1.webp)

## Reference-to-Video 4K in der Cloud ausführen

Testen Sie den Reference-to-Video-4K-Workflow sofort auf Comfy Cloud.

## Reference-to-Video-4K-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

### Storyboard zu Video

Verwandeln Sie ein Storyboard in zwei Durchgängen in ein Video. Generieren Sie zuerst das Storyboard: Nano Banana 2 und GPT Image zeichnen jedes Panel, ein Gemini-Node schreibt die Shot-Beschreibungen, und ImageStitch setzt das Panel-Blatt zusammen. Anschließend übergeben Sie das fertige Storyboard an Seedance 2.0, um es zu einem Video mit synchronisiertem Audio zu animieren. Beide Schritte befinden sich in einem Workflow. Verwenden Sie [Partial Execution](https://docs.comfy.org/de/interface/features/partial-execution), um zuerst die Storyboard-Gruppe auszuführen, das Umgehen auf die Seedance-Gruppe umzuschalten und dann den Animationsdurchgang auszuführen. ![Vorschau des Workflows Seedance 2.0 Storyboard zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_seedance2_storyboard_to_video-1.webp)

## Storyboard to Video in Comfy Cloud ausführen

Testen Sie den Workflow Storyboard to Video direkt in Comfy Cloud.

## Workflow Storyboard to Video herunterladen

Laden Sie das Workflow-JSON herunter.

## Seedance 2.0 Mini

Seedance 2.0 Mini ist eine leichtere, schnellere Variante von Seedance 2.0 für die alltägliche Videogenerierung. Sie behält die gleiche Audio-Video-Synchronisation, Charakterkonsistenz und Kamerasteuerung wie das vollständige Modell, zu geringeren Kosten pro Lauf. Mini ist heute als zwei Workflows verfügbar: Text zu Video und Referenz zu Video. Beide sind auf schnelle Iteration bei Multi-Shot-Storytelling, Markeninhalten und der Erstellung von Kurzfilmen ausgelegt.

Seedance 2.0 Mini wird unter derselben Preiszeile `Seedance 2.0` abgerechnet wie das vollständige Modell. Die aktuellen Preise finden Sie in den [Preiseinträgen zu Seedance 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/pricing#bytedance).

### Seedance 2.0 Mini Text zu Video

Generieren Sie ein filmisches Video aus einem Text-Prompt mit KI-Kamerasteuerung und konsistenter Charaktergenerierung über Szenen hinweg. ![Vorschau des Seedance 2.0 Mini Text zu Video Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_mini_t2v-1.webp)

## Seedance 2.0 Mini T2V auf Comfy Cloud ausführen

Testen Sie den Mini-Text-zu-Video-Workflow sofort auf Comfy Cloud.

## Seedance 2.0 Mini T2V Workflow herunterladen

Laden Sie das Workflow-JSON herunter oder suchen Sie in der Template Library nach „Seedance 2.0 Mini“.

### Seedance 2.0 Mini Referenz zu Video

Generieren Sie ein filmisches Video aus zwei Referenzbildern (Subjekt + Szene) mit KI-gesteuerter Kamerabewegung und konsistenter Charaktergenerierung. ![Vorschau des Seedance 2.0 Mini Referenz zu Video Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_mini_r2v-1.webp)

## Seedance 2.0 Mini R2V auf Comfy Cloud ausführen

Testen Sie den Mini-Referenz-zu-Video-Workflow sofort auf Comfy Cloud.

## Seedance 2.0 Mini R2V Workflow herunterladen

Laden Sie das Workflow-JSON herunter oder suchen Sie in der Template Library nach „Seedance 2.0 Mini“.

## Subjekt-Referenz herunterladen

Laden Sie das Beispiel-Referenzbild für das Subjekt herunter.

## Szenen-Referenz herunterladen

Laden Sie das Beispiel-Referenzbild für die Szene herunter.

## Echte Personen und KI-generierte Porträts in ComfyUI für Seedance 2.0 verwenden

Seedance 2.0 **unterstützt sowohl** **Porträts echter Personen** (Bildmaterial tatsächlicher Personen, das Sie als Aussehens- oder Kamerareferenz verwenden) als auch **KI-generierte Porträts** (fiktive, von KI erzeugte Personen vor der Kamera, die keine bestimmte reale Person darstellen). Welchen Weg Sie verwenden, entscheidet darüber, ob ByteDance-**Liveness** \- und Identitätsprüfungen erforderlich sind.

| **KI-generiertes Porträt**| **Porträt einer echten Person**  
---|---|---  
**Worum es sich handelt**|  Die Person wirkt wie eine KI-synthetisierte Figur; sie darf keiner identifizierbaren natürlichen Person entsprechen| Sie verwenden Porträt- oder Erscheinungsmaterial einer echten Person  
**Identitätsprüfung**|  Keine zusätzliche Prüfung| Einmalige ByteDance-Liveness-Prüfung (über **ByteDance Create Image/Video Asset**)  
**Workflow**|  Jeder Standard-Workflow von Seedance 2.0 (T2V, R2V, FLF2V)| Seedance 2.0 Real Human Workflow mit dem Node **ByteDance Create Image/Video Asset**  
  
### KI-generiertes Porträt

![Referenz für ein KI-generiertes Porträt in einem Seedance 2.0 Workflow](https://mintcdn.com/dripart/wHjKXKWGGcGAFh8P/images/tutorial/api_nodes/bytedance/seedance2_0/virtual_portrait.png?fit=max&auto=format&n=wHjKXKWGGcGAFh8P&q=85&s=4addbe66cdef1f4025de8bd4f7c733b7) Verwenden Sie den Node Seedance 2.0 wie jeden anderen Generator: Laden Sie Ihr **KI-generiertes Charakterbild** (oder eine gleichwertige Referenz) hoch, verbinden Sie es und starten Sie den Lauf. Nach der Übermittlung klassifiziert der Dienst das Asset. **Wird es als geschützter Inhalt im Zusammenhang mit echten Personen markiert** , gibt der Node einen Fehler zurück: Wechseln Sie stattdessen zum unten beschriebenen Workflow für **Porträts echter Personen**. Sobald das Backend es als KI-Porträt behandelt und die Prüfung bestanden ist, können Sie es direkt als Referenz verwenden, ohne zusätzliche Verifizierungsschritte.

### Porträt einer echten Person

Verwenden Sie den **Real Human** -Workflow (erfordert **ByteDance Create Image/Video Asset**): Eine echte Ähnlichkeit benötigt **eine** Liveness-Verifizierung, um Identitätsmissbrauch und die unbefugte Nutzung des Erscheinungsbilds einer Person zu verhindern und um den sich wandelnden Anforderungen an KI-Transparenz zu entsprechen. **Erste Verwendung (Verifizierung erforderlich)**

  1. Laden Sie Porträtmaterial über **ByteDance Create Image/Video Asset** hoch.
  2. Führen Sie den Workflow aus: Es wird ein Verifizierungslink erzeugt.
  3. Öffnen Sie den Link auf Ihrem Smartphone oder im Browser und schließen Sie die Liveness-Prüfung ab (in der Regel unter ca. 30 Sekunden).
  4. Nach erfolgreicher Verifizierung erhalten Sie zwei IDs: 
     * **Group ID** : die verifizierte Person; behalten Sie sie, wenn Sie dieselbe Person erneut hochladen.
     * **Asset ID** : an dieses Porträt gebunden; verbinden Sie sie für die Videogenerierung und verwenden Sie sie in weiteren Läufen erneut.

**Neues Foto oder Video derselben Person (keine erneute Liveness-Prüfung)**

  1. Laden Sie ein neues Foto oder Video dieser Person hoch.
  2. Geben Sie die gespeicherte **Group ID** in **ByteDance Create Image/Video Asset** ein.
  3. Das System vergleicht die neuen Gesichtsdaten mit dem ursprünglichen Verifizierungseintrag. Stimmen sie überein, wird das neue Asset automatisch aktiviert.



## Seedance 2.0 Real Human

Vollständige Anleitung, Verifizierungsablauf und Vorlagen für den Real Human Workflow.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedance-2-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedance-2-0)

[Seedance 2.5 Draft](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft)[Seedance 2 0 Real Human](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0-real-human)
