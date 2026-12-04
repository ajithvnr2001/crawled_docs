---
url: https://docs.comfy.org/de/tutorials/image/newbie-image/newbie-image-exp-0-1/
title: NewBie-image-Exp0.1 in ComfyUI: Anime-Text-zu-Bild - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.679686+00:00
---

# NewBie-image-Exp0.1 in ComfyUI: Anime-Text-zu-Bild - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/newbie-image/newbie-image-exp-0-1/

## Auf dieser Seite

Nach oben

  * NewBie-image Text-zu-Bild-Workflow
    * NewBie Exp0.1: Anime-Generierung
  * Modell-Links
  * Prompt-Format
    * XML-strukturierter Prompt
    * Referenz der XML-Tags



NewBie-image

# NewBie-image-Exp0.1 in ComfyUI: Anime-Text-zu-Bild

Seite kopierenSeite kopieren

NewBie-image-Exp0.1 bringt 3,5 Mrd. Parameter Next-DiT-Anime-Generierung nach ComfyUI, mit XML-Prompts und Gemma 3 sowie Jina CLIP als Text-Encoder.

Seite kopierenSeite kopieren

**NewBie-image-Exp0.1** ist ein DiT-Modell mit 3,5B Parametern, das von NewBieAI Lab für die Text zu Bild-Generierung im Anime-Stil entwickelt wurde. Es basiert auf der Next-DiT-Architektur und erzeugt bemerkenswert detaillierte und visuell beeindruckende Anime-Bilder. **Wichtigste Merkmale** :

  * **Modell mit 3,5B Parametern** : Effiziente und zugleich leistungsstarke Modellgröße für hochwertige Anime-Generierung
  * **Next-DiT-Architektur** : Basiert auf Forschung zur Lumina-Architektur mit einer neu entwickelten NewBie-Architektur
  * **Zwei Text-Encoder** : Verwendet Gemma3-4B-it als primären Encoder und Jina CLIP v2 für ein besseres Verständnis der Prompts
  * **FLUX VAE** : Nutzt den FLUX.1-dev VAE mit 16 Kanälen für sattere Farben und feinere Texturdetails
  * **XML-strukturierte Prompts** : Unterstützt das XML-Format für eine bessere Attention-Bindung und Entflechtung von Attributen

