---
url: https://docs.comfy.org/de/api-reference/deploy/add-a-model-file-to-a-deployment/
title: Add a model file to a deployment - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:47.462721+00:00
---

# Add a model file to a deployment - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/deploy/add-a-model-file-to-a-deployment/

Add a model file to a deployment

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/models \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "blobId": "<string>",
      "type": "<string>",
      "filename": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models"
    
    payload = {
        "blobId": "<string>",
        "type": "<string>",
        "filename": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({blobId: '<string>', type: '<string>', filename: '<string>'})
    };
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/models', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'blobId' => '<string>',
        'type' => '<string>',
        'filename' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models"
    
    	payload := strings.NewReader("{\n  \"blobId\": \"<string>\",\n  \"type\": \"<string>\",\n  \"filename\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"blobId\": \"<string>\",\n  \"type\": \"<string>\",\n  \"filename\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"blobId\": \"<string>\",\n  \"type\": \"<string>\",\n  \"filename\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

202

400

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
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Add a model file to a deployment

Seite kopierenSeite kopieren

Adds a model file the workspace uploaded (an upload of kind model) to the deployment, with no new release, and answers 202 with its entry. The entry reads adding until the deployment’s workers can use the file, then ready, or failed. On a stopped deployment it reads ready once the upload is whole and matches its declared size and sha256, and the next start places the file. An upload sent in pieces may be added before its pieces land. 404 UPLOAD_NOT_FOUND is an upload that is not the deployment’s workspace’s, is not a model, is gone, or was sent in one piece whose file is not there at its declared size. Each 409 names why: MODEL_POLICY where the release’s model policy is an allow list or blocks the file’s name, MODEL_NAME_TAKEN where the release or the deployment already has a file at that folder and name, DEPLOYMENT_BUSY while the deployment is neither running nor stopped, MODEL_STORAGE_EXCEEDED where the release’s models and the added files would need more storage than the deployment can be given, MODEL_LIST_TOO_LARGE where the deployment’s model list would be longer than its workers can be given, and VOLUME_SHARED where the deployment’s disk is mounted by another deployment. 503 SERVICE_UNAVAILABLE is also where another deployment of the same build’s storage could not be read and none plainly mounts this deployment’s disk; the same add may succeed if retried. A refusal adds nothing. The same add again (the same upload, folder and name) while its entry still reads adding is not MODEL_NAME_TAKEN: it starts that entry’s work again and answers 202 with it, so a client may retry an add whose answer it did not get. An add that fails after writing its entry leaves it adding; the same add again starts it, or removing the entry frees the name.

Seite kopierenSeite kopieren

POST

/

v1

/

deployments

/

{id}

/

models

Ausprobieren

Add a model file to a deployment

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/models \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "blobId": "<string>",
      "type": "<string>",
      "filename": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models"
    
    payload = {
        "blobId": "<string>",
        "type": "<string>",
        "filename": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({blobId: '<string>', type: '<string>', filename: '<string>'})
    };
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/models', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'blobId' => '<string>',
        'type' => '<string>',
        'filename' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/models"
    
    	payload := strings.NewReader("{\n  \"blobId\": \"<string>\",\n  \"type\": \"<string>\",\n  \"filename\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"blobId\": \"<string>\",\n  \"type\": \"<string>\",\n  \"filename\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/models")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"blobId\": \"<string>\",\n  \"type\": \"<string>\",\n  \"filename\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

202

400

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

#### Body

application/json

blobId

string

erforderlich

The id of the workspace's upload holding the file.

type

string

erforderlich

The model folder the file goes in, such as loras or checkpoints.

filename

string

The file's name in that folder; the upload's own name where absent.

#### Antwort

202

application/json

Accepted; the entry reads adding.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/deploy/add-a-model-file-to-a-deployment.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/deploy/add-a-model-file-to-a-deployment)

[List the model files added to a deployment](https://docs.comfy.org/de/api-reference/deploy/list-the-model-files-added-to-a-deployment)[Remove a model file added to a deployment](https://docs.comfy.org/de/api-reference/deploy/remove-a-model-file-added-to-a-deployment)
