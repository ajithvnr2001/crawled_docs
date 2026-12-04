---
url: https://docs.comfy.org/ru/api-reference/builder/list-the-build-targets-a-release-can-be-cut-for/
title: List the build targets a release can be cut for - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.105797+00:00
---

# List the build targets a release can be cut for - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/list-the-build-targets-a-release-can-be-cut-for/

List the build targets a release can be cut for

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/build-targets \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/build-targets"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/build-targets', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/build-targets",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/build-targets"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/build-targets")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/build-targets")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200
    
    
    {
      "targets": [
        {
          "target": {
            "os": "linux",
            "gpu": "nvidia",
            "accelVariant": "<string>"
          },
          "label": "<string>",
          "artifactKind": "image",
          "default": true
        }
      ]
    }

API Reference

# List the build targets a release can be cut for

Копировать страницуКопировать страницу

The (os, gpu) pairs the builder can produce a verified artifact for, so the build dialog can offer them as a checklist. Static and identical for every caller; it is the same allow-list cutVersion and addArtifact validate a requested target against, so the menu and validation cannot drift. The Target enums are deliberately wider than this list (they carry pairs the builder does not build yet), so a client that reads the enums instead of this endpoint will offer targets that are rejected at cut time.

Копировать страницуКопировать страницу

GET

/

v1

/

build-targets

Попробовать

List the build targets a release can be cut for

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/build-targets \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/build-targets"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/build-targets', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/build-targets",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/build-targets"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/build-targets")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/build-targets")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200
    
    
    {
      "targets": [
        {
          "target": {
            "os": "linux",
            "gpu": "nvidia",
            "accelVariant": "<string>"
          },
          "label": "<string>",
          "artifactKind": "image",
          "default": true
        }
      ]
    }

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Ответ

200 - application/json

OK

targets

object[]

обязательно

The buildable targets, in menu order.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/list-the-build-targets-a-release-can-be-cut-for.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/list-the-build-targets-a-release-can-be-cut-for)

[List the curated base images a build may build on](https://docs.comfy.org/ru/api-reference/builder/list-the-curated-base-images-a-build-may-build-on)[The build ceilings this workspace is held to](https://docs.comfy.org/ru/api-reference/builder/the-build-ceilings-this-workspace-is-held-to)
