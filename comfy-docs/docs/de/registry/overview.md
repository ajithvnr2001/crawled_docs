---
url: https://docs.comfy.org/de/registry/overview/
title: Comfy Registry: Custom Nodes ver\u00f6ffentlichen und versionieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:36.685293+00:00
---

# Comfy Registry: Custom Nodes veröffentlichen und versionieren - ComfyUI

> Source: https://docs.comfy.org/de/registry/overview/

## Auf dieser Seite

Nach oben

  * Einführung
  * Warum das Registry verwenden?
  * Nodes veröffentlichen
  * Häufig gestellte Fragen



Verpacken & Veröffentlichen

# Comfy Registry: Custom Nodes veröffentlichen und versionieren

Seite kopierenSeite kopieren

Das Comfy Registry ist der öffentliche Custom-Node-Index hinter ComfyUI-Manager, mit semantischer Versionierung und Sicherheitsscans.

Seite kopierenSeite kopieren

## Einführung

Das Registry ist eine öffentliche Sammlung von Custom Nodes und bildet die Grundlage für [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager). Entwickler können ihre Custom Nodes veröffentlichen, versionieren, als veraltet markieren und Metriken dazu verfolgen. ComfyUI-Nutzer können Custom Nodes aus dem Registry über ComfyUI-Manager entdecken, installieren und bewerten.

## Warum das Registry verwenden?

Das Comfy Registry hilft der Community, indem es die Entwicklung von Custom Nodes standardisiert: **Node-Versionierung:** Entwickler veröffentlichen häufig neue Versionen ihrer Custom Nodes, die oft Workflows brechen, die auf ihnen basieren. Da Registry-Nodes [semantisch versioniert](https://semver.org/) sind, können Sie Node-Versionen jetzt sicher upgraden, als veraltet markieren oder an ihrer Stelle fixieren und wissen im Voraus, wie sich Ihre Aktionen auf Ihre Workflows auswirken. Die Workflow-JSON speichert die Version des verwendeten Nodes, sodass Sie Ihre Workflows jederzeit zuverlässig reproduzieren können. **Node-Sicherheit:** Das Registry dient als Backend für den [ComfyUI-manager](https://github.com/Comfy-Org/ComfyUI-Manager). Alle Nodes werden auf schädliches Verhalten wie benutzerdefinierte pip-Wheels, beliebige Systemaufrufe usw. geprüft. Nodes, die diese Prüfungen bestehen, erhalten neben ihrem Namen im UI-Manager ein Verifizierungs-Symbol (). Eine Liste der Sicherheitsstandards finden Sie unter [Standards](https://docs.comfy.org/de/registry/standards). **Suche:** Durchsuchen Sie alle Nodes im Registry, um vorhandene Nodes für Ihren Workflow zu finden.

## Nodes veröffentlichen

Starten Sie mit der Veröffentlichung Ihres ersten Nodes, indem Sie dem [Tutorial](https://docs.comfy.org/de/registry/publishing) folgen.

## Häufig gestellte Fragen

Haben Registry-Nodes eindeutige Bezeichner?

Ja, ein Custom Node im Registry hat einen global eindeutigen Namen. Dadurch können Comfy Workflow JSON-Dateien jeden Custom Node eindeutig und ohne Kollisionen identifizieren.

Gibt es Einschränkungen dabei, was ich veröffentlichen kann?

Weitere Informationen finden Sie in den [Standards](https://docs.comfy.org/de/registry/standards).

Wie wird die Stabilität der Nodes gewährleistet?

Sobald eine Version eines Custom Node veröffentlicht wurde, kann sie nicht mehr geändert werden. Dadurch können sich Nutzer langfristig auf die Stabilität des Custom Node verlassen.

Wie werden Nodes versioniert?

Custom Nodes werden mit [semantischer Versionierung](https://semver.org/) versioniert. So können Nutzer die Auswirkungen eines Upgrades auf eine neue Version einschätzen.

Wie erkläre ich eine Node-Version als veraltet?

Sie können eine Version auf der Website des Comfy Registry als veraltet markieren, indem Sie auf **More Actions > Deprecate** klicken. Nutzern, die diese Version installiert haben, wird die Meldung zur Veraltung angezeigt und sie werden dazu angehalten, auf eine neuere Version zu upgraden.Das Markieren von Versionen als veraltet ist nützlich, wenn nach dem Veröffentlichen ein Problem entdeckt wird.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/registry/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/registry/overview)

[Subgraph-Blueprints](https://docs.comfy.org/de/custom-nodes/subgraph_blueprints)[Nodes veröffentlichen](https://docs.comfy.org/de/registry/publishing)
