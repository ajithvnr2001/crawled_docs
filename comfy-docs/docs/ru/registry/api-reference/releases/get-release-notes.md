---
url: https://docs.comfy.org/ru/registry/api-reference/releases/get-release-notes/
title: Get release notes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:22.454173+00:00
---

# Get release notes - ComfyUI

> Source: https://docs.comfy.org/ru/registry/api-reference/releases/get-release-notes/

Get release notes

cURL
    
    
    curl --request GET \
      --url https://api.comfy.org/releases
    
    
    import requests
    
    url = "https://api.comfy.org/releases"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://api.comfy.org/releases', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/releases",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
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
    
    	url := "https://api.comfy.org/releases"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.comfy.org/releases")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/releases")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

400

500
    
    
    [
      {
        "attention": "low",
        "content": "<string>",
        "id": 123,
        "project": "comfyui",
        "published_at": "2023-11-07T05:31:56Z",
        "version": "<string>"
      }
    ]
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

Releases

# Get release notes

Копировать страницуКопировать страницу

Fetch release notes from Strapi with caching

Копировать страницуКопировать страницу

GET

/

releases

Попробовать

Get release notes

cURL
    
    
    curl --request GET \
      --url https://api.comfy.org/releases
    
    
    import requests
    
    url = "https://api.comfy.org/releases"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://api.comfy.org/releases', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/releases",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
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
    
    	url := "https://api.comfy.org/releases"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.comfy.org/releases")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/releases")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

400

500
    
    
    [
      {
        "attention": "low",
        "content": "<string>",
        "id": 123,
        "project": "comfyui",
        "published_at": "2023-11-07T05:31:56Z",
        "version": "<string>"
      }
    ]
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Параметры запроса

project

enum<string>

обязательно

The project to get release notes for

Доступные опции: 

`comfyui`, 

`comfyui_frontend`, 

`desktop`, 

`cloud`

current_version

string

The current version to filter release notes

locale

enum<string>

по умолчанию:en

The locale for the release notes

Доступные опции: 

`en`, 

`es`, 

`fr`, 

`ja`, 

`ko`, 

`ru`, 

`zh`

form_factor

string

The platform requesting the release notes

#### Ответ

200

application/json

Release notes retrieved successfully

attention

enum<string>

обязательно

The attention level for this release

Доступные опции: 

`low`, 

`medium`, 

`high`

content

string

обязательно

The content of the release note in markdown format

id

integer

обязательно

Unique identifier for the release note

project

enum<string>

обязательно

The project this release note belongs to

Доступные опции: 

`comfyui`, 

`comfyui_frontend`, 

`desktop`, 

`cloud`

published_at

string<date-time>

обязательно

When the release note was published

version

string

обязательно

The version of the release

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/registry/api-reference/releases/get-release-notes.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/registry/api-reference/releases/get-release-notes)

[Post proxyvidutext2video](https://docs.comfy.org/ru/registry/api-reference/api-nodes/post-proxyvidutext2video)[List the models Comfy Router can run.](https://docs.comfy.org/ru/registry/api-reference/comfy-router/list-the-models-comfy-router-can-run)
