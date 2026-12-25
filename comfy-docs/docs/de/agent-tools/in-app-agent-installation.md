---
url: https://docs.comfy.org/de/agent-tools/in-app-agent-installation/
title: Erste Schritte mit Comfy Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:54.375171+00:00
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
  3. Lesen Sie den Hinweis **Meet Comfy Agent** und wählen Sie **Agree and continue with sign in** aus.
  4. Melden Sie sich bei Ihrem Comfy-Konto an.

![Hinweis Meet Comfy Agent: 1 Agree and continue with sign in, 2 Skip for now](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_consent.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=c6688a5d16a7574762ff91b28a800051)

  1. **Agree and continue with sign in** : akzeptiert den Hinweis und meldet Sie bei Ihrem Comfy-Konto an.
  2. **Skip for now** : schließt den Hinweis, ohne sich anzumelden.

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

Öffnen Sie einen leeren Workflow und wählen Sie dann **Agent** ganz rechts in der Tableiste, neben Ihrem Avatar. Lesen und akzeptieren Sie den Einwilligungshinweis, falls er angezeigt wird. Verwenden Sie **Workflow auswählen** im Agent-Panel, um den leeren Workflow auszuwählen. ![Comfy Agent neben einer leeren Arbeitsfläche: 1 Agent-Schaltfläche, 2 Nachrichtenfeld, 3 Ausführungsfreigaben, 4 Senden](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_panel_open.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=25e8e0f063cf6bf5a12a691f6e41594a)

  1. **Agent** (oben rechts, neben dem Avatar): öffnet das Agent-Panel.
  2. **Nachrichtenfeld** : beschreiben Sie den Workflow, den Sie bauen oder ändern wollen.
  3. **Ausführungsfreigaben** : legen Sie fest, ob der Agent vor dem Ausführen nachfragt.
  4. **Senden** : schickt die Anfrage an den Agent.



### Workflow erstellen

Senden Sie diese Nachricht:

> Erstellen Sie einen Text zu Bild Workflow für einen roten Sneaker auf einem neutralen grauen Hintergrund. Verwenden Sie ein verfügbares Modell und fügen Sie einen **Save Image** Node hinzu. Prüfen Sie den Workflow auf Fehler, aber führen Sie ihn noch nicht aus.

Der Agent erstellt den Workflow auf dem Canvas, füllt den Prompt und die Modelleinstellungen aus und prüft die Node-Verbindungen und erforderlichen Eingänge. Sie sollten einen verbundenen Workflow sehen, der mit einem **Save Image** Node endet. Wenn der Agent ein fehlendes Modell oder eine fehlende Datei meldet, stellen Sie es bereit oder fragen Sie nach einer Alternative, die in Ihrer Installation verfügbar ist. Bitten Sie ihn, den Workflow vor dem Fortfahren erneut zu prüfen.

### Bild generieren

Öffnen Sie **Ausführungsfreigaben** neben dem Nachrichtenfeld und wählen Sie **Nachfragen**. Wählen Sie **Save changes** , falls die Schaltfläche erscheint. ![Menü für Ausführungsfreigaben: 1 Ask before a workflow runs, 2 Auto-run without approval](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_run_permissions.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=45b4cb932b9fbfe3f2e7950a4dfd1aba)

  1. **Ask before a workflow runs** : der Agent fragt vor jeder Ausführung nach.
  2. **Auto-run without approval** : führt Workflows ohne Nachfrage aus.

Senden Sie „Führen Sie diesen Workflow aus.“ Wenn der Agent um Bestätigung bittet, wählen Sie **Run**. Wählen Sie stattdessen **Cancel** , wenn Sie diesen Lauf nicht starten möchten. Wenn die Generierung abgeschlossen ist, gibt der Agent die Ausgabe im Gesprächsverlauf zurück. Das Bild erscheint außerdem im **Save Image** Node. Klicken Sie dort mit der rechten Maustaste auf das Bild, um es auf Ihrem Computer zu speichern.

### Änderung vornehmen

Senden Sie „Ändern Sie den Hintergrund auf Weiß und behalten Sie das Modell und die übrigen Einstellungen bei.“ Der Agent aktualisiert den bestehenden Workflow. Bitten Sie ihn, erneut auszuführen, um das Ergebnis zu vergleichen.

## Den Agent ausschalten

  * **Comfy Desktop 1.2.5 oder neuer:** Öffnen Sie [**Desktop settings**](https://docs.comfy.org/de/installation/desktop/usage/settings#preferences) und schalten Sie auf dem Tab **Preferences** unter **App behavior** die Option **Comfy Agent** aus. Die Änderung wird beim nächsten Start von ComfyUI wirksam. Auf demselben Weg schalten Sie ihn wieder ein.
  * **Git- oder portable ComfyUI:** Starten Sie ComfyUI ohne `--enable-agent`.
  * **Comfy Cloud:** Es gibt keinen Schalter zum Ausschalten. Der Agent arbeitet nur, wenn Sie ihm eine Nachricht senden.

![Desktop settings auf dem Tab Preferences: 1 Preferences, 2 App behavior, 3 Comfy Agent](https://mintcdn.com/dripart/IWV5s0YqavgW30CO/images/agent_tools/desktop_settings_agent_toggle.png?fit=max&auto=format&n=IWV5s0YqavgW30CO&q=85&s=103d96300309c3625910a58048cd415e)

  1. **Desktop settings** : öffnet das Einstellungsfenster.
  2. Tab **Preferences** , Abschnitt **App behavior** : hier sitzt der Agent-Schalter.
  3. **Comfy Agent** : hier ausschalten; die Änderung gilt beim nächsten Start von ComfyUI.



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

Zuletzt geändert am 10. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/agent-tools/in-app-agent-installation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/agent-tools/in-app-agent-installation)

[Übersicht](https://docs.comfy.org/de/agent-tools/in-app-agent)[Agent-Skills](https://docs.comfy.org/de/agent-tools/in-app-agent-skills)
