---
url: https://docs.comfy.org/de/api-reference/builder/store-a-local-comfyui-installation-for-the-create-a-build-wizard/
title: Store a local ComfyUI installation for the Create a Build wizard - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:44.380061+00:00
---

# Store a local ComfyUI installation for the Create a Build wizard - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/builder/store-a-local-comfyui-installation-for-the-create-a-build-wizard/

Store a local ComfyUI installation for the Create a Build wizard

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/import-bundles \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "snapshot": {
        "type": "comfyui-desktop-2-snapshot",
        "snapshots": [
          {}
        ]
      },
      "models": [
        {
          "directory": "<string>",
          "filename": "<string>"
        }
      ],
      "source": "comfyui",
      "workflow": {},
      "name": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/import-bundles"
    
    payload = {
        "snapshot": {
            "type": "comfyui-desktop-2-snapshot",
            "snapshots": [{}]
        },
        "models": [
            {
                "directory": "<string>",
                "filename": "<string>"
            }
        ],
        "source": "comfyui",
        "workflow": {},
        "name": "<string>"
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
        snapshot: {type: 'comfyui-desktop-2-snapshot', snapshots: [{}]},
        models: [{directory: '<string>', filename: '<string>'}],
        source: 'comfyui',
        workflow: {},
        name: '<string>'
      })
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/import-bundles', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/import-bundles",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'snapshot' => [
            'type' => 'comfyui-desktop-2-snapshot',
            'snapshots' => [
                    [
                                    
                    ]
            ]
        ],
        'models' => [
            [
                    'directory' => '<string>',
                    'filename' => '<string>'
            ]
        ],
        'source' => 'comfyui',
        'workflow' => [
            
        ],
        'name' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/builder/v1/import-bundles"
    
    	payload := strings.NewReader("{\n  \"snapshot\": {\n    \"type\": \"comfyui-desktop-2-snapshot\",\n    \"snapshots\": [\n      {}\n    ]\n  },\n  \"models\": [\n    {\n      \"directory\": \"<string>\",\n      \"filename\": \"<string>\"\n    }\n  ],\n  \"source\": \"comfyui\",\n  \"workflow\": {},\n  \"name\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/import-bundles")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"snapshot\": {\n    \"type\": \"comfyui-desktop-2-snapshot\",\n    \"snapshots\": [\n      {}\n    ]\n  },\n  \"models\": [\n    {\n      \"directory\": \"<string>\",\n      \"filename\": \"<string>\"\n    }\n  ],\n  \"source\": \"comfyui\",\n  \"workflow\": {},\n  \"name\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/import-bundles")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"snapshot\": {\n    \"type\": \"comfyui-desktop-2-snapshot\",\n    \"snapshots\": [\n      {}\n    ]\n  },\n  \"models\": [\n    {\n      \"directory\": \"<string>\",\n      \"filename\": \"<string>\"\n    }\n  ],\n  \"source\": \"comfyui\",\n  \"workflow\": {},\n  \"name\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

400

401

403

408

413

415

429

