---
url: https://docs.comfy.org/ru/api-reference/deploy/list-the-callers-deployments/
title: List the caller's deployments - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:03.276606+00:00
---

# List the caller's deployments - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/deploy/list-the-callers-deployments/

List the caller's deployments

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

503
    
    
    {
      "deployments": [
        {
          "id": "<string>",
          "status": "queued",
          "releaseId": "<string>",
          "createdBy": "<string>",
          "createdAt": "2023-11-07T05:31:56Z",
          "updatedAt": "2023-11-07T05:31:56Z",
          "projectId": "<string>",
          "name": "<string>",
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
          "endpointUrl": "<string>",
          "progress": {
            "step": "staging_models",
            "attempt": 123,
            "startedAt": "2023-11-07T05:31:56Z",
            "updatedAt": "2023-11-07T05:31:56Z",
            "modelsDone": 123,
            "modelsTotal": 123,
            "bytesDone": 123,
            "bytesTotal": 123,
            "bytesTotalIsFloor": true,
            "currentModel": "<string>",
            "bytesPerSecond": 123,
            "etaSeconds": 123,
            "placingModels": true
          },
          "waitingForBuild": "<string>",
          "deletedAt": "2023-11-07T05:31:56Z",
          "deletedBy": "<string>"
        }
      ],
      "total": 123,
      "hasMore": true,
      "nextCursor": "<string>"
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

# List the caller's deployments

Копировать страницуКопировать страницу

Paginated, newest first. Scoped to the caller’s workspace. Deleted deployments are included, carrying deletedAt and deletedBy. A deployment is never removed from this list, which is the point: one that vanished left nobody a record of what had been there or who took it away. A deleted deployment keeps the status its release settled it at, so it reads as stopped alongside the rest.

Копировать страницуКопировать страницу

GET

/

v1

/

deployments

Попробовать

List the caller's deployments

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

503
    
    
    {
      "deployments": [
        {
          "id": "<string>",
          "status": "queued",
          "releaseId": "<string>",
          "createdBy": "<string>",
          "createdAt": "2023-11-07T05:31:56Z",
          "updatedAt": "2023-11-07T05:31:56Z",
          "projectId": "<string>",
          "name": "<string>",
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
          "endpointUrl": "<string>",
          "progress": {
            "step": "staging_models",
            "attempt": 123,
            "startedAt": "2023-11-07T05:31:56Z",
            "updatedAt": "2023-11-07T05:31:56Z",
            "modelsDone": 123,
            "modelsTotal": 123,
            "bytesDone": 123,
            "bytesTotal": 123,
            "bytesTotalIsFloor": true,
            "currentModel": "<string>",
            "bytesPerSecond": 123,
            "etaSeconds": 123,
            "placingModels": true
          },
          "waitingForBuild": "<string>",
          "deletedAt": "2023-11-07T05:31:56Z",
          "deletedBy": "<string>"
        }
      ],
      "total": 123,
      "hasMore": true,
      "nextCursor": "<string>"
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

#### Параметры запроса

status

enum<string>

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

after

string

Opaque pagination cursor from a previous response's nextCursor.

buildId

string

Only the deployments of this build, deleted ones included as on the whole list.

name

string

Only the live deployment holding this name within buildId, which a name requires; a deleted deployment never matches. This is how a caller turns a build and a name into the id every other route takes.

projectId

string

Only the deployments that belong to this project: a project id, or `default` for the workspace's default project, which holds every deployment created without one. The default project is named only by `default`: its own id, like any id no deployment records, matches nothing. It narrows the list and grants nothing: every workspace member can list every project's deployments.

limit

integer

по умолчанию:20

Требуемый диапазон: `1 <= x <= 100`

#### Ответ

200

application/json

OK

deployments

object[]

обязательно

Show child attributes

total

integer

обязательно

Total deployments matching the query.

hasMore

boolean

обязательно

True when more results follow the returned page.

nextCursor

string

Present when hasMore is true; pass as after to fetch the next page.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/deploy/list-the-callers-deployments.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/deploy/list-the-callers-deployments)

[Join an upload's pieces into its one object](https://docs.comfy.org/ru/api-reference/builder/join-an-uploads-pieces-into-its-one-object)[Create a deployment](https://docs.comfy.org/ru/api-reference/deploy/create-a-deployment)
