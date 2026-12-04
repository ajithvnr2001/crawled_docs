---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0-real-human/
title: Seedance 2.0 Real Human: Verifizierte Videogenerierung echter Personen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.991716+00:00
---

# Seedance 2.0 Real Human: Verifizierte Videogenerierung echter Personen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0-real-human/

## Auf dieser Seite

Nach oben

  * Was Seedance 2.0 Real Human besonders gut kann
  * Videoanleitung
  * So funktioniert die Verifizierung in ComfyUI
    * Erster Durchlauf (Verifizierung erforderlich)
    * Screenshots des Verifizierungsablaufs
    * Spätere Uploads (keine Verifizierung)
    * Verifizierung mit einer vorhandenen Group ID überspringen
  * Verfügbare Workflows
    * Seedance 2.0 Real Human Referenz-zu-Video
    * Seedance 2.0 Real Human Erstes-Letztes-Bild-zu-Video



ByteDance

# Seedance 2.0 Real Human: Verifizierte Videogenerierung echter Personen

Seite kopierenSeite kopieren

Erzeugen Sie Videos echter Personen mit Seedance 2.0: konsistente Identität, native Audio-Synchronisierung, einmalige Lebendigkeitsprüfung in ComfyUI.

Seite kopierenSeite kopieren

![Seedance 2.0 Real Human: Titelbild](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/cover.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=0301d3247b19cc498f8306ce0c0885eb) **Seedance 2.0 Real Human** ist direkt in ComfyUI verfügbar. Sie können ein Porträt über einen ComfyUI Workflow hochladen, eine einmalige Verifizierung abschließen und anschließend Videos mit dieser realen Person generieren, mit einer konsistenten Identität und authentischen Gesichtsausdrücken: ohne ComfyUI zu verlassen. Mit der Real Human Unterstützung in ComfyUI sind Sie nicht länger auf virtuelle Charaktere beschränkt. Die Steuerbarkeit von Seedance 2.0 und die native Audio-Video-Synchronisation erstrecken sich nun auch auf reale Personen, wobei Identität und Performance über einen gesamten Clip hinweg erhalten bleiben, und das mit denselben Node-basierten Workflows, die Sie bereits für andere Seedance 2.0 Generierungen verwenden.

## Was Seedance 2.0 Real Human besonders gut kann

  * **Realistische Menschen, filmische Kontrolle** : Kameraarbeit, Beleuchtung und Szenenwechsel direkt steuern, während die Person glaubwürdig bleibt
  * **Beständige Identität** : Gesichtszüge und Erscheinungsbild bleiben über Bewegung, Kamerafahrten und Übergänge hinweg stabil
  * **Native Audio-Video-Synchronisation** : Video und Audio (Dialog, Umgebungsgeräusche, Musik) werden gemeinsam generiert, mit verlässlicherem Lip-Sync und verlässlicherer Mimik
  * **Regie mit mehreren Referenzen** : Text mit bis zu **9 Bildern** , **3 Videos** und **3 Audioclips** kombinieren, um Aussehen, Bewegung und Rhythmus festzulegen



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

## Videoanleitung

Sehen Sie sich die vollständige Demo an, die die Verifizierung und beide Workflows von Seedance 2.0 Real Human von Anfang bis Ende in ComfyUI behandelt.

## So funktioniert die Verifizierung in ComfyUI

Die Verifizierung ist erforderlich, bevor eine echte Person in einer Seedance 2.0-Generierung erscheinen kann. Sie verhindert Identitätsbetrug und die unbefugte Nutzung des Abbilds einer Person und wird von ByteDance durchgeführt, das damit neue Vorschriften zur KI-Transparenz befolgt. Der gesamte Ablauf wird über den Node **ByteDance Create Image/Video Asset** aus ComfyUI heraus gesteuert: Sie müssen ComfyUI nur kurz verlassen, um die Liveness-Prüfung auf Ihrem Smartphone oder im Browser abzuschließen. ![ByteDance Create Image/Video Asset Nodes zur Erzeugung von Group ID und Asset ID](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/create_asset_nodes.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=b92f7e56d392659839f060c4cccef19a)

### Erster Durchlauf (Verifizierung erforderlich)

  1. Fügen Sie in ComfyUI den Node **ByteDance Create Image/Video Asset** zu Ihrem Workflow hinzu und laden Sie ein Porträtbild hoch
  2. Führen Sie den Workflow aus: ComfyUI gibt einen Verifizierungslink von ByteDance zurück
  3. Öffnen Sie den Link auf Ihrem Smartphone oder im Browser und schließen Sie die Liveness-Prüfung ab (weniger als 1 Minute)
  4. Sobald die Verifizierung erfolgreich war, kehren Sie zu ComfyUI zurück: Die Ausgabe des Nodes enthält nun das verifizierte Asset



#### Screenshots des Verifizierungsablaufs

