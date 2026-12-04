---
url: https://docs.comfy.org/ru/api-reference/builder/build-an-additional-target-for-a-cut-release/
title: Build an additional target for a cut release - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:59.254838+00:00
---

# Build an additional target for a cut release - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/build-an-additional-target-for-a-cut-release/

Build an additional target for a cut release

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
      "target": {}
    }'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts"
    
    payload = { "target": {} }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({target: {}})
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'target' => [
            
        ]
      ]),
      CURLOPT_HTTPHEADER => [
        "Authorization: Bearer <token>",
        "Content-Type: application/json"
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
    	"strings"
    	"net/http"
    	"io"
    )
    
    func main() {
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts"
    
    	payload := strings.NewReader("{\n  \"target\": {}\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"target\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"target\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

202

400

402

404

409
    
    
    {
      "artifactId": "<string>",
      "status": "queued",
      "statusUrl": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>",
      "invalid": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "reason": "no_credit_balance",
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

# Build an additional target for a cut release

Копировать страницуКопировать страницу

Builds one more target (e.g. linux/amd) for a release that is already cut, reusing the same frozen manifest, so it is the same environment on different hardware. A deleted release takes no more targets and answers 404, the same as a release the workspace does not have. A release whose ComfyUI pin is older than the minimum `/v1/base-images` serves answers 400 `INVALID_DEFINITION`, with `invalid` naming that minimum, for any target that would start a build (new, failed, queued or building), since such a build fails its test step; a target already built still answers 409.

Копировать страницуКопировать страницу

POST

/

v1

/

releases

/

{id}

/

artifacts

Попробовать

Build an additional target for a cut release

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
      "target": {}
    }'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts"
    
    payload = { "target": {} }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({target: {}})
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'target' => [
            
        ]
      ]),
      CURLOPT_HTTPHEADER => [
        "Authorization: Bearer <token>",
        "Content-Type: application/json"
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
    	"strings"
    	"net/http"
    	"io"
    )
    
    func main() {
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts"
    
    	payload := strings.NewReader("{\n  \"target\": {}\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"target\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/artifacts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"target\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

202

400

402

404

409
    
    
    {
      "artifactId": "<string>",
      "status": "queued",
      "statusUrl": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>",
      "invalid": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ]
    }
    
    
    {
      "error": "<string>",
      "reason": "no_credit_balance",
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

#### Тело

application/json

target

object

обязательно

Show child attributes

#### Ответ

202

application/json

Accepted; poll statusUrl.

artifactId

string

обязательно

status

enum<string>

обязательно

Closed enum for a release's build lifecycle: queued (nothing started), building (a target is in flight), stopping (a target is stopping), stopped (all targets are terminal and some stopped), complete (all targets are terminal and none stopped). It says only whether the build is DONE, not whether it succeeded or is deployable. A complete release may have built all, some, or none of its targets; see artifactCounts and deployable. Adding or retrying a target reopens it to building.

Доступные опции: 

`queued`, 

`building`, 

`complete`, 

`stopping`, 

`stopped`

statusUrl

string

обязательно

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/build-an-additional-target-for-a-cut-release.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/build-an-additional-target-for-a-cut-release)

[Read the custom node packs a release built without, for one built target](https://docs.comfy.org/ru/api-reference/builder/read-the-custom-node-packs-a-release-built-without-for-one-built-target)[Get a signed download link for a build artifact](https://docs.comfy.org/ru/api-reference/builder/get-a-signed-download-link-for-a-build-artifact)
