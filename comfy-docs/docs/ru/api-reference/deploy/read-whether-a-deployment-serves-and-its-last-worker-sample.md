---
url: https://docs.comfy.org/ru/api-reference/deploy/read-whether-a-deployment-serves-and-its-last-worker-sample/
title: Read whether a deployment serves, and its last worker sample - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:03.349946+00:00
---

# Read whether a deployment serves, and its last worker sample - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/deploy/read-whether-a-deployment-serves-and-its-last-worker-sample/

Read whether a deployment serves, and its last worker sample

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/status \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/status"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/status', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/status",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/status"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments/{id}/status")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/status")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

404

503
    
    
    {
      "enabled": false
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Read whether a deployment serves, and its last worker sample

Копировать страницуКопировать страницу

Beta. For the workspace’s own Metrics tab: the state of the copy the deployment serves, the release version it runs, the most workers its compute config allows and the last stored worker sample. Reads stored state only; it sends no request to a GPU provider or to a metrics store. Never cached: the response says `Cache-Control: private, no-store`.

Refuses an API key with 401, so only a signed-in workspace member reads it. Another workspace’s deployment, a running copy’s own id and an id that does not exist all answer 404.

Can be switched off per workspace (the same switch turns off the deployment metrics route). Switched off, this is still a 200 with enabled false and no other field. The switch is read before the API key refusal and the ownership check, so a valid API key and any id also get that 200.

Копировать страницуКопировать страницу

GET

/

v1

/

deployments

/

{id}

/

status

Попробовать

Read whether a deployment serves, and its last worker sample

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/status \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/status"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/status', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/status",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/status"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments/{id}/status")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/status")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

404

503
    
    
    {
      "enabled": false
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Авторизации

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT.

#### Параметры пути

id

string

обязательно

#### Ответ

200

application/json

OK

  * Option 1

  * Option 2




The status of a deployment, as one of two bodies told apart by enabled: the whole status when it is true, and enabled false alone when the workspace's kill switch is on.

enabled

enum<boolean>

обязательно

Доступные опции: 

`false`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/deploy/read-whether-a-deployment-serves-and-its-last-worker-sample.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/deploy/read-whether-a-deployment-serves-and-its-last-worker-sample)

[Get a deployment's captured ComfyUI log](https://docs.comfy.org/ru/api-reference/deploy/get-a-deployments-captured-comfyui-log)[Read a deployment's named metrics over a window](https://docs.comfy.org/ru/api-reference/deploy/read-a-deployments-named-metrics-over-a-window)
