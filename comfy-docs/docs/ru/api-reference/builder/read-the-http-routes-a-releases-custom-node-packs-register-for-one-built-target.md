---
url: https://docs.comfy.org/ru/api-reference/builder/read-the-http-routes-a-releases-custom-node-packs-register-for-one-built-target/
title: Read the HTTP routes a release's custom node packs register, for one built target - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:02.207751+00:00
---

# Read the HTTP routes a release's custom node packs register, for one built target - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/read-the-http-routes-a-releases-custom-node-packs-register-for-one-built-target/

Read the HTTP routes a release's custom node packs register, for one built target

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/routes \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/routes"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/routes', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/routes",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/routes"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/routes")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/routes")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "routes": [
        {
          "method": "GET",
          "path": "/rgthree/api/{type}/info",
          "pack": "rgthree-comfy"
        }
      ],
      "static": [
        {
          "prefix": "/kjweb_async",
          "pack": "comfyui-kjnodes"
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Read the HTTP routes a release's custom node packs register, for one built target

Копировать страницуКопировать страницу

Returns the routes and static folders the release’s custom node packs registered on ComfyUI’s web server, captured when the build check booted the target’s ComfyUI on CPU. A route is listed when its handler’s code lives under a custom_nodes folder, and a static folder when its directory does, each named by its pack; ComfyUI’s own routes, the /api copy ComfyUI adds for each route a pack registers on its route table (PromptServer.instance.routes), and the folders ComfyUI serves for a pack under /extensions/ and /api/workflow_templates/ are left out. A route a pack adds straight onto the app or onto a sub-application gets no /api copy, so it is listed once, at the path the pack gave it. A pack that failed to import on the CPU-only build check registered nothing there, so its routes are absent. The list is written by the code the build runs, so it is a claim by the build, not a verdict: a caller must not let it override a path the caller serves itself. os and gpu select a target; the default is the first ready one. 404 when no ready target matches, or when the target selected has no captured route list, which includes every release built before the list was captured; another ready target’s list is not tried in its place. The tenant guard is the whole authorization model: a release in another workspace is a 404, not a 403.

Копировать страницуКопировать страницу

GET

/

v1

/

releases

/

{id}

/

routes

Попробовать

Read the HTTP routes a release's custom node packs register, for one built target

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/routes \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/routes"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/routes', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/routes",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/routes"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/routes")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/routes")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "routes": [
        {
          "method": "GET",
          "path": "/rgthree/api/{type}/info",
          "pack": "rgthree-comfy"
        }
      ],
      "static": [
        {
          "prefix": "/kjweb_async",
          "pack": "comfyui-kjnodes"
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

routes

object[]

обязательно

The routes the packs registered, sorted by path then method.

Show child attributes

static

object[]

обязательно

The static folders the packs serve, sorted by prefix.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/read-the-http-routes-a-releases-custom-node-packs-register-for-one-built-target.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/read-the-http-routes-a-releases-custom-node-packs-register-for-one-built-target)

[Read a release's custom-node frontend files for one built target](https://docs.comfy.org/ru/api-reference/builder/read-a-releases-custom-node-frontend-files-for-one-built-target)[Read the custom node packs a release built without, for one built target](https://docs.comfy.org/ru/api-reference/builder/read-the-custom-node-packs-a-release-built-without-for-one-built-target)
