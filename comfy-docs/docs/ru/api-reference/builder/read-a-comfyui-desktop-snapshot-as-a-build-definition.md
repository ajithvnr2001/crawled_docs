---
url: https://docs.comfy.org/ru/api-reference/builder/read-a-comfyui-desktop-snapshot-as-a-build-definition/
title: Read a ComfyUI Desktop snapshot as a build definition - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.998776+00:00
---

# Read a ComfyUI Desktop snapshot as a build definition - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/read-a-comfyui-desktop-snapshot-as-a-build-definition/

Read a ComfyUI Desktop snapshot as a build definition

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/snapshots/resolve \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "snapshot": {},
      "baseImageId": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/snapshots/resolve"
    
    payload = {
        "snapshot": {},
        "baseImageId": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({snapshot: {}, baseImageId: '<string>'})
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/snapshots/resolve', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/snapshots/resolve",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'snapshot' => [
            
        ],
        'baseImageId' => '<string>'
      ]),
      CURLOPT_HTTPHEADER => [
        "Authorization: Bearer <token>",
        "Content-Type: application/json"
      ],
    ]);
    
    $response = curl_exec($curl);
    $err = curl_error($curl);
    
    curl_close($curl);
    
    if ($err) {
      echo "cURL Error #:" . $err;
    } else {
      echo $response;
    }
    
    
    package main
    
    import (
    	"fmt"
    	"strings"
    	"net/http"
    	"io"
    )
    
    func main() {
    
    	url := "https://platformapi.comfy.org/builder/v1/snapshots/resolve"
    
    	payload := strings.NewReader("{\n  \"snapshot\": {},\n  \"baseImageId\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/snapshots/resolve")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"snapshot\": {},\n  \"baseImageId\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/snapshots/resolve")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"snapshot\": {},\n  \"baseImageId\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

400
    
    
    {
      "definition": {},
      "report": {
        "pythonSatisfied": true,
        "unresolvedNodes": [
          "<string>"
        ],
        "notInRegistry": [
          "<string>"
        ],
        "registryPending": [
          "<string>"
        ],
        "skippedPins": [
          "<string>"
        ],
        "unpinnablePins": [
          "<string>"
        ],
        "collidingNodes": [
          "<string>"
        ],
        "droppedComfyVersion": "<string>",
        "unverifiedPins": [
          "<string>"
        ],
        "localModels": [
          {
            "folder": "<string>",
            "name": "<string>",
            "size": 1
          }
        ],
        "localModelsTruncated": true
      },
      "installationName": "<string>",
      "comfyVersion": "<string>",
      "pythonVersion": "<string>",
      "nodes": [
        {
          "name": "<string>",
          "cnrId": "<string>",
          "registryVersion": "<string>",
          "repository": "<string>",
          "commit": "<string>"
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Read a ComfyUI Desktop snapshot as a build definition

Копировать страницуКопировать страницу

Turns a Desktop snapshot export into the definition it maps to, without writing anything. A snapshot describes a machine; a definition describes something the builder can reproduce, and most but not all of a snapshot survives that translation. Everything that does not is named in the report rather than dropped, because a pack that quietly vanishes between the import and the build is the failure this endpoint exists to avoid.

Every pack the snapshot attributes to the Comfy Registry is checked against the registry before the pin is believed, so a pack that was never published is reported here instead of failing deep inside a build. A registry that cannot be reached leaves its pins alone: the cut still catches a pin it cannot resolve, and dropping one over a network fault would mangle an import the registry never objected to.

A 400 carries the identifier a caller branches on, never the wording: `INVALID_REQUEST` when no snapshot was sent, `INVALID_SNAPSHOT` when the payload is not a Desktop export, and `SNAPSHOT_TOO_LARGE` when it names more custom nodes than a definition may hold.

Use POST /v1/builds/from-snapshot to create the build in one call instead.

Копировать страницуКопировать страницу

POST

/

v1

/

snapshots

/

resolve

Попробовать

Read a ComfyUI Desktop snapshot as a build definition

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/snapshots/resolve \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "snapshot": {},
      "baseImageId": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/snapshots/resolve"
    
    payload = {
        "snapshot": {},
        "baseImageId": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({snapshot: {}, baseImageId: '<string>'})
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/snapshots/resolve', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/snapshots/resolve",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'snapshot' => [
            
        ],
        'baseImageId' => '<string>'
      ]),
      CURLOPT_HTTPHEADER => [
        "Authorization: Bearer <token>",
        "Content-Type: application/json"
      ],
    ]);
    
    $response = curl_exec($curl);
    $err = curl_error($curl);
    
    curl_close($curl);
    
    if ($err) {
      echo "cURL Error #:" . $err;
    } else {
      echo $response;
    }
    
    
    package main
    
    import (
    	"fmt"
    	"strings"
    	"net/http"
    	"io"
    )
    
    func main() {
    
    	url := "https://platformapi.comfy.org/builder/v1/snapshots/resolve"
    
    	payload := strings.NewReader("{\n  \"snapshot\": {},\n  \"baseImageId\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/snapshots/resolve")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"snapshot\": {},\n  \"baseImageId\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/snapshots/resolve")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"snapshot\": {},\n  \"baseImageId\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

