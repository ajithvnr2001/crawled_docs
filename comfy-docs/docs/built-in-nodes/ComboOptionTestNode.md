---
url: https://docs.comfy.org/built-in-nodes/ComboOptionTestNode/
title: ComboOptionTest - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:11.066510+00:00
---

# ComboOptionTest - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ComboOptionTestNode/

Logic

# ComboOptionTest - ComfyUI Built-in Node Documentation

Copy pageCopy page

This node takes two combo box selections and passes them straight through to its outputs without changing them.

Copy pageCopy page

This node takes two combo box selections and passes them straight through to its outputs without changing them.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`combo`| The first selection, chosen from a set of three test options.| COMBO| Yes| `"option1"`  
`"option2"`  
`"option3"`  
`combo2`| The second selection, chosen from a different set of three test options.| COMBO| Yes| `"option4"`  
`"option5"`  
`"option6"`  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`output_1`| Returns the value selected in the first combo box (`combo`), unchanged.| COMBO  
`output_2`| Returns the value selected in the second combo box (`combo2`), unchanged.| COMBO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComboOptionTestNode/en.md)

* * *

**Source fingerprint (SHA-256):** `fe0b6a35680de55767af2c0d8a293010ddb4c4282cfdde7f9dff7a3a11ff1e5c`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ComboOptionTestNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ComboOptionTestNode)

[AutogrowPrefixTest](https://docs.comfy.org/built-in-nodes/AutogrowPrefixTestNode)[And](https://docs.comfy.org/built-in-nodes/ComfyAndNode)
