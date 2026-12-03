---
url: https://docs.comfy.org/ru/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint/
title: Get a specific subgraph blueprint - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:20.057988+00:00
---

# Get a specific subgraph blueprint - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint/

Get a specific subgraph blueprint

cURL
    
    
    curl --request GET \
      --url https://cloud.comfy.org/api/global_subgraphs/{id}
    
    
    import requests
    
    url = "https://cloud.comfy.org/api/global_subgraphs/{id}"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://cloud.comfy.org/api/global_subgraphs/{id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://cloud.comfy.org/api/global_subgraphs/{id}",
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
    
    	url := "https://cloud.comfy.org/api/global_subgraphs/{id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/global_subgraphs/{id}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://cloud.comfy.org/api/global_subgraphs/{id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

404

500
    
    
    {
      "source": "<string>",
      "name": "<string>",
      "info": {
        "node_pack": "<string>"
      },
      "data": "<string>"
    }
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }

workflow

# Get a specific subgraph blueprint

Копировать страницуКопировать страницу

Returns the full data for a specific subgraph blueprint by ID

Копировать страницуКопировать страницу

GET

/

api

/

global_subgraphs

/

{id}

Попробовать

Get a specific subgraph blueprint

cURL
    
    
    curl --request GET \
      --url https://cloud.comfy.org/api/global_subgraphs/{id}
    
    
    import requests
    
    url = "https://cloud.comfy.org/api/global_subgraphs/{id}"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://cloud.comfy.org/api/global_subgraphs/{id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://cloud.comfy.org/api/global_subgraphs/{id}",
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
    
    	url := "https://cloud.comfy.org/api/global_subgraphs/{id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/global_subgraphs/{id}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://cloud.comfy.org/api/global_subgraphs/{id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

404

500
    
    
    {
      "source": "<string>",
      "name": "<string>",
      "info": {
        "node_pack": "<string>"
      },
      "data": "<string>"
    }
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }

#### Параметры пути

id

string

обязательно

The unique identifier of the subgraph blueprint

#### Ответ

200

application/json

Success - Full subgraph data

Full data for a global subgraph blueprint

source

string

обязательно

Source type of the subgraph - "templates" for workflow templates or "custom_node" for custom node subgraphs

name

string

обязательно

Display name of the subgraph blueprint

info

object

обязательно

Additional information about the subgraph

Show child attributes

data

string

обязательно

The full subgraph JSON data as a string

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint)

[Get available subgraph blueprints](https://docs.comfy.org/ru/api-reference/cloud/workflow/get-available-subgraph-blueprints)[Get all node information](https://docs.comfy.org/ru/api-reference/cloud/node/get-all-node-information)
