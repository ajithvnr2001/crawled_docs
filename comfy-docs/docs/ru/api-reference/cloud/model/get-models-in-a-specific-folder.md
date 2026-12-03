---
url: https://docs.comfy.org/ru/api-reference/cloud/model/get-models-in-a-specific-folder/
title: Get models in a specific folder - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:18.763492+00:00
---

# Get models in a specific folder - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/cloud/model/get-models-in-a-specific-folder/

Get models in a specific folder

cURL
    
    
    curl --request GET \
      --url https://cloud.comfy.org/api/experiment/models/{folder}
    
    
    import requests
    
    url = "https://cloud.comfy.org/api/experiment/models/{folder}"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://cloud.comfy.org/api/experiment/models/{folder}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models/{folder}",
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
    
    	url := "https://cloud.comfy.org/api/experiment/models/{folder}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models/{folder}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://cloud.comfy.org/api/experiment/models/{folder}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

404

500
    
    
    [
      {
        "name": "model.safetensors",
        "pathIndex": 0
      }
    ]
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }

model

# Get models in a specific folder

Копировать страницуКопировать страницу

Returns a list of models available in the specified folder. This is an experimental endpoint that provides enhanced model information.

Копировать страницуКопировать страницу

GET

/

api

/

experiment

/

models

/

{folder}

Попробовать

Get models in a specific folder

cURL
    
    
    curl --request GET \
      --url https://cloud.comfy.org/api/experiment/models/{folder}
    
    
    import requests
    
    url = "https://cloud.comfy.org/api/experiment/models/{folder}"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://cloud.comfy.org/api/experiment/models/{folder}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models/{folder}",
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
    
    	url := "https://cloud.comfy.org/api/experiment/models/{folder}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models/{folder}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://cloud.comfy.org/api/experiment/models/{folder}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

404

500
    
    
    [
      {
        "name": "model.safetensors",
        "pathIndex": 0
      }
    ]
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }
    
    
    {
      "code": "<string>",
      "message": "<string>"
    }

#### Параметры пути

folder

string

обязательно

The folder name to list models from

Пример:

`"checkpoints"`

#### Ответ

200

application/json

Success - List of models in the folder

name

string

обязательно

The filename of the model

Пример:

`"model.safetensors"`

pathIndex

integer

обязательно

Index of the path where this model is located

Пример:

`0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/cloud/model/get-models-in-a-specific-folder.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/cloud/model/get-models-in-a-specific-folder)

[Get available model folders](https://docs.comfy.org/ru/api-reference/cloud/model/get-available-model-folders)[Get model preview image](https://docs.comfy.org/ru/api-reference/cloud/model/get-model-preview-image)
