---
url: https://docs.comfy.org/ru/api-reference/builder/list-the-workspaces-private-content/
title: List the workspace's private content - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.499692+00:00
---

# List the workspace's private content - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/list-the-workspaces-private-content/

List the workspace's private content

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/blobs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/blobs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/blobs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/blobs",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/blobs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/blobs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/blobs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200
    
    
    {
      "blobs": [
        {
          "blobId": "<string>",
          "kind": "node_zip",
          "filename": "<string>",
          "sizeBytes": 123,
          "sha256": "<string>",
          "status": "pending",
          "createdAt": "2023-11-07T05:31:56Z",
          "blake3": "<string>"
        }
      ]
    }

API Reference

# List the workspace's private content

Копировать страницуКопировать страницу

Lists the private custom-node zips and models the workspace has uploaded, newest first. A build definition references these by blobId.

Копировать страницуКопировать страницу

GET

/

v1

/

blobs

Попробовать

List the workspace's private content

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/blobs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/blobs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/blobs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/blobs",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/blobs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/blobs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/blobs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200
    
    
    {
      "blobs": [
        {
          "blobId": "<string>",
          "kind": "node_zip",
          "filename": "<string>",
          "sizeBytes": 123,
          "sha256": "<string>",
          "status": "pending",
          "createdAt": "2023-11-07T05:31:56Z",
          "blake3": "<string>"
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

#### Параметры запроса

limit

integer

по умолчанию:20

Требуемый диапазон: `1 <= x <= 100`

kind

enum<string>

Доступные опции: 

`node_zip`, 

`model`

#### Ответ

200 - application/json

OK

blobs

object[]

обязательно

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/list-the-workspaces-private-content.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/list-the-workspaces-private-content)

[Get a signed download link for a build artifact](https://docs.comfy.org/ru/api-reference/builder/get-a-signed-download-link-for-a-build-artifact)[Get a scoped upload URL for private content](https://docs.comfy.org/ru/api-reference/builder/get-a-scoped-upload-url-for-private-content)
