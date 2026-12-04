---
url: https://docs.comfy.org/ru/api-reference/builder/create-a-build-from-a-comfyui-desktop-snapshot/
title: Create a build from a ComfyUI Desktop snapshot - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:59.163334+00:00
---

# Create a build from a ComfyUI Desktop snapshot - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/create-a-build-from-a-comfyui-desktop-snapshot/

Create a build from a ComfyUI Desktop snapshot

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/builds/from-snapshot \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "name": "<string>",
      "snapshot": {},
      "description": "<string>",
      "baseImageId": "<string>",
      "uiOrigin": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/builds/from-snapshot"
    
    payload = {
        "name": "<string>",
        "snapshot": {},
        "description": "<string>",
        "baseImageId": "<string>",
        "uiOrigin": "<string>"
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
      body: JSON.stringify({
        name: '<string>',
        snapshot: {},
        description: '<string>',
        baseImageId: '<string>',
        uiOrigin: '<string>'
      })
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/builds/from-snapshot', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/builds/from-snapshot",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'name' => '<string>',
        'snapshot' => [
            
        ],
        'description' => '<string>',
        'baseImageId' => '<string>',
        'uiOrigin' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/builder/v1/builds/from-snapshot"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\",\n  \"snapshot\": {},\n  \"description\": \"<string>\",\n  \"baseImageId\": \"<string>\",\n  \"uiOrigin\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/builds/from-snapshot")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\",\n  \"snapshot\": {},\n  \"description\": \"<string>\",\n  \"baseImageId\": \"<string>\",\n  \"uiOrigin\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/builds/from-snapshot")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\",\n  \"snapshot\": {},\n  \"description\": \"<string>\",\n  \"baseImageId\": \"<string>\",\n  \"uiOrigin\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

400

402

403

409
    
    
    {
      "build": {
        "id": "<string>",
        "name": "<string>",
        "workspaceId": "<string>",
        "createdAt": "2023-11-07T05:31:56Z",
        "updatedAt": "2023-11-07T05:31:56Z",
        "description": "<string>",
        "definition": {},
        "numModels": 123,
        "numAllowedModels": 123,
        "numCustomNodes": 123,
        "numPartnerNodes": 123,
        "sizeBytes": 123,
        "numUnsizedItems": 123,
        "importReport": {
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
        "workflowImportReport": {
          "comfyVersionRequired": true,
          "pinnedToLatest": true,
          "unresolvedClasses": [
            "<string>"
          ],
          "uncheckedClasses": [
            "<string>"
          ],
          "packsWithoutVersion": [
            "<string>"
          ],
          "collidingPacks": [
            "<string>"
          ],
          "models": [
            {
              "filename": "<string>",
              "status": "matched",
              "raw": "<string>",
              "directories": [
                "<string>"
              ],
              "suggestions": [
                {
                  "filename": "<string>",
                  "score": 123,
                  "directory": "<string>"
                }
              ],
              "usedBy": [
                "<string>"
              ]
            }
          ],
          "unknownClasses": [
            {
              "classType": "<string>",
              "status": "suggested",
              "suggestions": [
                {
                  "packId": "<string>",
                  "nearestClass": "<string>",
                  "score": 123
                }
              ],
              "suggestedPack": {
                "source": "classIndex",
                "packId": "<string>",
                "name": "<string>",
                "repository": "<string>"
              }
            }
          ],
          "partnerClasses": {},
          "packsFromStamps": [
            "<string>"
          ],
          "classesFromStamps": [
            "<string>"
          ]
        },
        "warnings": [
          {
            "field": "<string>",
            "reason": "<string>"
          }
        ]
      },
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
      }
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "reason": "no_credit_balance",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Create a build from a ComfyUI Desktop snapshot

Копировать страницуКопировать страницу

Reads the snapshot exactly as POST /v1/snapshots/resolve does, then creates the build from what it read. For a caller that has a snapshot and wants an environment, rather than one that wants to show a person what the snapshot means first.

The report is always returned at the top level; read it there. When the import left something outstanding or listed the install’s models, the same report is also stored on the build and returned as its `importReport`, so a caller that hands the user off to the build page (Desktop opening a browser, say) does not have to carry the warnings across that gap itself. A clean import stores none. The stored copy is cleared the first time the definition is saved.

A 400 carries the identifier a caller branches on, never the wording: `INVALID_REQUEST` when the name or the snapshot is missing, `INVALID_SNAPSHOT` when the payload is not a Desktop export or what it maps to cannot be stored as a definition, and `SNAPSHOT_TOO_LARGE` when it names more custom nodes than a definition may hold.

Subject to the same subscription and per-workspace limits as POST /v1/builds. Cutting a release is a separate call.

Копировать страницуКопировать страницу

POST

/

v1

/

builds

/

from-snapshot

Попробовать

Create a build from a ComfyUI Desktop snapshot

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/builds/from-snapshot \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "name": "<string>",
      "snapshot": {},
      "description": "<string>",
      "baseImageId": "<string>",
      "uiOrigin": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/builds/from-snapshot"
    
    payload = {
        "name": "<string>",
        "snapshot": {},
        "description": "<string>",
        "baseImageId": "<string>",
        "uiOrigin": "<string>"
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
      body: JSON.stringify({
        name: '<string>',
        snapshot: {},
        description: '<string>',
        baseImageId: '<string>',
        uiOrigin: '<string>'
      })
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/builds/from-snapshot', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/builds/from-snapshot",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'name' => '<string>',
        'snapshot' => [
            
        ],
        'description' => '<string>',
        'baseImageId' => '<string>',
        'uiOrigin' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/builder/v1/builds/from-snapshot"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\",\n  \"snapshot\": {},\n  \"description\": \"<string>\",\n  \"baseImageId\": \"<string>\",\n  \"uiOrigin\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/builds/from-snapshot")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\",\n  \"snapshot\": {},\n  \"description\": \"<string>\",\n  \"baseImageId\": \"<string>\",\n  \"uiOrigin\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/builds/from-snapshot")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\",\n  \"snapshot\": {},\n  \"description\": \"<string>\",\n  \"baseImageId\": \"<string>\",\n  \"uiOrigin\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

