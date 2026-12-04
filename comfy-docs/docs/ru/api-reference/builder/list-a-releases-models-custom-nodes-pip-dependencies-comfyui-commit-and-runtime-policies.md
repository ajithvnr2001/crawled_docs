---
url: https://docs.comfy.org/ru/api-reference/builder/list-a-releases-models-custom-nodes-pip-dependencies-comfyui-commit-and-runtime-policies/
title: List a release's models, custom nodes, pip dependencies, ComfyUI commit and runtime policies - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.050193+00:00
---

# List a release's models, custom nodes, pip dependencies, ComfyUI commit and runtime policies - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/list-a-releases-models-custom-nodes-pip-dependencies-comfyui-commit-and-runtime-policies/

List a release's models, custom nodes, pip dependencies, ComfyUI commit and runtime policies

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/manifest \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/manifest"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/manifest', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/manifest",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/manifest"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/manifest")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/manifest")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "models": [
        {
          "type": "<string>",
          "filename": "<string>",
          "downloadUrl": "<string>",
          "sha256": "<string>",
          "expiresAt": "2023-11-07T05:31:56Z"
        }
      ],
      "customNodes": [
        {
          "name": "<string>",
          "repository": "<string>",
          "commit": "<string>",
          "nodeId": "<string>",
          "version": "<string>"
        }
      ],
      "comfyuiCommit": "<string>",
      "pipDependencies": "<string>",
      "modelPolicy": {
        "mode": "allowlist",
        "list": [
          "<string>"
        ]
      },
      "partnerNodePolicy": {
        "mode": "allowlist",
        "list": [
          "<string>"
        ]
      },
      "customNodePolicy": {
        "mode": "allowlist",
        "list": [
          "<string>"
        ]
      }
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# List a release's models, custom nodes, pip dependencies, ComfyUI commit and runtime policies

Копировать страницуКопировать страницу

Returns the release's pre-installed models (each with a ready-to-use download URL and its target model directory), its pinned custom nodes, its frozen pip dependency overrides, the ComfyUI commit it was built from, and its runtime allow/deny policies for models, partner nodes and custom nodes, projected from the release's sealed manifest. A client uses this after downloading the archive to stage models into models/<type>/<filename> before starting ComfyUI. The archive itself carries only code and the environment, never weights. A release that has not been frozen yet, or a deleted release whose stored files are gone, returns empty. The base image the release sealed is not yet part of this projection. The tenant guard is the whole authorization model: a release in another workspace is a 404, not a 403. 

Копировать страницуКопировать страницу

GET

/

v1

/

releases

/

{id}

/

manifest

Попробовать

List a release's models, custom nodes, pip dependencies, ComfyUI commit and runtime policies

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/manifest \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/manifest"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/manifest', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/manifest",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/manifest"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/manifest")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/manifest")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "models": [
        {
          "type": "<string>",
          "filename": "<string>",
          "downloadUrl": "<string>",
          "sha256": "<string>",
          "expiresAt": "2023-11-07T05:31:56Z"
        }
      ],
      "customNodes": [
        {
          "name": "<string>",
          "repository": "<string>",
          "commit": "<string>",
          "nodeId": "<string>",
          "version": "<string>"
        }
      ],
      "comfyuiCommit": "<string>",
      "pipDependencies": "<string>",
      "modelPolicy": {
        "mode": "allowlist",
        "list": [
          "<string>"
        ]
      },
      "partnerNodePolicy": {
        "mode": "allowlist",
        "list": [
          "<string>"
        ]
      },
      "customNodePolicy": {
        "mode": "allowlist",
        "list": [
          "<string>"
        ]
      }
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

models

object[]

обязательно

The release's pre-installed models. Empty when the release declares none.

Show child attributes

customNodes

object[]

обязательно

The release's pinned custom nodes: public nodes cloned or downloaded at a resolved commit or registry version, and private nodes installed from an uploaded zip. Empty when the release declares none.

Show child attributes

comfyuiCommit

string

The ComfyUI commit this release was built from: the full SHA the definition's baseComfyVersion (a tag, a branch or a commit) resolved to when the release was frozen, so a release cut from a branch names which point of it went in. The version the definition asked for is on the release's own `definition`, where the release carries one. Absent when the release has not been frozen yet, froze without resolving one, or was deleted and its stored files are gone.

pipDependencies

string

The release's frozen pipDependencies, as a requirements.txt (one requirement per line, `#` comments allowed): version pins applied as overrides in the resolve so these exact pins won, and https wheel addresses added to the resolve as roots. Absent when the release set none.

modelPolicy

object | null

Runtime allow/deny list for models the user may add. Absent when the release sets none. Advisory metadata for the client to enforce; the backend does not gate on it here.

Show child attributes

partnerNodePolicy

object | null

Runtime allow/deny list for partner nodes. Absent when the release sets none.

Show child attributes

customNodePolicy

object | null

Runtime allow/deny list for custom nodes the user may add. An entry names a node the way the definition's author wrote it, which today is a registry node id ("rgthree-comfy") or a pack's display name ("ComfyUI Impact Pack"). Absent when the release sets none.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/list-a-releases-models-custom-nodes-pip-dependencies-comfyui-commit-and-runtime-policies.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/list-a-releases-models-custom-nodes-pip-dependencies-comfyui-commit-and-runtime-policies)

[Delete a release](https://docs.comfy.org/ru/api-reference/builder/delete-a-release)[Read a release's full build log](https://docs.comfy.org/ru/api-reference/builder/read-a-releases-full-build-log)
