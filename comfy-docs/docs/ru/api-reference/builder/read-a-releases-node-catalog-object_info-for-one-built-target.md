---
url: https://docs.comfy.org/ru/api-reference/builder/read-a-releases-node-catalog-object_info-for-one-built-target/
title: Read a release's node catalog (object_info) for one built target - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.847961+00:00
---

# Read a release's node catalog (object_info) for one built target - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/read-a-releases-node-catalog-object_info-for-one-built-target/

Read a release's node catalog (object_info) for one built target

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/catalog \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/catalog"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/catalog', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/catalog",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/catalog"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/catalog")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/catalog")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {}
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Read a release's node catalog (object_info) for one built target

Копировать страницуКопировать страницу

Returns the node catalog the release's ComfyUI served at build time: the /object_info captured by the sandbox boot smoke, rendered with the release's sealed model list so every loader combo names exactly the files the release stages. This is what an editor needs to offer this build's nodes and models without a running instance, and it is the same template shape Cloud's own catalog is rendered from, so the two cannot drift. os and gpu select a target; the default is the first ready one. raw=true returns the captured template unrendered (loader combos hold put_<folder>.safetensors placeholders) for a caller that renders itself. When a declared node pack failed to import on the build check, the build still passes without it and its catalog is the partial one, which lacks that pack's nodes. This route serves the partial catalog only to a caller that passes partial=true, when no whole catalog exists, with X-Catalog-Complete false; /v1/releases/{id}/unsupported-packs names the missing packs and why. Without partial=true such a release answers 404, as a release with no captured catalog always has, so a caller that would take any catalog it is served as the whole node set never takes a partial one. 404 when the release has no ready target with a captured catalog. The tenant guard is the whole authorization model: a release in another workspace is a 404, not a 403. 

Копировать страницуКопировать страницу

GET

/

v1

/

releases

/

{id}

/

catalog

Попробовать

Read a release's node catalog (object_info) for one built target

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/catalog \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/catalog"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/catalog', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/catalog",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/catalog"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/catalog")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/catalog")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {}
    
    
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

raw

boolean

partial

boolean

true to be served the partial catalog when the target has no whole one. A caller passing it must read X-Catalog-Complete and not refuse a node for its absence from a partial catalog.

#### Ответ

200

application/json

OK

The object_info document, keyed by node class. Rendered unless raw=true. Served as the exact bytes the build's ComfyUI produced: a node's widget values are read positionally, so the key order inside a node is load-bearing, and a seed maximum is 2**64-1, which no double can hold. Parse it with a decoder that keeps key order and does not widen integers.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/read-a-releases-node-catalog-object_info-for-one-built-target.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/read-a-releases-node-catalog-object_info-for-one-built-target)

[Read a release's full build log](https://docs.comfy.org/ru/api-reference/builder/read-a-releases-full-build-log)[Read a release's custom-node frontend files for one built target](https://docs.comfy.org/ru/api-reference/builder/read-a-releases-custom-node-frontend-files-for-one-built-target)
