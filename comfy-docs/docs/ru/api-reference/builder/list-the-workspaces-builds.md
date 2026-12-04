---
url: https://docs.comfy.org/ru/api-reference/builder/list-the-workspaces-builds/
title: List the workspace's builds - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.441449+00:00
---

# List the workspace's builds - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/list-the-workspaces-builds/

List the workspace's builds

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/builds \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/builds"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/builds', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/builds",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/builds"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/builds")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/builds")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400
    
    
    {
      "builds": [
        {
          "id": "<string>",
          "name": "<string>",
          "createdBy": "<string>",
          "updatedAt": "2023-11-07T05:31:56Z",
          "description": "<string>",
          "numModels": 123,
          "numAllowedModels": 123,
          "numCustomNodes": 123,
          "numPartnerNodes": 123,
          "sizeBytes": 123,
          "numUnsizedItems": 123
        }
      ],
      "nextCursor": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# List the workspace's builds

Копировать страницуКопировать страницу

Paginated, newest first. Scoped to the caller’s workspace, optionally filtered by creator.

Копировать страницуКопировать страницу

GET

/

v1

/

builds

Попробовать

List the workspace's builds

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/builds \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/builds"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/builds', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/builds",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/builds"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/builds")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/builds")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400
    
    
    {
      "builds": [
        {
          "id": "<string>",
          "name": "<string>",
          "createdBy": "<string>",
          "updatedAt": "2023-11-07T05:31:56Z",
          "description": "<string>",
          "numModels": 123,
          "numAllowedModels": 123,
          "numCustomNodes": 123,
          "numPartnerNodes": 123,
          "sizeBytes": 123,
          "numUnsizedItems": 123
        }
      ],
      "nextCursor": "<string>"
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

#### Параметры запроса

limit

integer

по умолчанию:20

Требуемый диапазон: `1 <= x <= 100`

cursor

string

Opaque pagination cursor from a previous response's nextCursor.

createdBy

string

Matched exactly against the createdBy a build already reports in BuildSummary. An id nobody in this workspace has built under returns an empty page rather than an error. Resend it with every cursor: the cursor carries the position, not the filter, so dropping it mid-page returns the whole workspace from that point.

#### Ответ

200

application/json

OK

builds

object[]

обязательно

Show child attributes

nextCursor

string

Present when more results follow.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/list-the-workspaces-builds.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/list-the-workspaces-builds)

[The build ceilings this workspace is held to](https://docs.comfy.org/ru/api-reference/builder/the-build-ceilings-this-workspace-is-held-to)[Create a build](https://docs.comfy.org/ru/api-reference/builder/create-a-build)
