---
url: https://docs.comfy.org/de/agent-tools/in-app-agent-installation/
title: Erste Schritte mit Comfy Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:13.215866+00:00
---

# Erste Schritte mit Comfy Agent - ComfyUI

> Source: https://docs.comfy.org/de/agent-tools/in-app-agent-installation/

## Auf dieser Seite

Nach oben

  * Ihr Setup wählen
    * Comfy Desktop
    * Git oder portables ComfyUI
  * Ihr erstes Bild erstellen
    * Agent öffnen
    * Workflow erstellen
    * Bild generieren
    * Änderung vornehmen
  * Den Agent ausschalten
  * Fehlerbehebung
    * Die Schaltfläche „Agent“ fehlt
    * Der Agent ist beim ersten Start nicht verfügbar
    * Der Agent kann den erwarteten Workflow nicht bearbeiten
    * Der Agent fragt nach einer Eingabe
    * Eine lokale Unterhaltung ist in Cloud nicht auffindbar
  * Nächste Schritte



Comfy Agent

# Erste Schritte mit Comfy Agent

Seite kopierenSeite kopieren

Öffnen Sie Comfy Agent in Comfy Cloud oder Comfy Desktop.

Seite kopierenSeite kopieren

## Ihr Setup wählen

Sie benötigen ein Comfy-Konto.

  * **Comfy Cloud:** [Bei Cloud anmelden](https://cloud.comfy.org). Keine lokale Installation nötig.
  * **Comfy Desktop:** Verfügbar für Windows und Apple Silicon Macs.
  * **Git oder portables ComfyUI:** Aktivieren Sie das Agent-Panel über ein Start-Flag.



### Comfy Desktop

  1. [Comfy Desktop aktualisieren](https://docs.comfy.org/de/installation/update_comfyui) auf Version 1.2.4 oder später.
  2. Wählen Sie oben rechts **Agent** aus.
  3. Lesen Sie den Hinweis **Lernen Sie Comfy Agent kennen** und wählen Sie **Start** aus.
  4. Melden Sie sich bei Ihrem Comfy-Konto an.

Der Agent ist noch nicht für Intel Macs, Windows on ARM oder Windows-PCs mit aktivierter Smart App Control verfügbar. Ältere ComfyUI-Versionen enthalten ihn nicht. Anfragen des lokalen Agent verbrauchen Ihre Comfy Credits. Weitere Informationen unter [Was es kostet](https://docs.comfy.org/de/agent-tools/in-app-agent#was-es-kostet).

### Git oder portables ComfyUI

Führen Sie für eine Git-Installation diese Befehle im ComfyUI-Ordner in der Python-Umgebung aus, die Sie für ComfyUI verwenden:
    
    
    git fetch --tags && git checkout v0.47.2
    pip install -r requirements.txt
    pip install "comfy-agent[go-nonfree]"
    python main.py --enable-agent
    

Aktualisieren Sie für die portable Windows-Version auf v0.47.2 oder später und führen Sie dann im portablen Ordner diese Befehle aus:
    
    
    python_embeded\python.exe -m pip install "comfy-agent[go-nonfree]"
    python_embeded\python.exe -s ComfyUI\main.py --enable-agent
    

Behalten Sie das Extra `[go-nonfree]` bei. Ohne es zeigt der Agent **Agent nicht verfügbar** an. Öffnen Sie ComfyUI in Ihrem Browser, öffnen Sie das Agent-Panel und melden Sie sich an.

## Ihr erstes Bild erstellen

### Agent öffnen

Öffnen Sie einen leeren Workflow und wählen Sie dann **Agent** ganz rechts in der Tableiste, neben Ihrem Avatar. Lesen und akzeptieren Sie den Einwilligungshinweis, falls er angezeigt wird. Verwenden Sie **Workflow auswählen** im Agent-Panel, um den leeren Workflow auszuwählen.

### Workflow erstellen

Senden Sie diese Nachricht:

> Erstellen Sie einen Text zu Bild Workflow für einen roten Sneaker auf einem neutralen grauen Hintergrund. Verwenden Sie ein verfügbares Modell und fügen Sie einen **Save Image** Node hinzu. Prüfen Sie den Workflow auf Fehler, aber führen Sie ihn noch nicht aus.

Der Agent erstellt den Workflow auf dem Canvas, füllt den Prompt und die Modelleinstellungen aus und prüft die Node-Verbindungen und erforderlichen Eingänge. Sie sollten einen verbundenen Workflow sehen, der mit einem **Save Image** Node endet. Wenn der Agent ein fehlendes Modell oder eine fehlende Datei meldet, stellen Sie es bereit oder fragen Sie nach einer Alternative, die in Ihrer Installation verfügbar ist. Bitten Sie ihn, den Workflow vor dem Fortfahren erneut zu prüfen.

### Bild generieren

Öffnen Sie **Ausführungsfreigaben** neben dem Nachrichtenfeld, wählen Sie **Nachfragen** und klicken Sie auf **Save changes** , wenn Sie die Einstellung geändert haben. Senden Sie „Führen Sie diesen Workflow aus.“ Wenn der Agent um Bestätigung bittet, wählen Sie **Run**. Wählen Sie stattdessen **Cancel** , wenn Sie diesen Lauf nicht starten möchten. Wenn die Generierung abgeschlossen ist, gibt der Agent die Ausgabe im Gesprächsverlauf zurück. Das Bild erscheint außerdem im **Save Image** Node. Klicken Sie dort mit der rechten Maustaste auf das Bild, um es auf Ihrem Computer zu speichern.

### Änderung vornehmen

Senden Sie „Ändern Sie den Hintergrund auf Weiß und behalten Sie das Modell und die übrigen Einstellungen bei.“ Der Agent aktualisiert den bestehenden Workflow. Bitten Sie ihn, erneut auszuführen, um das Ergebnis zu vergleichen.

## Den Agent ausschalten

  * **Comfy Desktop 1.2.5 oder neuer:** Öffnen Sie [**Desktop settings**](https://docs.comfy.org/de/installation/desktop/usage/settings#preferences) und schalten Sie auf dem Tab **Preferences** unter **App behavior** die Option **Comfy Agent** aus. Die Änderung wird beim nächsten Start von ComfyUI wirksam. Auf demselben Weg schalten Sie ihn wieder ein.
  * **Git- oder portable ComfyUI:** Starten Sie ComfyUI ohne `--enable-agent`.
  * **Comfy Cloud:** Es gibt keinen Schalter zum Ausschalten. Der Agent arbeitet nur, wenn Sie ihm eine Nachricht senden.



## Fehlerbehebung

### Die Schaltfläche „Agent“ fehlt

Melden Sie sich bei Ihrem Comfy-Konto an. Aktualisieren Sie in Comfy Desktop [die Anwendung](https://docs.comfy.org/de/installation/update_comfyui) und starten Sie sie neu. Stellen Sie sicher, dass Ihr Computer nicht in der Liste der nicht unterstützten Systeme unter Comfy Desktop aufgeführt ist. Wenn die Schaltfläche weiterhin fehlt, wenden Sie sich an den [Support](https://docs.comfy.org/de/support/contact-support).

### Der Agent ist beim ersten Start nicht verfügbar

Der Download des Agent ist möglicherweise noch nicht abgeschlossen. Beenden Sie Comfy Desktop vollständig und öffnen Sie es erneut. Bei einer Git- oder portablen Installation prüfen Sie, ob Sie `comfy-agent[go-nonfree]` installiert haben.

### Der Agent kann den erwarteten Workflow nicht bearbeiten

Wählen Sie im Agent-Panel den gewünschten Workflow aus und senden Sie Ihre Nachricht erneut. Siehe [Workflow zum Bearbeiten auswählen](https://docs.comfy.org/de/agent-tools/in-app-agent#workflow-zum-bearbeiten-ausw%C3%A4hlen).

### Der Agent fragt nach einer Eingabe

Wählen Sie **Attach a file** aus oder ziehen Sie die angeforderte Datei in das Nachrichtenfeld, und bitten Sie den Agent dann, fortzufahren.

### Eine lokale Unterhaltung ist in Cloud nicht auffindbar

Lokaler und Cloud-Verlauf sind getrennt. Siehe [Daten und Datenschutz](https://docs.comfy.org/de/agent-tools/in-app-agent-data-privacy#chatverlauf-und-synchronisierung).

## Nächste Schritte

## Einen vorhandenen Workflow bearbeiten

Ändern Sie Prompts, Modelle oder Verarbeitungsschritte.

## Einen wiederverwendbaren Skill speichern

Anweisungen für zukünftige Anfragen merken.

Unter [Daten und Datenschutz](https://docs.comfy.org/de/agent-tools/in-app-agent-data-privacy) erfahren Sie, wo Nachrichten, Dateien und Konversationen gespeichert werden.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/agent-tools/in-app-agent-installation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/agent-tools/in-app-agent-installation)

[Übersicht](https://docs.comfy.org/de/agent-tools/in-app-agent)[Agent-Skills](https://docs.comfy.org/de/agent-tools/in-app-agent-skills)
