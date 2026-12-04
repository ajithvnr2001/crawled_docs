---
url: https://docs.comfy.org/de/api-reference/deploy/get-a-deployments-captured-comfyui-log/
title: Get a deployment's captured ComfyUI log - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:47.593532+00:00
---

# Get a deployment's captured ComfyUI log - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/deploy/get-a-deployments-captured-comfyui-log/

Get a deployment's captured ComfyUI log

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

503
    
    
    {
      "deploymentId": "<string>",
      "releaseId": "<string>",
      "comfyuiLog": "<string>",
      "capturedAt": "2023-11-07T05:31:56Z"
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
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Get a deployment's captured ComfyUI log

Seite kopierenSeite kopieren

The ComfyUI log tail of one release’s copy, captured at its last health probe and persisted on the copy so it survives the teardown a failed deploy or update triggers. Without releaseId it is the copy the deployment serves; with releaseId it is the newest copy of that release the deployment ran, a stopped, failed or deleted one included, which is how a failed update’s own log is read. Answers 404 for a release the deployment never ran. Empty until a probe has run.

Seite kopierenSeite kopieren

GET

/

v1

/

deployments

/

{id}

/

logs

Ausprobieren

Get a deployment's captured ComfyUI log

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/logs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

503
    
    
    {
      "deploymentId": "<string>",
      "releaseId": "<string>",
      "comfyuiLog": "<string>",
      "capturedAt": "2023-11-07T05:31:56Z"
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
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Autorisierungen

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

erforderlich

A workspace-scoped Cloud JWT.

#### Pfadparameter

id

string

erforderlich

#### Abfrageparameter

releaseId

string

A release the deployment ran, by its id. Absent reads the release the deployment serves.

#### Antwort

200

application/json

OK

A deployment's captured ComfyUI log tail: what the deployed environment printed while starting, which is what explains a failed deploy. The worker's own boot log is captured too but is deliberately not served: it carries only runner/image internals (a directory listing, the interpreter version, the compute provider's volume path), none of which describe the caller's environment.

deploymentId

string

erforderlich

releaseId

string

erforderlich

The release whose copy captured this log.

comfyuiLog

string

erforderlich

Worker ComfyUI log tail; empty until a health probe has run.

capturedAt

string<date-time> | null

When the logs were captured; null until a health probe has run.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/deploy/get-a-deployments-captured-comfyui-log.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/deploy/get-a-deployments-captured-comfyui-log)

[Remove a model file added to a deployment](https://docs.comfy.org/de/api-reference/deploy/remove-a-model-file-added-to-a-deployment)[Read whether a deployment serves, and its last worker sample](https://docs.comfy.org/de/api-reference/deploy/read-whether-a-deployment-serves-and-its-last-worker-sample)