**Schritt 1: Hochladen und ausführen, um die Verifizierung zu starten** ![Porträt hochladen und ausführen, um die Liveness-Verifizierung zu starten](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_1.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=14a4e0268cb71d57374cbaeb4843c1a1) **Schritt 2: Verifizierungslink abrufen** ![Der Workflow-Lauf gibt einen Verifizierungslink zurück, den Sie im Browser öffnen](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_2.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=de061f6735e1212ec97e17e5c2535092) **Schritt 3: Liveness-Prüfung auf der H5-Seite abschließen** ![Identitätsauthentifizierung auf der H5-Verifizierungsseite abschließen](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_3.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=1083f8f57730993cc20dc67dda035c91) **Schritt 4: Zu ComfyUI zurückkehren und IDs speichern (keine zusätzlichen Credits)** ![Nach der Verifizierung gibt ComfyUI Asset ID und Group ID zur späteren Wiederverwendung aus](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_4.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=4fe58413a38ea8e0c3d9de961e8bfca4) Nach erfolgreicher Verifizierung einer echten Person gibt der Node zwei IDs aus, die Sie in nachgelagerten Seedance 2.0-Video-Nodes verwenden können:

  * **Group ID** : steht für die verifizierte Person. Speichern Sie diese, damit Sie dieselbe Identität später ohne erneute Verifizierung wiederverwenden können
  * **Asset ID** : steht für dieses konkrete Bild. Verbinden Sie sie mit einem Seedance 2.0-Videogenerierungs-Node, um ein Video der verifizierten Person zu erzeugen; sie kann in mehreren Workflows wiederverwendet werden



### Spätere Uploads (keine Verifizierung)

  1. Laden Sie in ComfyUI mit dem Node **ByteDance Create Image/Video Asset** ein neues Foto oder Video derselben Person hoch
  2. Geben Sie die gespeicherte **Group ID** im Node ein
  3. Beim Ausführen vergleicht ByteDance die Gesichtsmerkmale mit der ursprünglichen Verifizierung
  4. Bei Übereinstimmung wird das neue Asset automatisch aktiviert und an ComfyUI zurückgegeben, bereit zur Verwendung in der Seedance 2.0-Videogenerierung



#### Verifizierung mit einer vorhandenen Group ID überspringen

Wenn Sie die Verifizierung bereits einmal abgeschlossen haben, können Sie bei neuen Uploads derselben Person den Liveness-Schritt häufig überspringen, indem Sie die vorhandene **Group ID** angeben. Erkennt ByteDance, dass das neue Bild dieselbe Person zeigt, entfällt die Verifizierung. ![Vorhandene Group ID wiederverwenden, um die Liveness-Verifizierung zu überspringen, wenn die Person übereinstimmt](https://mintcdn.com/dripart/CxCZxD2iQwWi9Vq2/images/tutorial/api_nodes/bytedance/seedance2_0/workflow_5.png?fit=max&auto=format&n=CxCZxD2iQwWi9Vq2&q=85&s=641a21d96ed9f2b5b8a7aa6d1e88dd0f)

## Verfügbare Workflows

In ComfyUI stehen zwei vorgefertigte Vorlagen für Seedance 2.0 Real Human bereit. Beide verbinden den Node **ByteDance Create Image/Video Asset** mit einem Node zur Videogenerierung von Seedance 2.0, sodass Verifizierung und Generierung in einem einzigen Lauf erfolgen.

### Seedance 2.0 Real Human Referenz-zu-Video

Verwenden Sie ein verifiziertes Porträt (optional mit weiteren Referenzbildern, -videos oder -audio), um ein Seedance 2.0-Video mit einer konsistenten Identität einer realen Person zu erzeugen. ![Vorschau des Seedance 2.0 Real Human R2V-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_r2v_real_human-1.webp)

## Seedance 2.0 Real Human R2V in der Cloud ausführen

Testen Sie den Workflow Seedance 2.0 Real Human Referenz-zu-Video sofort in Comfy Cloud.

## Seedance 2.0 Real Human R2V Workflow

Laden Sie die Workflow-Datei für Seedance 2.0 Real Human Referenz-zu-Video herunter.

### Seedance 2.0 Real Human Erstes-Letztes-Bild-zu-Video

Geben Sie ein verifiziertes Startbild und ein Endbild an, um das Video zwischen beiden zu generieren und dabei die Identität der realen Person zu bewahren. ![Vorschau des Seedance 2.0 Real Human FLF2V-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_0_flf2v_real_human-1.webp)

## Seedance 2.0 Real Human FLF2V in der Cloud ausführen

Testen Sie den Workflow Seedance 2.0 Real Human Erstes-Letztes-Bild-zu-Video sofort in Comfy Cloud.

## Seedance 2.0 Real Human FLF2V Workflow

Laden Sie die Workflow-Datei für Seedance 2.0 Real Human Erstes-Letztes-Bild-zu-Video herunter.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedance-2-0-real-human.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedance-2-0-real-human)

[Seedance 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0)[Vcube](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/vcube)
