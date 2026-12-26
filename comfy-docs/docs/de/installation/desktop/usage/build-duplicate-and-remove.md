---
url: https://docs.comfy.org/de/installation/desktop/usage/build-duplicate-and-remove/
title: Ein Build in Comfy Desktop duplizieren oder entfernen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:37.346228+00:00
---

# Ein Build in Comfy Desktop duplizieren oder entfernen - ComfyUI

> Source: https://docs.comfy.org/de/installation/desktop/usage/build-duplicate-and-remove/

## Auf dieser Seite

Nach oben

  * Build duplizieren
  * Build entfernen



Builds

# Ein Build in Comfy Desktop duplizieren oder entfernen

Seite kopierenSeite kopieren

Ein Comfy Desktop Build kopieren, ohne das Original anzutasten, ein Build samt Dateien behalten oder es deinstallieren und alles löschen.

Seite kopierenSeite kopieren

Diese Seite behandelt das Kopieren, Vergessen und Deinstallieren eines Builds. Informationen zum Installieren, Hinzufügen oder Verbinden eines Builds finden Sie unter [Builds](https://docs.comfy.org/de/installation/desktop/usage/instance-management). Die drei Aktionen dieser Seite finden Sie unter **More** auf der Build-Seite. ![More-Menü auf der Build-Seite, nummeriert: 1 Duplicate, 2 Forget, 3 Uninstall](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-more-menu.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=ff62f6d2badb60a443d291e199d4a816)

  1. **Duplicate** : kopiert den Build unter einem neuen Namen.
  2. **Forget** : entfernt den Build aus Comfy Desktop und behält seinen Ordner.
  3. **Uninstall** : entfernt den Build und löscht seine Dateien.



## Build duplizieren

Ein Duplikat ist eine Kopie eines Builds, die Sie ändern können, ohne das Original anzutasten. Sie können einen **Standalone** -Build oder einen Developer Platform Build aus dem Workspace Ihres Teams duplizieren.

  1. Wählen Sie im [Schnellaktionsmenü](https://docs.comfy.org/de/installation/desktop/usage/instance-management#quick-actions-from-the-build-list) oder im Menü **More** die Option **Duplicate** aus.
  2. Geben Sie unter **Duplicate build** einen Namen für die Kopie ein.
  3. Klicken Sie auf **Duplicate**.

Comfy Desktop erstellt die Kopie neben dem Original. Wenn die Kopie bereit ist, öffnet Comfy Desktop die Build-Seite der Kopie. Um einen Build in einem Schritt zu kopieren und zu ändern, verwenden Sie **Duplicate & update** unter [ComfyUI aktualisieren](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) oder **Duplicate & change PyTorch** unter [PyTorch ändern](https://docs.comfy.org/de/installation/desktop/usage/build-management#change-pytorch).

## Build entfernen

Zwei Aktionen entfernen einen Build. **Forget** behält die Dateien auf dem Datenträger. **Uninstall** löscht sie. **Forget** entfernt den Build aus Comfy Desktop. Sein Ordner bleibt auf Ihrem Computer, und Sie können ihn mit [**Vorhandenen Build hinzufügen**](https://docs.comfy.org/de/installation/desktop/usage/instance-management#add-a-comfyui-you-already-have) erneut hinzufügen.

  1. Öffnen Sie die [Build-Seite](https://docs.comfy.org/de/installation/desktop/usage/build-management) und klicken Sie dann auf **More**.
  2. Wählen Sie **Forget** und bestätigen Sie anschließend in **Forget build**.

Bei einem Remote-Build entfernt **Forget** die Verbindung. Der Server wird nicht verändert. Ein **Standalone** -Build, den Comfy Desktop aus Legacy Desktop erstellt hat, hat kein **Forget**. **Uninstall** entfernt einen Build von diesem Computer. Bei einem Remote-Build entfernt es den Build aus Comfy Desktop und ändert den Server nicht.

**Uninstall** löscht den Build und alle seine Dateien dauerhaft, und Sie können es nicht rückgängig machen. Andere Builds sind nicht betroffen. Wenn Sie eine Deinstallation abbrechen, können Sie Dateien, die Comfy Desktop bereits entfernt hat, nicht wiederherstellen.

  1. Stoppen Sie den Build, wenn er läuft.
  2. Wählen Sie im [Schnellaktionsmenü](https://docs.comfy.org/de/installation/desktop/usage/instance-management#quick-actions-from-the-build-list) oder im Menü **More** die Option **Uninstall**.
  3. Prüfen Sie den Ordner, den der Dialog anzeigt, und klicken Sie dann auf **Uninstall**.

Der Build zeigt **Uninstalling** und den Prozentwert. Wenn der Vorgang abgeschlossen ist, verschwindet der Build aus der **Seitenleiste** und von der Seite **Builds**. So stoppen Sie die Deinstallation:

  1. Wählen Sie im Schnellaktionsmenü **Cancel**.
  2. Klicken Sie auf **Stop uninstalling**.

Der Build bleibt in Ihren Builds erhalten. Sie können Dateien, die Comfy Desktop bereits entfernt hat, nicht wiederherstellen; deinstallieren Sie den Build daher erneut, um den Vorgang abzuschließen. Wenn die Deinstallation fehlschlägt, lesen Sie [Fehlerhaften Build reparieren](https://docs.comfy.org/de/installation/desktop/usage/build-troubleshooting#fix-a-build-that-fails).

Zuletzt geändert am 25. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/desktop/usage/build-duplicate-and-remove.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/desktop/usage/build-duplicate-and-remove)

[Terminal](https://docs.comfy.org/de/installation/desktop/usage/build-terminal)[Build beheben](https://docs.comfy.org/de/installation/desktop/usage/build-troubleshooting)
