---
url: https://docs.comfy.org/de/api-reference/deploy/remove-a-model-file-added-to-a-deployment/
title: Remove a model file added to a deployment - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:48.615967+00:00
---

# Remove a model file added to a deployment - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/deploy/remove-a-model-file-added-to-a-deployment/

Remove a model file added to a deployment

cURL
    
    
    curl --request DELETE \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.delete(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'DELETE', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "DELETE",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}"
    
    	req, _ := http.NewRequest("DELETE", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.delete("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Delete.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

202

401

403

404

409

503
    
    
    {
      "id": "<string>",
      "type": "<string>",
      "filename": "<string>",
      "status": "adding",
      "sizeBytes": 123,
      "failure": "<string>"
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

# Remove a model file added to a deployment

Seite kopierenSeite kopieren

Sets the entry removing and answers 202 with it; the file is then deleted from the deployment's disk and the entry leaves the list. Where the release the deployment serves has its own file at the same folder and name, only the entry is dropped and the release's file stays. 404 for an id the deployment has no entry for, and 409 DEPLOYMENT_BUSY while the deployment is neither running nor stopped. Every surface asks before removing with one wording: "Remove <file>? It is deleted from this deployment's disk, and jobs that name it will fail. A job already running may still finish, and a worker that already loaded it may keep using it for a few minutes." Where the release keeps its own file at that folder and name, the file is not deleted and jobs that name it keep working. 

Seite kopierenSeite kopieren

DELETE

/

v1

/

deployments

/

{id}

/

models

/

{modelId}

Ausprobieren

Remove a model file added to a deployment

cURL
    
    
    curl --request DELETE \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.delete(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'DELETE', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "DELETE",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}"
    
    	req, _ := http.NewRequest("DELETE", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.delete("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models/{modelId}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Delete.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

202

401

403

404

409

503
    
    
    {
      "id": "<string>",
      "type": "<string>",
      "filename": "<string>",
      "status": "adding",
      "sizeBytes": 123,
      "failure": "<string>"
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

modelId

string

erforderlich

The id of an entry in the deployment's added models.

#### Antwort

202

application/json

Accepted; the entry reads removing. Remove ? It is deleted from this deployment's disk, and jobs that name it will fail. A job already running may still finish, and a worker that already loaded it may keep using it for a few minutes. Where the release keeps its own file at that folder and name, only the entry is dropped and jobs that name the file keep working.

id

string

erforderlich

type

string

erforderlich

The model folder the file is in.

filename

string

erforderlich

status

enum<string>

erforderlich

adding until the deployment's workers can use the file, ready once they can, failed where it could not be added, and removing once a removal was asked.

Verfügbare Optionen: 

`adding`, 

`ready`, 

`failed`, 

`removing`

sizeBytes

integer<int64>

erforderlich

The file's size as its upload declared it.

failure

string

Why a failed file was not added, for the log; absent otherwise. Not for display: a surface says " was not added to this deployment. Remove it and add it again."

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/deploy/remove-a-model-file-added-to-a-deployment.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/deploy/remove-a-model-file-added-to-a-deployment)

[Add a model file to a deployment](https://docs.comfy.org/de/api-reference/deploy/add-a-model-file-to-a-deployment)[Get a deployment's captured ComfyUI log](https://docs.comfy.org/de/api-reference/deploy/get-a-deployments-captured-comfyui-log)
