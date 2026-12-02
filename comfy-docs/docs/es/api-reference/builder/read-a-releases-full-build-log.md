---
url: https://docs.comfy.org/es/api-reference/builder/read-a-releases-full-build-log/
title: Read a release's full build log - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:06:50.835818+00:00
---

# Read a release's full build log - ComfyUI

> Source: https://docs.comfy.org/es/api-reference/builder/read-a-releases-full-build-log/

Read a release's full build log

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/logs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/logs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/logs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/logs",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/logs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/logs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/logs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "releaseId": "<string>",
      "log": "<string>",
      "truncated": true,
      "os": "linux",
      "gpu": "nvidia"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Read a release's full build log

Copiar páginaCopiar página

Returns the full captured build log for one target of a release: the complete transcript from inside the sandbox (source fetch, uv install resolution, ComfyUI boot), served inline for troubleshooting. Defaults to the failed target when the build failed, else the first target; os and gpu select a specific target. Empty log until a build has been captured.

Copiar páginaCopiar página

GET

/

v1

/

releases

/

{id}

/

logs

Pruébalo

Read a release's full build log

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/releases/{id}/logs \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/releases/{id}/logs"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/releases/{id}/logs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/releases/{id}/logs",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/releases/{id}/logs"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/releases/{id}/logs")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/releases/{id}/logs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404
    
    
    {
      "releaseId": "<string>",
      "log": "<string>",
      "truncated": true,
      "os": "linux",
      "gpu": "nvidia"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Autorizaciones

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

requerido

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Parámetros de ruta

id

string

requerido

#### Parámetros de consulta

os

enum<string>

Opciones disponibles: 

`linux`, 

`windows`, 

`mac`

gpu

enum<string>

Opciones disponibles: 

`nvidia`, 

`amd`, 

`cpu`, 

`mps`

#### Respuesta

200

application/json

OK

releaseId

string

requerido

log

string

requerido

The full captured build log for the target; empty if none was captured yet.

truncated

boolean

requerido

True when the stored log was capped (head and tail kept, middle dropped).

os

enum<string>

The target OS of the served log; absent when no target has been built yet.

Opciones disponibles: 

`linux`, 

`windows`, 

`mac`

gpu

enum<string>

The target GPU of the served log; absent when no target has been built yet.

Opciones disponibles: 

`nvidia`, 

`amd`, 

`cpu`, 

`mps`

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/api-reference/builder/read-a-releases-full-build-log.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/api-reference/builder/read-a-releases-full-build-log)

[List a release's models, custom nodes, pip dependencies, ComfyUI commit and runtime policies](https://docs.comfy.org/es/api-reference/builder/list-a-releases-models-custom-nodes-pip-dependencies-comfyui-commit-and-runtime-policies)[Read a release's node catalog (object_info) for one built target](https://docs.comfy.org/es/api-reference/builder/read-a-releases-node-catalog-object_info-for-one-built-target)
