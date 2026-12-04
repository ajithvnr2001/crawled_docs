---
url: https://docs.comfy.org/ru/api-reference/deploy/create-a-deployment/
title: Create a deployment - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:02.578377+00:00
---

# Create a deployment - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/deploy/create-a-deployment/

Create a deployment

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/deploy/v1/deployments \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "releaseId": "<string>",
      "computeConfig": {
        "gpuClass": "<string>",
        "region": "<string>",
        "min": 1,
        "max": 2,
        "keepWarmSeconds": 615,
        "startupArgs": [
          "<string>"
        ]
      },
      "name": "<string>",
      "editor": true
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments"
    
    payload = {
        "releaseId": "<string>",
        "computeConfig": {
            "gpuClass": "<string>",
            "region": "<string>",
            "min": 1,
            "max": 2,
            "keepWarmSeconds": 615,
            "startupArgs": ["<string>"]
        },
        "name": "<string>",
        "editor": True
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
        releaseId: '<string>',
        computeConfig: {
          gpuClass: '<string>',
          region: '<string>',
          min: 1,
          max: 2,
          keepWarmSeconds: 615,
          startupArgs: ['<string>']
        },
        name: '<string>',
        editor: true
      })
    };
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'releaseId' => '<string>',
        'computeConfig' => [
            'gpuClass' => '<string>',
            'region' => '<string>',
            'min' => 1,
            'max' => 2,
            'keepWarmSeconds' => 615,
            'startupArgs' => [
                    '<string>'
            ]
        ],
        'name' => '<string>',
        'editor' => true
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments"
    
    	payload := strings.NewReader("{\n  \"releaseId\": \"<string>\",\n  \"computeConfig\": {\n    \"gpuClass\": \"<string>\",\n    \"region\": \"<string>\",\n    \"min\": 1,\n    \"max\": 2,\n    \"keepWarmSeconds\": 615,\n    \"startupArgs\": [\n      \"<string>\"\n    ]\n  },\n  \"name\": \"<string>\",\n  \"editor\": true\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/deploy/v1/deployments")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"releaseId\": \"<string>\",\n  \"computeConfig\": {\n    \"gpuClass\": \"<string>\",\n    \"region\": \"<string>\",\n    \"min\": 1,\n    \"max\": 2,\n    \"keepWarmSeconds\": 615,\n    \"startupArgs\": [\n      \"<string>\"\n    ]\n  },\n  \"name\": \"<string>\",\n  \"editor\": true\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"releaseId\": \"<string>\",\n  \"computeConfig\": {\n    \"gpuClass\": \"<string>\",\n    \"region\": \"<string>\",\n    \"min\": 1,\n    \"max\": 2,\n    \"keepWarmSeconds\": 615,\n    \"startupArgs\": [\n      \"<string>\"\n    ]\n  },\n  \"name\": \"<string>\",\n  \"editor\": true\n}"
    
    response = http.request(request)
    puts response.read_body

202

400

401

402

403

404

409

429