400
    
    
    {
      "definition": {},
      "report": {
        "pythonSatisfied": true,
        "unresolvedNodes": [
          "<string>"
        ],
        "notInRegistry": [
          "<string>"
        ],
        "registryPending": [
          "<string>"
        ],
        "skippedPins": [
          "<string>"
        ],
        "unpinnablePins": [
          "<string>"
        ],
        "collidingNodes": [
          "<string>"
        ],
        "droppedComfyVersion": "<string>",
        "unverifiedPins": [
          "<string>"
        ],
        "localModels": [
          {
            "folder": "<string>",
            "name": "<string>",
            "size": 1
          }
        ],
        "localModelsTruncated": true
      },
      "installationName": "<string>",
      "comfyVersion": "<string>",
      "pythonVersion": "<string>",
      "nodes": [
        {
          "name": "<string>",
          "cnrId": "<string>",
          "registryVersion": "<string>",
          "repository": "<string>",
          "commit": "<string>"
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Тело

application/json

snapshot

object

обязательно

A ComfyUI Desktop snapshot export, exactly as Desktop writes it. Read rather than validated field by field: what the builder can install from is carried across, and what it cannot is reported. A payload that is not a Desktop export at all is a 400.

Only the FIRST entry in `snapshots` is read — Desktop lists newest first, so that is the state the machine is in. An export-all envelope's remaining entries are history and are ignored, so trim before sending: they cost request size for nothing, and the request is bounded like every other. A snapshot naming more custom nodes than a definition may hold is a 400.

An optional top-level `models` list, `[{folder, name, size}]`, names the model files the install has on disk: the ComfyUI model folder kind, the name relative to it, and the size in bytes. It is carried into the report as localModels, never into the definition. A malformed entry is dropped on its own, and a `models` that is not a list is ignored. A top-level `modelsTruncated: true` says the sender cut the list itself, and is passed on as localModelsTruncated.

baseImageId

string

Build on this base image rather than the one the snapshot's Python selects. The report still says whether the choice fits the snapshot.

#### Ответ

200

application/json

The snapshot was read. An empty report means everything in it translated, which is a normal outcome and not a guarantee the build will succeed.

definition

object

обязательно

The user's environment choices (nodes, models, base version). Free-form for MVP, except that a field named like a known one in another case (customnodes for customNodes) is rejected: create and update refuse one they bring in, and check and cut refuse it wherever it sits. A public custom node declares an https github.com repository URL plus an optional gitRef (absent means the default branch); a private one references an uploaded blobId; exactly one of the two per node. A model declares a type (the ComfyUI model folder it lands in, e.g. checkpoints, loras, vae) plus exactly one source, a public sourceUri (https) or a private blobId, and an optional filename and sha256; the built release records each model so it can be placed at deploy time (models are not baked into the image). A CivitAI sourceUri is saved without its token query parameter and any user:password@ part, since a deployment downloads CivitAI links with the platform's own token, so a saved definition can read back without them. A CivitAI sourceUri (civitai.com or civitai.red, with or without [www](http://www/).) should be a download link (<https://civitai.com/api/download/models/>) or a model page link (<https://civitai.com/models/>), since a deployment can download no other CivitAI link: create and update warn on any other, and check and cut refuse it. An optional baseImage names the curated base image (the CUDA/Python/torch runtime the build is built on) by id; omitted means the default, and an unrecognized id is rejected (only images we build are selectable, never an arbitrary ref). pipDependencies is a requirements.txt string (one requirement per line). A version pin (`numpy<2.5`) is applied as an override in the single dependency resolution, so it beats every other declaration of that package; it forces a version rather than adding a package, so use it to correct versions your nodes already bring in, and the build warns about a pin nothing else requires. A direct reference to an https wheel (`nunchaku @ https://host/nunchaku-1.0.1-cp311-cp311-linux_x86_64.whl`) is instead a root of the resolution and adds that package, which is how an engine published only as a wheel outside PyPI gets in; an optional `#sha256=` fragment on the address is verified at install. Local paths, file: URLs, git+ references and addresses carrying credentials are dropped with a warning, and so is an address for a package a version pin in the same blob also names, whatever markers either line carries, because the pin would replace the address in the resolution. modelPolicy, partnerNodePolicy and customNodePolicy are allow/deny lists for which models, partner nodes and custom nodes the build permits: each is an object with a mode of "allowlist" (allow only the list) or "blocklist" (allow all except the list) plus a list of string ids. An optional uiOrigin string records which client flow authored the definition; the platform currently writes "desktop-snapshot" or "comfyui-bundle". It is attribution only: stored and read back as sent, never validated, and it changes nothing about the build (the worker reports it, truncated to 64 characters, as ui_origin on its build analytics events).

report

object

обязательно

What a snapshot could not carry into its definition. Everything here is advisory: the definition is still usable, and each entry names something the user may want to fix before building.

An empty list is omitted rather than sent as [], so an absent field carries no claim in either direction: it does not assert that the check ran and found nothing.

Show child attributes

installationName

string

The name Desktop gave the install, as a starting point for the build's name.

comfyVersion

string

The upstream ComfyUI release the install is on. Empty when the snapshot does not vouch for one.

pythonVersion

string

The Python the install ran on, which is what the pins were resolved against.

nodes

object[]

Every pack the snapshot named, as it was read.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/read-a-comfyui-desktop-snapshot-as-a-build-definition.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/read-a-comfyui-desktop-snapshot-as-a-build-definition)

[Find download sources for model filenames](https://docs.comfy.org/ru/api-reference/builder/find-download-sources-for-model-filenames)[Store a local ComfyUI installation for the Create a Build wizard](https://docs.comfy.org/ru/api-reference/builder/store-a-local-comfyui-installation-for-the-create-a-build-wizard)
