---
url: https://docs.comfy.org/de/cloud/import-models/
title: Modelle in Comfy Cloud importieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:02.978760+00:00
---

# Modelle in Comfy Cloud importieren - ComfyUI

> Source: https://docs.comfy.org/de/cloud/import-models/

## Auf dieser Seite

Nach oben

  * Überblick
  * Anforderungen
  * Modelle importieren
    * 1\. Importfunktion aufrufen
    * 2\. Link einfügen
    * 3\. Modelldatei hochladen
  * Importierte Modelle anzeigen
  * Importiertes Modell umbenennen
  * So erhalten Sie Links zum Importieren von Modellen
    * 1\. Link von Civitai abrufen
    * 2\. Link von Hugging Face abrufen
  * Private Modelle importieren
    * 1\. API-Schlüssel generieren
    * 2\. API-Schlüssel speichern
    * 3\. Privates Modell importieren
  * FAQ



Cloud-exklusiv

# Modelle in Comfy Cloud importieren

Seite kopierenSeite kopieren

Importieren Sie Modelle von Civitai, Hugging Face oder aus einer lokalen .safetensors-Datei in Comfy Cloud. Creator-Plan oder höher.

Seite kopierenSeite kopieren

Dies ist eine Funktion von **Comfy Cloud** und nur in der Cloud-Version verfügbar. Mehr über Comfy Cloud erfahren Sie unter [Comfy Cloud](https://docs.comfy.org/de/get_started/cloud).

## Überblick

Mit Comfy Cloud können Sie Modelle von Civitai und Hugging Face importieren oder eine `.safetensors`-Datei von Ihrem Computer hochladen. Dieses Feature ist für Nutzer mit einem **Creator** -Abonnement oder höher verfügbar.

## Anforderungen

  * **Abonnement** : Creator-Tarif oder höher
  * **Unterstützte Quellen** : Links zu Civitai und Hugging Face oder eine lokale `.safetensors`-Datei
  * **Dateiformat** : nur `.safetensors`



## Modelle importieren

### 1\. Importfunktion aufrufen

![Importieren](https://mintcdn.com/dripart/-QDp41xfxDglkAeZ/images/cloud/import_model/import_model.png?fit=max&auto=format&n=-QDp41xfxDglkAeZ&q=85&s=0621b50c1cc510ddcdd5bb69f96625b7)

  1. Klicken Sie in der linken Seitenleiste auf die Schaltfläche **Modelle** , um die Modellbibliothek zu öffnen.
  2. Klicken Sie in der Modellbibliothek auf die Schaltfläche **Importieren**.



### 2\. Link einfügen

  1. Fügen Sie den Modell-Link ein, den Sie von Hugging Face oder Civitai erhalten haben. ![Importdialog](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-1.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=077d3bf113f8139db1ce9f94e3c42202)
  2. Wenn der Link gültig ist, sehen Sie eine Bestätigungsanzeige und können auf die Schaltfläche `Fortfahren` klicken, um fortzufahren. ![Importdialog](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-2.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=3b35abf880dc14c6d0186e1e6a104f92)
  3. Wählen Sie den Modelltyp und den Zielordner aus. ![Importdialog](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-3.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=10c28ec6293b6d2658d2899ebbae072f)
  4. Warten Sie, bis das Modell heruntergeladen wurde. ![Importdialog](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-4.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=d80d9bb488937b1b2493dfc4929b7a17)
  5. Sobald das Modell heruntergeladen ist, finden Sie es in Ihrer Modellbibliothek.



### 3\. Modelldatei hochladen

  1. Ziehen Sie im Importdialog eine `.safetensors`-Datei in den Ablagebereich, oder klicken Sie auf **Datei auswählen** , um eine Datei auszuwählen.
  2. Wählen Sie den Modelltyp, zum Beispiel **LoRA** , und klicken Sie dann auf **Hochladen**.

![Datei und Modelltyp auswählen](https://mintcdn.com/dripart/c3NHMfNKu93v3dO_/images/cloud/import_model/import_model_local_upload.webp?fit=max&auto=format&n=c3NHMfNKu93v3dO_&q=85&s=9907809ad55f01471b9bcd16fa402bc9)

  3. Warten Sie, bis der Upload abgeschlossen ist. Das Modell erscheint in Ihrer Modellbibliothek. Für lokale Datei-Uploads sind keine API-Schlüssel für Hugging Face oder Civitai erforderlich.



## Importierte Modelle anzeigen

Wählen Sie in der Modellbibliothek in der Filterliste links **Importiert** aus, um nur die von Ihnen importierten Modelle anzuzeigen. ![Importierte Modelle](https://mintcdn.com/dripart/c3NHMfNKu93v3dO_/images/cloud/import_model/imported_model.png?fit=max&auto=format&n=c3NHMfNKu93v3dO_&q=85&s=99713ec57cb350420ca01e1588b52b03)

## Importiertes Modell umbenennen

  1. Bewegen Sie in der Modellbibliothek den Mauszeiger über die Modellkarte und klicken Sie oben rechts auf **Modellinformationen**.
  2. Doppelklicken Sie unter **Grundlegende Informationen** auf den aktuellen Namen unter **Anzeigename** oder bewegen Sie den Mauszeiger über den Namen und klicken Sie auf den Stift.
  3. Geben Sie den neuen Namen ein und drücken Sie zum Speichern die **Eingabetaste**.

Nur der Anzeigename ändert sich. Der ursprüngliche Dateiname (**Dateiname**) bleibt gleich. Wenn kein Stift erscheint, ist das Modell schreibgeschützt oder Sie haben keine Bearbeitungsrechte.

## So erhalten Sie Links zum Importieren von Modellen

### 1\. Link von Civitai abrufen

  1. Öffnen Sie [Civitai](https://civitai.com/) und suchen Sie das Modell, das Sie importieren möchten.
  2. Klicken Sie mit der rechten Maustaste auf die Download-Schaltfläche und wählen Sie „Linkadresse kopieren“, um den Download-Link des Modells zu erhalten.

![Civitai-Link kopieren](https://mintcdn.com/dripart/-QDp41xfxDglkAeZ/images/cloud/import_model/copy_civitai_link.png?fit=max&auto=format&n=-QDp41xfxDglkAeZ&q=85&s=48e3791d2dda7a9df235b1b4e73b0942)

### 2\. Link von Hugging Face abrufen

  1. Öffnen Sie [Hugging Face](https://huggingface.co/) und suchen Sie das Modell-Repository, das Sie importieren möchten.
  2. Navigieren Sie zur Seite mit den Modelldateien. Das unterstützte Format ist “.safetensors”. Klicken Sie auf den jeweiligen Modellnamen, um dessen Detailseite zu öffnen.

![Hugging-Face-Modelllink kopieren](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/copy_huggingface_link-1.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=786214df669fd53613b295e6bd6e8cef)

  3. Klicken Sie auf der Detailseite auf die Schaltfläche `Copy Download Link`, um den Download-Link des Modells zu erhalten.

![Hugging-Face-Modelllink kopieren](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/copy_huggingface_link-2.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=4681f3e56576eb36ad4e26287bebc65b)

## Private Modelle importieren

Wenn Sie private Modelle von Hugging Face oder Civitai importieren möchten, müssen Sie zuerst Ihre API-Schlüssel konfigurieren.

### 1\. API-Schlüssel generieren

Zuerst müssen Sie API-Schlüssel auf den jeweiligen Plattformen generieren:

  * Civitai

  * Hugging Face




  1. Melden Sie sich bei Civitai an und besuchen Sie <https://civitai.com/user/account>.
  2. Generieren Sie Ihren API-Schlüssel in den Kontoeinstellungen. ![Civitai API-Schlüssel](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/civitai_key-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=50e93b8937fe90a70f7aec140db65d30)



  1. Besuchen Sie <https://huggingface.co/settings/tokens>.
  2. Generieren Sie Ihr API-Token. ![Hugging Face API-Schlüssel](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/huggingface_key-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=32729b7a20a9ebe16d546c4836b92b49)
  3. Stellen Sie sicher, dass Ihr Token Lesezugriff auf die Repositories hat, die die privaten Modelle enthalten, die Sie importieren möchten. ![Hugging Face Token-Berechtigungen](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/huggingface_key-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=2ae808aa8052e3cc98e8d91b5fde551c)



### 2\. API-Schlüssel speichern

  1. Rufen Sie die [Comfy Cloud-Einstellungen](https://cloud.comfy.org) auf und navigieren Sie zum Bereich **Secrets**.

![Einstellungen: Secrets](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=15ea8a8aeeb50da9bedc00429c9c05b1)

  2. Klicken Sie, um Ihre API-Schlüssel hinzuzufügen (Sie können den Schlüssel beliebig benennen):

![Secret-Schlüssel hinzufügen](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=b87a3c87203a4e3929ae41295281a823)

  3. Stellen Sie sicher, dass Ihre API-Schlüssel Zugriffsberechtigungen für die privaten Modelle haben, die Sie importieren möchten.



### 3\. Privates Modell importieren

Sobald Ihre API-Schlüssel konfiguriert sind, können Sie private Modelle mit demselben Verfahren wie öffentliche Modelle importieren:

  1. Rufen Sie den Modell-Link von Hugging Face oder Civitai ab.
  2. Fügen Sie den Link in das Import-Dialogfenster ein.
  3. Das System verwendet automatisch Ihre gespeicherten API-Schlüssel, um auf das private Modell zuzugreifen.



Stellen Sie sicher, dass Ihr API-Schlüssel über die erforderlichen Berechtigungen verfügt, um auf das jeweilige private Modell zuzugreifen, das Sie importieren möchten.

## FAQ

Gibt es Einschränkungen für die Modelle, die ich hochladen kann?

Ja. Es werden nur **safetensors** -Dateien unterstützt. Es gibt praktisch keine Dateigrößenbeschränkung (bis zu 100GB).

Sind die Modelle, die ich hochlade, privat oder für alle sichtbar?

Modelle, die Sie importieren oder hochladen, sind **privat für Sie**. Nur Sie können die Modelle in Ihrer Bibliothek sehen.

Kann ich meine eigenen benutzerdefinierten Modelle von meiner lokalen Festplatte hochladen?

Ja. Öffnen Sie **Importieren** in der Modellbibliothek, ziehen Sie dann eine `.safetensors`-Datei in den Ablagebereich oder klicken Sie auf **Datei auswählen**. Sie müssen das Modell nicht zuerst zu Hugging Face oder Civitai hochladen.

Kann ich aufgeteilte Modelldateien hochladen?

Nein. Sie müssen aufgeteilte Modelldateien vor dem Importieren oder Hochladen zu einer `.safetensors`-Datei kombinieren.

Ist diese Funktion in meinem aktuellen Cloud-Abonnement enthalten?

Diese Funktion ist nur in den Tarifen **Creator** und **Pro** verfügbar.

Ist diese Funktion in den Desktop- oder portablen Versionen von Comfy verfügbar?

Nein. Diese Funktion ist **nur in Comfy Cloud** verfügbar.

Kann ich ein von mir hochgeladenes Modell löschen?

Ja. Sie können importierte Modelle löschen. Beachten Sie, dass Modelle, die vom internen Comfy-Team hochgeladen wurden, nicht gelöscht werden können.

Welche Modelltypen kann ich importieren (BYOM)?

Die folgenden Beispiele sind nicht abschließend. BYOM unterstützt jeden Modellordner, den Comfy Cloud beim Import im **Importtyp-Auswahlfeld** auflistet. Diese Liste stammt aus den von Comfy Cloud unterstützten ComfyUI-Modellordnern und ist die maßgebliche Quelle.Praktisch gesehen: Wenn ComfyUI eine Datei als Modellgewicht behandelt (Checkpoint, LoRA, VAE, ControlNet, Embedding, Upscaler, IP-Adapter, SAM, Audio-Encoder und Ähnliches), können Sie sie importieren, sofern der Ordner in dieser Auswahl erscheint.Häufige Beispiele:

  * **Checkpoints und UNets** : `checkpoints`, `diffusion_models`
  * **LoRAs und Adapter** : `loras`, `animatediff_motion_lora`, `cogvideox_loras` und ähnliche Adapterordner
  * **VAE** : `vae`, `vae_approx`
  * **ControlNet** : `controlnet`
  * **CLIP und Text-Encoder** : `clip_vision`, `text_encoders`
  * **Embeddings / Textual Inversion** : `embeddings` (in `CLIPTextEncode`-Prompts mit `embedding:my-embedding-name` referenzieren)
  * **Upscaler** : `upscale_models`, `latent_upscale_models`
  * **Vision / Segmentierung / Entfernung** : `ipadapter`, `gligen`, `sams`, `sam3`, `rmbg`, `ultralytics_bbox`, `ultralytics_segm`
  * **Weitere Ordner in der Auswahl** : `audio_encoders`, `model_patches`, `style_models`, `photomaker`, `LLM`, `CogVideo` und mehr

Was den Import tatsächlich einschränkt, ist nicht die Modellkategorie, sondern diese Regeln:

  * **Dateiformat** : nur `.safetensors` (auch wenn ComfyUI lokal `.ckpt`, `.pth` oder `.onnx` für diesen Ordner unterstützt)
  * **Quelle** : Download-Links von Civitai oder Hugging Face oder eine lokale `.safetensors`-Datei, die Sie von Ihrem Computer hochladen
  * **Blockierter Ordner** : `nlf`-Modelle können nicht importiert werden



Zuletzt geändert am 29. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/cloud/import-models.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/cloud/import-models)

[Workflows veröffentlichen](https://docs.comfy.org/de/cloud/publish-workflow)[Text zu Bild](https://docs.comfy.org/de/tutorials/basic/text-to-image)
