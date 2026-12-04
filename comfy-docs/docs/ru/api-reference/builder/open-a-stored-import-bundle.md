---
url: https://docs.comfy.org/ru/api-reference/builder/open-a-stored-import-bundle/
title: Open a stored import bundle - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.659707+00:00
---

# Open a stored import bundle - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/open-a-stored-import-bundle/

Open a stored import bundle

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/import-bundles/{id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/import-bundles/{id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/import-bundles/{id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/import-bundles/{id}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
      CURLOPT_HTTPHEADER => [
        "Authorization: Bearer <token>"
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
    	"net/http"
    	"io"
    )
    
    func main() {
    
    	url := "https://platformapi.comfy.org/builder/v1/import-bundles/{id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/import-bundles/{id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/import-bundles/{id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

404

429

503
    
    
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "workspaceId": "<string>",
      "createdAt": "2023-11-07T05:31:56Z",
      "expiresAt": "2023-11-07T05:31:56Z",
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
      "name": "<string>",
      "workflow": {}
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

# Open a stored import bundle

Копировать страницуКопировать страницу

Returns a bundle stored by POST /v1/import-bundles, for the Create a Build wizard to pre-fill from. Readable only by the workspace AND the user that created it, and only until it expires 24 hours after creation. Every other case (no such bundle, malformed id, expired, another workspace, another user in the same workspace) is the same 404 `IMPORT_BUNDLE_NOT_FOUND` with an identical body, so a 404 does not say whether the bundle exists: the wizard should tell the user the bundle is unavailable or belongs to another workspace or user, not that it was never created. `IMPORT_BUNDLE_IN_PROGRESS` (429, with Retry-After) means the caller already has another import-bundle request in progress, and `IMPORT_BUNDLE_BUSY` (503, with Retry-After) that the instance’s memory budget for bundles stayed full for 5 seconds; retry either after the given seconds. The body is written within 60 seconds; a caller that reads it slower than that is cut off with an incomplete body and should retry.

Копировать страницуКопировать страницу

GET

/

v1

/

import-bundles

/

{id}

Попробовать

Open a stored import bundle

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/import-bundles/{id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/import-bundles/{id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/import-bundles/{id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/import-bundles/{id}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
      CURLOPT_HTTPHEADER => [
        "Authorization: Bearer <token>"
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
    	"net/http"
    	"io"
    )
    
    func main() {
    
    	url := "https://platformapi.comfy.org/builder/v1/import-bundles/{id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/import-bundles/{id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/import-bundles/{id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

404

429

503
    
    
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "workspaceId": "<string>",
      "createdAt": "2023-11-07T05:31:56Z",
      "expiresAt": "2023-11-07T05:31:56Z",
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
      "name": "<string>",
      "workflow": {}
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

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Параметры пути

id

string

обязательно

#### Ответ

200

application/json

OK

A stored import bundle as its creator reads it back. Answers "what did the user's local ComfyUI have installed and open when they asked to deploy it". It is a record of the local machine, not a build definition: nothing in it has been resolved or checked against the registry.

id

string<uuid>

обязательно

workspaceId

string

обязательно

The workspace the bundle belongs to; always the caller's.

createdAt

string<date-time>

обязательно

expiresAt

string<date-time>

обязательно

When the bundle stops being readable. Not a countdown the wizard needs to enforce: the builder already refuses expired bundles.

snapshot

object

обязательно

A ComfyUI Desktop snapshot export (the same format DesktopSnapshot reads), constrained for storage: `type` must be "comfyui-desktop-2-snapshot" and `snapshots` must be non-empty. Stored and returned as sent; feed it to POST /v1/snapshots/resolve to learn what it maps to.

Show child attributes

models

object[]

обязательно

Every model file installed locally, as sent. Not the models the workflow needs, and not a statement that any of them can be downloaded for a build.

Show child attributes

name

string

The label sent at create. Absent when none was sent.

workflow

object

The workflow sent at create, as sent. Absent when none was sent.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/open-a-stored-import-bundle.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/open-a-stored-import-bundle)

[Store a local ComfyUI installation for the Create a Build wizard](https://docs.comfy.org/ru/api-reference/builder/store-a-local-comfyui-installation-for-the-create-a-build-wizard)[List the curated base images a build may build on](https://docs.comfy.org/ru/api-reference/builder/list-the-curated-base-images-a-build-may-build-on)
