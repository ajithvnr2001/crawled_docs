---
url: https://docs.comfy.org/basic-concepts/links/
title: ComfyUI Links: How Node Connections Work - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:51.915042+00:00
---

# ComfyUI Links: How Node Connections Work - ComfyUI

> Source: https://docs.comfy.org/basic-concepts/links/

## On this page

Back to top

  * Links connect nodes
    * Connect two nodes
    * Drop a link on empty canvas
    * Hide or delete a link
    * Hide every link
    * Reroute a link
  * Link render modes
  * Color-coding



Basic Concepts

# ComfyUI Links: How Node Connections Work

Copy pageCopy page

Learn how links connect nodes in ComfyUI: drag a wire between ports, drop one on the canvas, hide or delete it, add a reroute, and change link render styles.

Copy pageCopy page

## Links connect nodes

In ComfyUI, the lines or curves drawn between nodes are called **_links_** (also referred to as **_connections_** or wires). They carry data from one node’s output to another node’s input, defining the flow of your workflow. Every operation below targets the same thing: the colored circle on a node edge. Outputs sit on the right edge, inputs on the left.

### Connect two nodes

Drag from an output port to the input port of the same color. Compatible ports highlight while you drag, and the link snaps in when you release. Only ports of the same color connect, because the color is the data type. See Color-coding.

### Drop a link on empty canvas

Release the link over empty canvas and the add-node search opens, already filtered to the data type you are carrying. Picking a node creates it connected. ![Add-node search filtered to the carried data type](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/add-node-search.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=98a325e1fd29130efb012a421e9edb93) Hold `Shift` while releasing for the context menu instead: **Add Node** , **Add Reroute** , **Search** , and the node types that accept that data. ![Context menu on link release with Shift](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/release-context-menu.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=bdc0182df7c0ffebffb05ad4973e6a31) Both releases are configurable in **Settings → Lite Graph → Link Release** , one entry for the plain release and one for `Shift`.

### Hide or delete a link

Right-click a link to open its menu:

  * **Hide Link** keeps the connection and hides only the wire, so data still flows
  * **Delete** removes the connection
  * **Add Reroute** puts a reroute point on the wire
  * **Add Node** creates a node wired to the same output

![Link context menu](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/link-menu.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=e3ac2b9e950fc7131e53456f5897b50b)

### Hide every link

The link visibility toggle in the canvas toolbar hides all wires at once without changing the workflow. It is the same as setting **Link Render Mode** to **Hidden** , and turning it back on restores the previous style.

Showing links is especially useful when learning, sharing, or debugging a workflow. They make the data flow visible at a glance. For finished workflows that aren’t meant to be edited, hiding links can reduce visual clutter.

### Reroute a link

When a workflow becomes complex, wires overlap or pass behind nodes. **Add Reroute** in the link menu drops a native reroute point on the wire; drag that point anywhere to route the wire around other nodes. ComfyUI also ships a **Reroute** node, which does the same job with an explicit node you can put in a group, bypass, or reuse. For new workflows, the native reroute point is enough. ![ComfyUI Reroute node](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/link/reroute.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=d713aae29a8454af5a671d07e0c35ab1)

## Link render modes

Links can be drawn as curves, right angles, straight lines, or hidden entirely. ![Link styles](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/link/link_styles.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=1d678959a9c5bd80d68231d5b6fed78d) Change the style in **Settings → Lite Graph → Graph → Link Render Mode** , or toggle link visibility from the canvas toolbar. ![Render mode setting](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/link/render_mode.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=25d9de19b526f8ec618a9b5e9ed87ed9)

## Color-coding

Every data type in ComfyUI has a distinct color. Node input and output ports, as well as the link wires connecting them, all share this color scheme. **You can only connect ports of the same color**. This ensures type safety across your workflow. ![ComfyUI Node Data Types](https://mintcdn.com/dripart/CGWmMjlFmU7msQ5S/images/concepts/node/data_type.jpg?fit=max&auto=format&n=CGWmMjlFmU7msQ5S&q=85&s=a2f5203bde87f24afff17ef3cf0bcaa5)

Data type| Color  
---|---  
Diffusion model| Lavender  
CLIP model| Yellow  
VAE model| Rose  
Conditioning| Orange  
Latent Image| Pink  
Pixel image| Blue  
Mask| Green  
Number (integer or float)| Gray  
Mesh| Bright green  
  
Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/basic-concepts/links.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/basic-concepts/links)

[Properties](https://docs.comfy.org/basic-concepts/properties)[Models](https://docs.comfy.org/basic-concepts/models)
