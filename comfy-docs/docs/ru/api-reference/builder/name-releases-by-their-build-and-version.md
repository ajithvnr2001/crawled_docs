---
url: https://docs.comfy.org/ru/api-reference/builder/name-releases-by-their-build-and-version/
title: Name releases by their build and version - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:01.716421+00:00
---

# Name releases by their build and version - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/name-releases-by-their-build-and-version/

Name releases by their build and version

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/release-labels \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/release-labels"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/release-labels', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/release-labels",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/release-labels"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/release-labels")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/release-labels")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400
    
    
    {
      "labels": [
        {
          "releaseId": "<string>",
          "buildId": "<string>",
          "buildName": "<string>",
          "version": 123
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Name releases by their build and version

Копировать страницуКопировать страницу

For each given release of the caller’s workspace, its version and the name of the build it was cut from, and nothing else. Any member of the workspace may ask, on every tier: listBuilds shows a member who is not on the enterprise tier only the builds they made, so this is how Cloud’s editor names a deployment another member’s build runs without showing the build itself. An id that is not one of the workspace’s releases, or whose release or build is deleted, is left out of the answer rather than refused, so another workspace’s ids read the same as ids that never existed.

Копировать страницуКопировать страницу

GET

/

v1

/

release-labels

Попробовать

Name releases by their build and version

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/release-labels \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/release-labels"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/release-labels', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/release-labels",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/release-labels"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/release-labels")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/release-labels")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400
    
    
    {
      "labels": [
        {
          "releaseId": "<string>",
          "buildId": "<string>",
          "buildName": "<string>",
          "version": 123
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

#### Параметры запроса

id

string[]

обязательно

A release id; repeat it for more (?id=a&id=b), up to 100.

Required array length: `1 - 100` elements

#### Ответ

200

application/json

OK

labels

object[]

обязательно

One entry per known release asked for, in no set order.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/name-releases-by-their-build-and-version.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/name-releases-by-their-build-and-version)

[Cut and build a release](https://docs.comfy.org/ru/api-reference/builder/cut-and-build-a-release)[Check a release's status](https://docs.comfy.org/ru/api-reference/builder/check-a-releases-status)