**Weiterführende Links** :

  * [GitHub](https://github.com/NewBieAI-Lab/NewBie-image-Exp0.1)
  * [Hugging Face](https://huggingface.co/NewBie-AI/NewBie-image-Exp0.1)
  * [Erste Schritte](https://ai.feishu.cn/wiki/NZl9wm7V1iuNzmkRKCUcb1USnsh)



## NewBie-image Text-zu-Bild-Workflow

### NewBie Exp0.1: Anime-Generierung

Generieren Sie detaillierte Bilder im Anime-Stil mit der Next-DiT-Architektur von NewBie Exp0.1. Unterstützt XML-strukturierte Prompts für bessere Szenen mit mehreren Charakteren und eine präzisere Attributbindung. ![Vorschau des NewBie-image Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_newbieimage_exp0_1-t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “NewBie Exp0.1: Anime Generation” suchen

**Beispielausgabe** ![Beispielausgabe von NewBie-image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_newbieimage_exp0_1-t2i.png)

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

## Modell-Links

**text_encoders**

  * [gemma_3_4b_it_bf16.safetensors](https://huggingface.co/Comfy-Org/NewBie-image-Exp0.1_repackaged/blob/main/split_files/text_encoders/gemma_3_4b_it_bf16.safetensors)
  * [jina_clip_v2_bf16.safetensors](https://huggingface.co/Comfy-Org/NewBie-image-Exp0.1_repackaged/blob/main/split_files/text_encoders/jina_clip_v2_bf16.safetensors)

**diffusion_models**

  * [NewBie-Image-Exp0.1-bf16.safetensors](https://huggingface.co/Comfy-Org/NewBie-image-Exp0.1_repackaged/blob/main/split_files/diffusion_models/NewBie-Image-Exp0.1-bf16.safetensors)

**vae**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/vae/ae.safetensors)

**Modellspeicherort**
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │      ├── gemma_3_4b_it_bf16.safetensors
    │   │      └── jina_clip_v2_bf16.safetensors
    │   ├── diffusion_models/
    │   │      └── NewBie-Image-Exp0.1-bf16.safetensors
    │   └── vae/
    │          └── ae.safetensors
    

## Prompt-Format

NewBie-image ist ein Anime-Bildgenerierungsmodell, das für die Charaktergenerierung optimiert ist. Es verwendet XML-strukturierte Prompts für das Training, wobei jedes `<>`-Tag eine Kategorie definiert (z. B. `<appearance>`, `<clothing>`) und `</>` sie schließt. Die Tags darin sind Standard-Tags von Danbooru. Diese Struktur ermöglicht eine präzise Kontrolle über Szenen mit mehreren Charakteren und eine bessere Bindung der Attribute. Die vollständige Anleitung zum Schreiben von Prompts finden Sie in der [offiziellen Dokumentation](https://ai.feishu.cn/wiki/NZl9wm7V1iuNzmkRKCUcb1USnsh). NewBie-image-Exp0.1 unterstützt drei Prompt-Formate:

  * **Natürliche Sprache** : Standard-Textbeschreibungen
  * **Tags** : Tags im Danbooru-Stil
  * **XML-strukturiertes Format** : Empfohlen für Szenen mit mehreren Charakteren



### XML-strukturierter Prompt

Bei Szenen mit mehreren Charakteren führen XML-strukturierte Prompts in der Regel zu genaueren Ergebnissen bei der Bilderzeugung, mit besserer Attention-Bindung und besserer Trennung der Attribute.
    
    
    <character_1>
    <n>$character_1$</n>
    <gender>1girl</gender>
    <appearance>chibi, red_eyes, blue_hair, long_hair, hair_between_eyes, head_tilt, tareme, closed_mouth</appearance>
    <clothing>school_uniform, serafuku, white_sailor_collar, white_shirt, short_sleeves, red_neckerchief, bow, blue_skirt, miniskirt, pleated_skirt, blue_hat, mini_hat, thighhighs, grey_thighhighs, black_shoes, mary_janes</clothing>
    <expression>happy, smile</expression>
    <action>standing, holding, holding_briefcase</action>
    <position>center_left</position>
    </character_1>
    
    <character_2>
    <n>$character_2$</n>
    <gender>1girl</gender>
    <appearance>chibi, red_eyes, pink_hair, long_hair, very_long_hair, multi-tied_hair, open_mouth</appearance>
    <clothing>school_uniform, serafuku, white_sailor_collar, white_shirt, short_sleeves, red_neckerchief, bow, red_skirt, miniskirt, pleated_skirt, hair_bow, multiple_hair_bows, white_bow, ribbon_trim, ribbon-trimmed_bow, white_thighhighs, black_shoes, mary_janes, bow_legwear, bare_arms</clothing>
    <expression>happy, smile</expression>
    <action>standing, holding, holding_briefcase, waving</action>
    <position>center_right</position>
    </character_2>
    
    <general_tags>
    <count>2girls, multiple_girls</count>
    <style>anime_style, digital_art</style>
    <background>white_background, simple_background</background>
    <atmosphere>cheerful</atmosphere>
    <quality>high_resolution, detailed</quality>
    <objects>briefcase</objects>
    <other>alternate_costume</other>
    </general_tags>
    

### Referenz der XML-Tags

Tag| Beschreibung  
---|---  
`<n>`| Name/Bezeichner des Charakters  
`<gender>`| Geschlecht des Charakters (1girl, 1boy usw.)  
`<appearance>`| Körperliche Merkmale (Haare, Augen, Körperbau)  
`<clothing>`| Outfit und Accessoires  
`<expression>`| Gesichtsausdruck  
`<action>`| Pose und Aktionen  
`<position>`| Position im Bild  
`<count>`| Anzahl der Charaktere  
`<style>`| Kunststil  
`<background>`| Beschreibung des Hintergrunds  
`<atmosphere>`| Gesamtstimmung  
`<quality>`| Qualitäts-Tags  
`<objects>`| Objekte in der Szene  
`<other>`| Zusätzliche Tags  
  
War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/newbie-image/newbie-image-exp-0-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/newbie-image/newbie-image-exp-0-1)

[Ovis-Image](https://docs.comfy.org/de/tutorials/image/ovis/ovis-image)[ERNIE-Image](https://docs.comfy.org/de/tutorials/image/ernie-image/ernie-image)
