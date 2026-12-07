---
url: https://docs.comfy.org/de/built-in-nodes/VAEDecodeAudio/
title: VAE-Audio dekodieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:24.397481+00:00
---

# VAE-Audio dekodieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VAEDecodeAudio/

Latent

# VAE-Audio dekodieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node wandelt eine latente Audiodarstellung mithilfe eines Variational Autoencoder (VAE) wieder in eine abspielbare Audiowellenform um.

Seite kopierenSeite kopieren

Dieser Node wandelt eine latente Audiodarstellung mithilfe eines Variational Autoencoder (VAE) wieder in eine abspielbare Audiowellenform um. Er nimmt die kodierten Samples, dekodiert sie durch das ausgewählte VAE und normalisiert anschließend die resultierende Wellenform, damit der Gesamtlautstärkepegel konsistent bleibt. Das Ausgangsaudio verwendet die Audio-Abtastrate des VAE (standardmäßig 44100 Hz) oder die in den Eingabe-Samples gespeicherte Abtastrate, sofern eine vorhanden ist.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`samples`| Die kodierten Audio-Samples im latenten Raum, die wieder in eine Audiowellenform dekodiert werden. Wenn die Samples eine eigene Abtastrate mitführen, wird dieser Wert für die Ausgabe verwendet.| LATENT| Ja| -  
`vae`| Das Variational Autoencoder-Modell, das zum Dekodieren der latenten Samples in Audio verwendet wird. Seine Audio-Ausgangs-Abtastrate (standardmäßig 44100 Hz) bestimmt die Abtastrate der resultierenden Wellenform, wenn die Eingabe-Samples keine angeben.| VAE| Ja| -  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`AUDIO`| Die dekodierte Audiowellenform mit normalisierter Lautstärke, zurückgegeben zusammen mit ihrer Abtastrate (die Abtastrate aus den Eingabe-`samples`, falls vorhanden, andernfalls die Audio-Abtastrate des VAE, standardmäßig 44100 Hz).| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEDecodeAudio/de.md)

* * *

**Source fingerprint (SHA-256):** `2a3f5c912d1d84eea7768979f6b8f0eaa9fe89041f3a3352434f38abd3c09fea`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VAEDecodeAudio.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VAEDecodeAudio)

[VAE dekodieren](https://docs.comfy.org/de/built-in-nodes/VAEDecode)[VAE-Audio dekodieren (gekachelt)](https://docs.comfy.org/de/built-in-nodes/VAEDecodeAudioTiled)