400

402

403

409
    
    
    {
      "build": {
        "id": "<string>",
        "name": "<string>",
        "workspaceId": "<string>",
        "createdAt": "2023-11-07T05:31:56Z",
        "updatedAt": "2023-11-07T05:31:56Z",
        "description": "<string>",
        "definition": {},
        "numModels": 123,
        "numAllowedModels": 123,
        "numCustomNodes": 123,
        "numPartnerNodes": 123,
        "sizeBytes": 123,
        "numUnsizedItems": 123,
        "importReport": {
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
        "workflowImportReport": {
          "comfyVersionRequired": true,
          "pinnedToLatest": true,
          "unresolvedClasses": [
            "<string>"
          ],
          "uncheckedClasses": [
            "<string>"
          ],
          "packsWithoutVersion": [
            "<string>"
          ],
          "collidingPacks": [
            "<string>"
          ],
          "models": [
            {
              "filename": "<string>",
              "status": "matched",
              "raw": "<string>",
              "directories": [
                "<string>"
              ],
              "suggestions": [
                {
                  "filename": "<string>",
                  "score": 123,
                  "directory": "<string>"
                }
              ],
              "usedBy": [
                "<string>"
              ]
            }
          ],
          "unknownClasses": [
            {
              "classType": "<string>",
              "status": "suggested",
              "suggestions": [
                {
                  "packId": "<string>",
                  "nearestClass": "<string>",
                  "score": 123
                }
              ],
              "suggestedPack": {
                "source": "classIndex",
                "packId": "<string>",
                "name": "<string>",
                "repository": "<string>"
              }
            }
          ],
          "partnerClasses": {},
          "packsFromStamps": [
            "<string>"
          ],
          "classesFromStamps": [
            "<string>"
          ]
        },
        "warnings": [
          {
            "field": "<string>",
            "reason": "<string>"
          }
        ]
      },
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
      }
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "reason": "no_credit_balance",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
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

name

string

обязательно

snapshot

object

обязательно

A ComfyUI Desktop snapshot export, exactly as Desktop writes it. Read rather than validated field by field: what the builder can install from is carried across, and what it cannot is reported. A payload that is not a Desktop export at all is a 400.

Only the FIRST entry in `snapshots` is read — Desktop lists newest first, so that is the state the machine is in. An export-all envelope's remaining entries are history and are ignored, so trim before sending: they cost request size for nothing, and the request is bounded like every other. A snapshot naming more custom nodes than a definition may hold is a 400.

An optional top-level `models` list, `[{folder, name, size}]`, names the model files the install has on disk: the ComfyUI model folder kind, the name relative to it, and the size in bytes. It is carried into the report as localModels, never into the definition. A malformed entry is dropped on its own, and a `models` that is not a list is ignored. A top-level `modelsTruncated: true` says the sender cut the list itself, and is passed on as localModelsTruncated.

description

string

baseImageId

string

Build on this base image rather than the one the snapshot's Python selects. The report still says whether the choice fits the snapshot.

uiOrigin

string

Which client flow sent the snapshot (Desktop writes "desktop-snapshot"). Stored on the definition as its uiOrigin, the same attribution-only field the other doors carry inside the definition: never validated, and it changes nothing about the build. Cut to its first 64 characters, the length analytics reports.

#### Ответ

201

application/json

Created

The created build, alongside what its snapshot could not carry.

build

object

обязательно

Show child attributes

report

object

обязательно

What a snapshot could not carry into its definition. Everything here is advisory: the definition is still usable, and each entry names something the user may want to fix before building.

An empty list is omitted rather than sent as [], so an absent field carries no claim in either direction: it does not assert that the check ran and found nothing.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/create-a-build-from-a-comfyui-desktop-snapshot.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/create-a-build-from-a-comfyui-desktop-snapshot)

[Create a build](https://docs.comfy.org/ru/api-reference/builder/create-a-build)[Read a ComfyUI workflow as a build definition](https://docs.comfy.org/ru/api-reference/builder/read-a-comfyui-workflow-as-a-build-definition)
