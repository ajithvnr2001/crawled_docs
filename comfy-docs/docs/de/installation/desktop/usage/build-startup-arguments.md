---
url: https://docs.comfy.org/de/installation/desktop/usage/build-startup-arguments/
title: Startargumente in Comfy Desktop: Flags, ComfyUI Manager und Ports - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:29.860552+00:00
---

# Startargumente in Comfy Desktop: Flags, ComfyUI Manager und Ports - ComfyUI

> Source: https://docs.comfy.org/de/installation/desktop/usage/build-startup-arguments/

## Auf dieser Seite

Nach oben

  * Startargumente festlegen
    * Flags aus der Liste auswählen
    * Steuern, was ComfyUI Manager installiert
    * Fenster, Cache und Port festlegen
    * Umgebungsvariablen hinzufügen



Builds

# Startargumente in Comfy Desktop: Flags, ComfyUI Manager und Ports

Seite kopierenSeite kopieren

In Comfy Desktop legen Sie Startargumente, Manager-Sicherheitsstufe, Startmodus, Browser-Cache, Portverhalten und Umgebungsvariablen für einen Build fest.

Seite kopierenSeite kopieren

Diese Seite beschreibt den Tab **Startup arguments** auf der Seite eines Builds. Wie Sie einen Build installieren, hinzufügen oder verbinden, erfahren Sie unter [Builds](https://docs.comfy.org/de/installation/desktop/usage/instance-management).

## Startargumente festlegen

Der Tab **Startup arguments** auf der Build-Seite legt fest, wie ComfyUI für diesen Build startet: seine Kommandozeilen-Flags, die Richtlinie von ComfyUI Manager, das Fenster und die Umgebung. ![Tab „Startup arguments“ eines Standalone-Builds, nummeriert: 1 Startup arguments, 2 Manager security level, 3 Launch mode, 4 Browser cache](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-startup-arguments.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=98747f80c3b725febf159d656f1632a2)

  1. **Startup arguments** : die Kommandozeilen-Flags, mit denen ComfyUI startet.
  2. **Manager security level** : was ComfyUI-Manager installieren darf.
  3. **Launch mode** : ein eigenes App-Fenster oder eine Konsole.
  4. **Browser cache** : gemeinsam mit anderen Builds genutzt oder nur für diesen Build.

Jede Änderung wird beim nächsten Start des Builds wirksam. Läuft der Build, während Sie ein Feld ändern, zeigt das Feld **Restart to apply** an, und die Schaltfläche oben im Panel lautet ebenfalls **Restart to apply**. Klicken Sie darauf, um den Build mit den neuen Einstellungen neu zu starten.

### Flags aus der Liste auswählen

Das Feld **Startup arguments** enthält die Kommandozeilen-Argumente, die an ComfyUI übergeben werden, etwa `--listen`. Sie können sie eingeben oder aus einer nach Kategorien sortierten Liste auswählen. Fügen Beta-Funktionen Argumente hinzu, listet eine Pille **+N beta** neben dem Feld sie auf. Alle Flags finden Sie in der [Referenz zu den Start-Flags](https://docs.comfy.org/de/development/comfyui-server/startup-flags).

  1. Klicken Sie auf das Zahnrad (**Configure arguments**) neben **Startup arguments**.
  2. Schalten Sie Flags in den Kategorien um, oder bearbeiten Sie **Raw arguments**. Beides ändert dieselben Argumente für diesen Build.
  3. Klicken Sie auf **Back** , um zum Tab zurückzukehren.



### Steuern, was ComfyUI Manager installiert

Zwei Einstellungen entscheiden, welche Node-Pakete ComfyUI Manager für diesen Build installieren darf. Legen Sie zuerst **Manager security level** fest:

  * **Strict** : blockiert alle Installationen, Aktualisierungen und Deinstallationen von Node-Paketen. ComfyUI Manager ist schreibgeschützt.
  * **Standard (recommended)** : erlaubt registrierte Node-Pakete und blockiert Installationen aus nicht registrierten Quellen wie beliebigen git-URLs. Dies ist der Standard.
  * **Relaxed** : wie Standard, erlaubt aber zusätzlich Installationen aus nicht registrierten Quellen, solange ComfyUI nur von diesem Computer aus erreichbar ist. `--listen` blockiert sie wieder.
  * **Permissive** : erlaubt jede Risikostufe.

Legen Sie dann **Manager network mode** fest, der bestimmt, wie ComfyUI Manager die Node-Registry erreicht.

**Personal cloud** hebt die Installationssperre von `--listen` auf. Wählen Sie es nur auf einem Computer, den Sie selbst kontrollieren.

  * **Public (default)** : verwendet die öffentliche Registry. Mit `--listen` sind Installationen von Node-Paketen auf jeder Sicherheitsstufe blockiert.
  * **Private** : verwendet eine private Node-Datenbank, die Sie selbst konfigurieren.
  * **Offline** : stellt keine externen Netzwerkverbindungen her. Installationen und Aktualisierungen, die Downloads benötigen, sind nicht verfügbar.
  * **Personal cloud** : behandelt diesen Computer als Ihren eigenen vertrauenswürdigen Remote-Rechner und hebt die Installationssperre von `--listen` auf. Die Sicherheitsstufe gilt weiterhin.



### Fenster, Cache und Port festlegen

Diese Einstellungen bestimmen, wie der Build geöffnet wird und was passiert, wenn sein Port belegt ist:

  * **Launch mode** : **App window** (der Standard) oder **Console only**.
  * **Browser cache** : **Unique to this build** oder **Shared** mit anderen Builds. Ein neuer Standalone-Build startet mit **Unique to this build**.
  * **If port is busy** : **Ask what to do** oder **Use next available port (asks if —port is set)**. Standalone- und Portable-Builds verwenden standardmäßig **Use next available port (asks if —port is set)** , git-Builds verwenden **Ask what to do**.



### Umgebungsvariablen hinzufügen

Umgebungsvariablen übergeben ComfyUI beim Start des Builds zusätzliche Einstellungen.

Comfy Desktop speichert die Werte von Umgebungsvariablen unverschlüsselt auf der Festplatte. Fügen Sie keine API-Schlüssel, Tokens oder Passwörter hinzu.

  * Klicken Sie unter **Environment variables** auf **Add variable** und geben Sie dann Namen und Wert ein.

Werte von Namen, die wie Anmeldedaten aussehen, etwa `HF_TOKEN`, bleiben ausgeblendet, bis Sie sie einblenden. Ein doppelt vergebener Name zeigt **Duplicate key** an.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/desktop/usage/build-startup-arguments.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/desktop/usage/build-startup-arguments)

[Ordner](https://docs.comfy.org/de/installation/desktop/usage/build-folders)[Snapshots](https://docs.comfy.org/de/installation/desktop/usage/build-snapshots)
