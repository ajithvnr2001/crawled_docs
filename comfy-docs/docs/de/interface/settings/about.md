---
url: https://docs.comfy.org/de/interface/settings/about/
title: ComfyUI-Seite \u201e\u00dcber\u201c: Versions-Badges und Systeminformationen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.962804+00:00
---

# ComfyUI-Seite „Über“: Versions-Badges und Systeminformationen - ComfyUI

> Source: https://docs.comfy.org/de/interface/settings/about/

## Auf dieser Seite

Nach oben

  * Versions-Badges
  * Badges von Custom Nodes
  * Systeminformationen
  * Leitfaden für Erweiterungsentwickler



ComfyUI-Einstellungen

# ComfyUI-Seite „Über“: Versions-Badges und Systeminformationen

Seite kopierenSeite kopieren

Wo Sie Versions-Badges, Custom-Node-Badges und Systeminformationen in ComfyUI finden und wie Erweiterungen eigene Badges zur Seite „Über“ beitragen.

Seite kopierenSeite kopieren

Die auf dieser Seite beschriebenen Einstellungen befinden sich im **In-App-Einstellungsmenü von ComfyUI**. Sie können es öffnen, indem Sie zu **Einstellungen** (Zahnrad-Symbol) navigieren oder das Tastenkürzel `Ctrl + ,` verwenden und dann die entsprechende Kategorie auswählen, um diese Optionen anzuzeigen und zu konfigurieren.

Die Seite „Über“ ist eine Informationsanzeige im Einstellungssystem von ComfyUI. Sie zeigt Versionsinformationen der Anwendung, zugehörige Links und Systemstatistiken an. Diese Einstellungen liefern Ihnen wichtige Informationen, wenn Sie Feedback absenden oder Probleme melden. ![about](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/setting/settings-about.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=36423b9d7d78b257e2d34d37b91b8a22)

### Versions-Badges

Die Seite „Über“ zeigt die folgenden zentralen Versionsinformationen an:

  * **ComfyUI-Version** : Zeigt die Versionsnummer des ComfyUI-Backends und ist mit dem offiziellen GitHub-Repository verknüpft
  * **ComfyUI_frontend-Version** : Zeigt die Versionsnummer der Frontend-Oberfläche und ist mit dem Frontend-GitHub-Repository verknüpft
  * **Discord-Community** : Bietet einen Link zum Discord-Server von ComfyOrg
  * **Offizielle Website** : Verknüpft mit der offiziellen Website von ComfyOrg



Da die Versionsinformationen hier hauptsächlich den stabilen Versionen entsprechen, wird bei Verwendung der Nightly-Version der zugehörige Commit-Hash hier nicht angezeigt. Wenn Sie die Nightly-Version verwenden, können Sie im entsprechenden ComfyUI-Hauptverzeichnis mit dem Befehl `git log` den zugehörigen Commit-Hash und weitere Informationen anzeigen. Ein weiteres häufiges Problem ist, dass verschiedene Abhängigkeitspakete bei Aktualisierungen fehlschlagen und zurückgerollt werden können.

### Badges von Custom Nodes

Wenn Custom Nodes installiert sind, zeigt die Seite „Über“ zusätzliche Badge-Informationen an, die von Custom Nodes bereitgestellt werden. Diese Badges werden von jedem Custom Node über die Eigenschaft `aboutPageBadges` registriert.

### Systeminformationen

Am unteren Rand der Seite werden detaillierte Systemstatistiken angezeigt, darunter:

  * Informationen zur Hardware-Konfiguration
  * Informationen zur Software-Umgebung
  * Daten zur Systemleistung



## Leitfaden für Erweiterungsentwickler

Entwickler von Erweiterungen können der Seite „Über“ eigene Badges hinzufügen, indem Sie der Konfiguration Ihrer Erweiterung die Eigenschaft `aboutPageBadges` hinzufügen:
    
    
    app.registerExtension({
      name: 'MyExtension',
      aboutPageBadges: [
        {
          label: 'My Extension v1.0.0',
          url: 'https://github.com/myuser/myextension',
          icon: 'pi pi-github'
        }
      ]
    })
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/settings/about.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/settings/about)

[Erweiterung](https://docs.comfy.org/de/interface/settings/extension)[Benutzer](https://docs.comfy.org/de/interface/user)