503
    
    
    {
      "id": "<string>",
      "status": "queued",
      "statusUrl": "<string>",
      "name": "<string>"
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

# Create a deployment

Копировать страницуКопировать страницу

Starts a deployment of a cut release in the caller’s workspace and returns its id. Async: poll statusUrl until the status is ready or failed. An optional Idempotency-Key header dedupes retries; a retry naming a name other than the one the deployment holds is a 409. An optional name labels the deployment within its build. Without one, the deployment is named production where its build has no live deployment, and otherwise deployment-N at the lowest N its build has free. A name a live deployment of the same build already holds is a 409 NAME_TAKEN, and a malformed one a 400 INVALID_NAME. A create with no name that concurrent creates in its build keep beating to the default is a 409 NAME_RACE, to send again.

Копировать страницуКопировать страницу

POST

/

v1

/

deployments

Попробовать

Create a deployment

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/deploy/v1/deployments \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "releaseId": "<string>",
      "computeConfig": {
        "gpuClass": "<string>",
        "region": "<string>",
        "min": 1,
        "max": 2,
        "keepWarmSeconds": 615,
        "startupArgs": [
          "<string>"
        ]
      },
      "name": "<string>",
      "editor": true
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments"
    
    payload = {
        "releaseId": "<string>",
        "computeConfig": {
            "gpuClass": "<string>",
            "region": "<string>",
            "min": 1,
            "max": 2,
            "keepWarmSeconds": 615,
            "startupArgs": ["<string>"]
        },
        "name": "<string>",
        "editor": True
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
        releaseId: '<string>',
        computeConfig: {
          gpuClass: '<string>',
          region: '<string>',
          min: 1,
          max: 2,
          keepWarmSeconds: 615,
          startupArgs: ['<string>']
        },
        name: '<string>',
        editor: true
      })
    };
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'releaseId' => '<string>',
        'computeConfig' => [
            'gpuClass' => '<string>',
            'region' => '<string>',
            'min' => 1,
            'max' => 2,
            'keepWarmSeconds' => 615,
            'startupArgs' => [
                    '<string>'
            ]
        ],
        'name' => '<string>',
        'editor' => true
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments"
    
    	payload := strings.NewReader("{\n  \"releaseId\": \"<string>\",\n  \"computeConfig\": {\n    \"gpuClass\": \"<string>\",\n    \"region\": \"<string>\",\n    \"min\": 1,\n    \"max\": 2,\n    \"keepWarmSeconds\": 615,\n    \"startupArgs\": [\n      \"<string>\"\n    ]\n  },\n  \"name\": \"<string>\",\n  \"editor\": true\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/deploy/v1/deployments")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"releaseId\": \"<string>\",\n  \"computeConfig\": {\n    \"gpuClass\": \"<string>\",\n    \"region\": \"<string>\",\n    \"min\": 1,\n    \"max\": 2,\n    \"keepWarmSeconds\": 615,\n    \"startupArgs\": [\n      \"<string>\"\n    ]\n  },\n  \"name\": \"<string>\",\n  \"editor\": true\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"releaseId\": \"<string>\",\n  \"computeConfig\": {\n    \"gpuClass\": \"<string>\",\n    \"region\": \"<string>\",\n    \"min\": 1,\n    \"max\": 2,\n    \"keepWarmSeconds\": 615,\n    \"startupArgs\": [\n      \"<string>\"\n    ]\n  },\n  \"name\": \"<string>\",\n  \"editor\": true\n}"
    
    response = http.request(request)
    puts response.read_body

202

400

401

402

403

404

409

429

503
    
    
    {
      "id": "<string>",
      "status": "queued",
      "statusUrl": "<string>",
      "name": "<string>"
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

A workspace-scoped Cloud JWT.

#### Заголовки

Idempotency-Key

string

#### Тело

application/json

releaseId

string

обязательно

The cut release to run.

computeConfig

object

обязательно

The requested serverless shape. The endpoint autoscales between min and max workers on demand (min 0 scales to zero when idle). region names where the deployment runs, at any level the catalog lists: the endpoint and its network volume stay bound to that placement. Changing GPU class or region creates a separate copy while preserving the deployment id and URL. Deployment reads report serving settings while ready; stopped/failed reads report accepted next-start settings when a compute request is stored.

Show child attributes

name

string

The deployment's name, unique among its build's live deployments: 1 to 40 of a-z, 0-9 and -, starting and ending with a letter or a digit and never with dep-, so no name reads as an id. Omitted, production where the build has no live deployment, else deployment-N at the lowest free N.

Required string length: `1 - 40`

Pattern: `^[a-z0-9]([a-z0-9-]{0,38}[a-z0-9])?$`

editor

boolean

Whether the deployment keeps a CPU server answering its custom nodes' own routes while it is edited in the editor. Omitted, true.

#### Ответ

202

application/json

Accepted; poll statusUrl.

id

string

обязательно

Deployment id (dep-...).

status

enum<string>

обязательно

Lifecycle state. unhealthy is a recoverable post-ready state: the deployment was serving but its endpoint degraded or vanished, and the control plane will move it back to ready if it recovers. stop_failed means a stop ran but could not release the compute, so the deployment may still be holding (and billing for) its endpoint; it is not terminal, and stopping it again retries the release. stopped and failed are terminal.

Доступные опции: 

`queued`, 

`provisioning`, 

`starting`, 

`ready`, 

`unhealthy`, 

`stopping`, 

`stop_failed`, 

`stopped`, 

`failed`

statusUrl

string

обязательно

name

string | null

The deployment's name, unique among its build's live deployments; null on a deployment created before names until it is given one.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/deploy/create-a-deployment.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/deploy/create-a-deployment)

[List the caller's deployments](https://docs.comfy.org/ru/api-reference/deploy/list-the-callers-deployments)[Get a deployment's status](https://docs.comfy.org/ru/api-reference/deploy/get-a-deployments-status)
