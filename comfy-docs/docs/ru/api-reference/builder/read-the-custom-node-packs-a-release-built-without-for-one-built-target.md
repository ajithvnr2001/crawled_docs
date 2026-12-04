---
url: https://docs.comfy.org/ru/api-reference/builder/read-the-custom-node-packs-a-release-built-without-for-one-built-target/
title: Read the custom node packs a release built without, for one built target - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:02.143463+00:00
---

# Read the custom node packs a release built without, for one built target - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/read-the-custom-node-packs-a-release-built-without-for-one-built-target/

Read the custom node packs a release built without, for one built target

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "packs": [
        {
          "folder": "seedvr2_videoupscaler",
          "cause": "No module named 'cv2'",
          "registryId": "seedvr2_videoupscaler",
          "repository": "https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler"
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Read the custom node packs a release built without, for one built target

Копировать страницуКопировать страницу

Returns the declared custom node packs that failed to import when the build check booted the target’s ComfyUI on CPU, each with a short cause: the last line of the import error, or “needs a GPU” when the pack needs an NVIDIA or CUDA library the check does not have. Such a pack no longer fails the build: the build passes without it, and its nodes are missing from the catalog. Where the build then booted the target’s image on a GPU, the list names only the packs that still failed there, and is empty when every pack loaded there, beside a whole catalog. The list is stored only for a build where a pack failed, so 404 when the target has none: every declared pack imported, the release was built before the list was captured, or the list could not be saved. A 404 says nothing about which packs a partial catalog lacks. os and gpu select a target; the default is the first ready one. 404 also when no ready target matches. The tenant guard is the whole authorization model: a release in another workspace is a 404, not a 403.

Копировать страницуКопировать страницу

GET

/

v1

/

releases

/

{id}

/

unsupported-packs

Попробовать

Read the custom node packs a release built without, for one built target

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/unsupported-packs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "packs": [
        {
          "folder": "seedvr2_videoupscaler",
          "cause": "No module named 'cv2'",
          "registryId": "seedvr2_videoupscaler",
          "repository": "https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler"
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

#### Параметры пути

id

string

обязательно

#### Параметры запроса

os

enum<string>

Доступные опции: 

`linux`, 

`windows`, 

`mac`

gpu

enum<string>

Доступные опции: 

`nvidia`, 

`amd`, 

`cpu`, 

`mps`

#### Ответ

200

application/json

OK

packs

object[]

обязательно

The declared packs that failed to import, in the order the build declared them.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/read-the-custom-node-packs-a-release-built-without-for-one-built-target.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/read-the-custom-node-packs-a-release-built-without-for-one-built-target)

[Read the HTTP routes a release's custom node packs register, for one built target](https://docs.comfy.org/ru/api-reference/builder/read-the-http-routes-a-releases-custom-node-packs-register-for-one-built-target)[Build an additional target for a cut release](https://docs.comfy.org/ru/api-reference/builder/build-an-additional-target-for-a-cut-release)