503
    
    
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "workspaceId": "<string>",
      "expiresAt": "2023-11-07T05:31:56Z"
    }
    
    
    {
      "error": "<string>",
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
    
    
    {
      "error": "<string>",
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
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Store a local ComfyUI installation for the Create a Build wizard

Seite kopierenSeite kopieren

Stores a short-lived handoff of a local ComfyUI installation (its Desktop snapshot, the models it has installed, and optionally the workflow open in it) so the Create a Build wizard can open pre-filled from it. Local ComfyUI calls this on the user’s explicit request with the user’s own credential; the wizard then reads it back with GET /v1/import-bundles/. Nothing is resolved or built here: the bundle is stored as sent, and the wizard runs the snapshot and workflow through the existing resolve endpoints.

The bundle belongs to the caller’s workspace AND the caller’s user (for an API key, the user who created the key). Only that same workspace and user can ever read it; it is never public and never readable by another member of the workspace. It is kept, in the builder’s private storage, for 24 hours from creation (expiresAt) and then reads as not found; it is deleted within about two hours after that. A user may hold a limited number of unexpired bundles per workspace (20 by default; each builder deployment sets its own).

The request body must be sent as `application/json` (parameters such as charset are allowed) and is capped in size (31,457,280 bytes, 30 MiB, by default; each builder deployment sets its own, and the 413 message states it). Validation (applied before anything is stored): the body is a JSON object; `snapshot` is an object whose `type` is “comfyui-desktop-2-snapshot” and whose `snapshots` array is non-empty; `models` is a non-null array of at most 50,000 objects, each with a `directory` string of 1-256 characters and a `filename` string of 1-1024 characters; `workflow` is absent, null or an object; `name` is absent, null or a string of at most 200 characters with no NUL (U+0000); `source` is exactly “comfyui”; keys are matched exactly (case-sensitive), and unknown top-level keys are ignored and not stored. `snapshot`, `models` and `workflow` are stored and read back byte for byte, unknown members and large integers included.

Errors carry the identifier a caller branches on, never the wording: `INVALID_IMPORT_BUNDLE` (400) when the body is malformed JSON or breaks any validation rule above, `UNSUPPORTED_MEDIA_TYPE` (415) when it is not sent as application/json, `IMPORT_BUNDLE_TOO_LARGE` (413) when the body exceeds the cap, `IMPORT_BUNDLE_TIMEOUT` (408) when the body does not finish arriving within 60 seconds, `IMPORT_BUNDLE_LIMIT` (429) when the caller already holds its limit of unexpired bundles in this workspace (checked before the body is read, so a caller at its limit can stop sending), `IMPORT_BUNDLE_STORAGE_UNAVAILABLE` (503, no Retry-After) when this builder has no storage configured for import bundles, which no retry fixes, `IMPORT_BUNDLE_IN_PROGRESS` (429, with Retry-After) when the caller already has another import-bundle request (create or read) in progress on the builder instance it reached, and `IMPORT_BUNDLE_BUSY` (503, with Retry-After) when the instance’s memory budget for bundles stayed full for 5 seconds; retry either after the given seconds. One caller’s slow upload or download never makes another caller’s request busy unless the bundles in flight together exceed the budget.

Seite kopierenSeite kopieren

POST

/

v1

/

import-bundles

Ausprobieren

Store a local ComfyUI installation for the Create a Build wizard

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/import-bundles \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "snapshot": {
        "type": "comfyui-desktop-2-snapshot",
        "snapshots": [
          {}
        ]
      },
      "models": [
        {
          "directory": "<string>",
          "filename": "<string>"
        }
      ],
      "source": "comfyui",
      "workflow": {},
      "name": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/import-bundles"
    
    payload = {
        "snapshot": {
            "type": "comfyui-desktop-2-snapshot",
            "snapshots": [{}]
        },
        "models": [
            {
                "directory": "<string>",
                "filename": "<string>"
            }
        ],
        "source": "comfyui",
        "workflow": {},
        "name": "<string>"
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
        snapshot: {type: 'comfyui-desktop-2-snapshot', snapshots: [{}]},
        models: [{directory: '<string>', filename: '<string>'}],
        source: 'comfyui',
        workflow: {},
        name: '<string>'
      })
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/import-bundles', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/import-bundles",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'snapshot' => [
            'type' => 'comfyui-desktop-2-snapshot',
            'snapshots' => [
                    [
                                    
                    ]
            ]
        ],
        'models' => [
            [
                    'directory' => '<string>',
                    'filename' => '<string>'
            ]
        ],
        'source' => 'comfyui',
        'workflow' => [
            
        ],
        'name' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/builder/v1/import-bundles"
    
    	payload := strings.NewReader("{\n  \"snapshot\": {\n    \"type\": \"comfyui-desktop-2-snapshot\",\n    \"snapshots\": [\n      {}\n    ]\n  },\n  \"models\": [\n    {\n      \"directory\": \"<string>\",\n      \"filename\": \"<string>\"\n    }\n  ],\n  \"source\": \"comfyui\",\n  \"workflow\": {},\n  \"name\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/import-bundles")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"snapshot\": {\n    \"type\": \"comfyui-desktop-2-snapshot\",\n    \"snapshots\": [\n      {}\n    ]\n  },\n  \"models\": [\n    {\n      \"directory\": \"<string>\",\n      \"filename\": \"<string>\"\n    }\n  ],\n  \"source\": \"comfyui\",\n  \"workflow\": {},\n  \"name\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/import-bundles")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"snapshot\": {\n    \"type\": \"comfyui-desktop-2-snapshot\",\n    \"snapshots\": [\n      {}\n    ]\n  },\n  \"models\": [\n    {\n      \"directory\": \"<string>\",\n      \"filename\": \"<string>\"\n    }\n  ],\n  \"source\": \"comfyui\",\n  \"workflow\": {},\n  \"name\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

400

401

403

408

413

415

429

503
    
    
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "workspaceId": "<string>",
      "expiresAt": "2023-11-07T05:31:56Z"
    }
    
    
    {
      "error": "<string>",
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
    
    
    {
      "error": "<string>",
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
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Autorisierungen

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

erforderlich

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Body

application/json

snapshot

object

erforderlich

A ComfyUI Desktop snapshot export (the same format DesktopSnapshot reads), constrained for storage: `type` must be "comfyui-desktop-2-snapshot" and `snapshots` must be non-empty. Stored and returned as sent; feed it to POST /v1/snapshots/resolve to learn what it maps to.

Show child attributes

models

object[]

erforderlich

Every model file installed locally, possibly empty. Not the models the workflow needs; the wizard works those out from the workflow.

Maximum array length: `50000`

Show child attributes

source

enum<string>

erforderlich

Which client produced the bundle. Always "comfyui".

Verfügbare Optionen: 

`comfyui`

workflow

object | null

The workflow open in ComfyUI, stored as sent. Absent or null when none was sent.

name

string | null

Optional label for the bundle, at most 200 characters.

Maximum string length: `200`

#### Antwort

201

application/json

Stored. Hand `id` and `workspaceId` to the wizard; the bundle can be opened until expiresAt.

id

string<uuid>

erforderlich

The bundle id to open it by.

workspaceId

string

erforderlich

The workspace the bundle belongs to (the caller's). The wizard must be in this workspace to open it.

expiresAt

string<date-time>

erforderlich

When the bundle stops being readable (24 hours after creation).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/builder/store-a-local-comfyui-installation-for-the-create-a-build-wizard.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/builder/store-a-local-comfyui-installation-for-the-create-a-build-wizard)

[Read a ComfyUI Desktop snapshot as a build definition](https://docs.comfy.org/de/api-reference/builder/read-a-comfyui-desktop-snapshot-as-a-build-definition)[Open a stored import bundle](https://docs.comfy.org/de/api-reference/builder/open-a-stored-import-bundle)
