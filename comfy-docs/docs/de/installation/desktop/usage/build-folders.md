---
url: https://docs.comfy.org/de/installation/desktop/usage/build-folders/
title: Ordner in Comfy Desktop einrichten: Modelle, Eingabe, Ausgabe und Cloud-Speicher - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:29.555007+00:00
---

# Ordner in Comfy Desktop einrichten: Modelle, Eingabe, Ausgabe und Cloud-Speicher - ComfyUI

> Source: https://docs.comfy.org/de/installation/desktop/usage/build-folders/

## Auf dieser Seite

Nach oben

  * Festlegen, welche Ordner der Build verwendet
    * Ausgabeoptionen für Remote- und Comfy Cloud-Builds festlegen



Builds

# Ordner in Comfy Desktop einrichten: Modelle, Eingabe, Ausgabe und Cloud-Speicher

Seite kopierenSeite kopieren

Legen Sie für einen Comfy Desktop-Build eigene oder gemeinsame Modell-, Eingabe- und Ausgabeordner fest, inklusive Browser-Cache und Ausgaben-Downloads.

Seite kopierenSeite kopieren

Diese Seite behandelt den Tab **Ordner** der Seite eines Builds. Informationen zum Installieren, Hinzufügen oder Verbinden des Builds finden Sie unter [Builds](https://docs.comfy.org/de/installation/desktop/usage/instance-management).

## Festlegen, welche Ordner der Build verwendet

Der Tab **Ordner** auf der Build-Seite legt fest, wo ein Build seine Modelle findet und wo er Eingaben liest und Ausgaben speichert. Er enthält drei Bereiche: **Modelle** , **Eingabe** und **Ausgabe**. Standardmäßig verwenden alle drei die gemeinsamen Ordner aus den **Desktop-Einstellungen**. ![Tab „Ordner“ eines Standalone-Builds mit Nummerierung: 1 Gemeinsame Verzeichnisse einbeziehen, 2 Modellordner hinzufügen, 3 Gemeinsame Eingabe verwenden, 4 Gemeinsame Ausgabe verwenden](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-folders.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=162585c73c827165496b6e3b0bbb1de0)

  1. **Gemeinsame Verzeichnisse einbeziehen** : schaltet die gemeinsamen Modellordner für diesen Build ein oder aus.
  2. **Modellordner hinzufügen** : fügt einen Ordner hinzu, den nur dieser Build verwendet.
  3. **Gemeinsame Eingabe verwenden** : liest Eingaben aus dem gemeinsamen Eingabeordner.
  4. **Gemeinsame Ausgabe verwenden** : speichert Ausgaben im gemeinsamen Ausgabeordner.


  * **Modelle** : **Gemeinsame Verzeichnisse einbeziehen** schaltet die gemeinsamen Modellordner für diesen Build ein oder aus. Die Liste zeigt: 
    * Gemeinsame Ordner mit der Kennzeichnung **Shared**.
    * Den eigenen Modellordner des Builds mit der Kennzeichnung **Build**. Der Build verwendet ihn immer.
    * Ordner, die Sie nur für diesen Build hinzufügen, über **Modellordner hinzufügen**.
    * Eine Zeile mit der Kennzeichnung **YAML** , wenn der Build eine Datei `extra_model_paths.yaml` besitzt.
  * **Eingabe** : Ist **Gemeinsame Eingabe verwenden** aktiviert, liest der Build Eingaben aus dem gemeinsamen Eingabeordner. Deaktivieren Sie die Option, um den eigenen Eingabeordner des Builds zu verwenden.
  * **Ausgabe** : Ist **Gemeinsame Ausgabe verwenden** aktiviert, speichert der Build Ausgaben im gemeinsamen Ausgabeordner. Deaktivieren Sie die Option, um den eigenen Ausgabeordner des Builds zu verwenden.

In der Liste **Modelle** gilt:

  * Der Ordner mit der Kennzeichnung **Downloads** erhält neue Modell-Downloads.
  * Das Menü eines Ordners enthält die Aktionen, die er zulässt, etwa **Für Modell-Downloads verwenden** , **Ordner ändern** oder **Entfernen**.
  * Wählen Sie bei einem gemeinsamen Ordner **Gemeinsame Verzeichnisse in den Desktop-Einstellungen verwalten** , um die gemeinsamen Ordner zu ändern.

Ein Klick auf die Zeile **YAML** öffnet **Benutzerdefinierte Modellpfade** , eine schreibgeschützte Liste der Ordner, die `extra_model_paths.yaml` hinzufügt. So ändern Sie diese Ordner:

  1. Klicken Sie in **Benutzerdefinierte Modellpfade** auf **extra_model_paths.yaml anzeigen** , um die Datei zu finden.
  2. Bearbeiten und speichern Sie die Datei.
  3. Klicken Sie auf **Status aktualisieren**.

Nach einer Änderung zeigt der Tab den Hinweis **Starten Sie die Anwendung neu (oder schließen und öffnen Sie sie erneut), damit diese Änderungen wirksam werden.**

### Ausgabeoptionen für Remote- und Comfy Cloud-Builds festlegen

Der Tab **Startup-Argumente** eines Remote-Builds und der Tab **Speicher** eines Comfy Cloud-Builds enthalten diese Einstellungen: ![Tab „Ordner“ des Comfy Cloud-Builds: Browser-Cache auf Shared gesetzt, Automatischer Download von Ausgaben aktiviert und Gemeinsames Ausgabeverzeichnis verwenden aktiviert, mit Open Cloud oben rechts](https://mintcdn.com/dripart/HtsWGj9PL-oHaM8n/images/desktop/usage/comfy-desktop-cloud-storage.png?fit=max&auto=format&n=HtsWGj9PL-oHaM8n&q=85&s=74e167e3b5fd088d740bbb214ebb3b59)

  * **Browser-Cache** : standardmäßig **Shared** oder **Unique to this build**.
  * **Automatischer Download von Ausgaben** : standardmäßig aktiviert. Die Ausgaben jedes Laufs werden auf diesen Computer heruntergeladen.
  * **Gemeinsames Ausgabeverzeichnis verwenden** : erscheint, solange **Automatischer Download von Ausgaben** aktiviert ist, und speichert die Ausgaben im gemeinsamen Ausgabeordner. Deaktivieren Sie die Option, um einen Ordner für diesen Build auszuwählen.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/desktop/usage/build-folders.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/desktop/usage/build-folders)

[Build verwalten](https://docs.comfy.org/de/installation/desktop/usage/build-management)[Startargumente](https://docs.comfy.org/de/installation/desktop/usage/build-startup-arguments)
