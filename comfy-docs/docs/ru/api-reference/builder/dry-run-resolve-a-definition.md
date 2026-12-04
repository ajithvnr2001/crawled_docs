---
url: https://docs.comfy.org/ru/api-reference/builder/dry-run-resolve-a-definition/
title: Dry-run resolve a definition - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:00.398752+00:00
---

# Dry-run resolve a definition - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/dry-run-resolve-a-definition/

Dry-run resolve a definition

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/builds/{id}/validate \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
      "workflow": {}
    }'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/builds/{id}/validate"
    
    payload = { "workflow": {} }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({workflow: {}})
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/builds/{id}/validate', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/builds/{id}/validate",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'workflow' => [
            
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
    
    	url := "https://platformapi.comfy.org/builder/v1/builds/{id}/validate"
    
    	payload := strings.NewReader("{\n  \"workflow\": {}\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/builds/{id}/validate")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"workflow\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/builds/{id}/validate")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"workflow\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

404
    
    
    {
      "ok": true,
      "resolved": {},
      "warnings": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ],
      "workflowCoverage": {
        "format": "<string>",
        "complete": true,
        "covered": 123,
        "missing": [
          {
            "packId": "<string>",
            "classes": [
              "<string>"
            ],
            "name": "<string>",
            "repository": "<string>",
            "latestVersion": "<string>"
          }
        ],
        "unverified": [
          {
            "classType": "<string>",
            "reason": "unknownClass",
            "packId": "<string>"
          }
        ]
      }
    }
    
    
    {
      "error": "<string>",
      "invalid": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ],
      "workflowCoverage": {
        "format": "<string>",
        "complete": true,
        "covered": 123,
        "missing": [
          {
            "packId": "<string>",
            "classes": [
              "<string>"
            ],
            "name": "<string>",
            "repository": "<string>",
            "latestVersion": "<string>"
          }
        ],
        "unverified": [
          {
            "classType": "<string>",
            "reason": "unknownClass",
            "packId": "<string>"
          }
        ]
      },
      "warnings": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ],
      "resolved": {}
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Dry-run resolve a definition

Копировать страницуКопировать страницу

Resolves the current definition and reports any problems without cutting a release, so the editor catches mistakes before a real build. The lookups outside the definition run side by side and answer within about two seconds; a lookup the budget stops early reports only what it reached, and a release cut re-runs its own. A refusal carries its warnings and the definition as saved too.

The body is optional. Without one, or without a `workflow` in it, the answer is exactly the check above. With a workflow, the answer also carries `workflowCoverage`: which of the workflow’s custom node classes the saved definition installs, lacks, or leaves undecided, read the way POST /v1/workflows/validate reads it. A workflow that is not one is a 400 with `error` INVALID_WORKFLOW (or WORKFLOW_TOO_LARGE) and the reason at field `workflow`, before any other check runs.

Копировать страницуКопировать страницу

POST

/

v1

/

builds

/

{id}

/

validate

Попробовать

Dry-run resolve a definition

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/builds/{id}/validate \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
      "workflow": {}
    }'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/builds/{id}/validate"
    
    payload = { "workflow": {} }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({workflow: {}})
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/builds/{id}/validate', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/builds/{id}/validate",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'workflow' => [
            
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
    
    	url := "https://platformapi.comfy.org/builder/v1/builds/{id}/validate"
    
    	payload := strings.NewReader("{\n  \"workflow\": {}\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/builds/{id}/validate")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"workflow\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/builds/{id}/validate")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"workflow\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

404
    
    
    {
      "ok": true,
      "resolved": {},
      "warnings": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ],
      "workflowCoverage": {
        "format": "<string>",
        "complete": true,
        "covered": 123,
        "missing": [
          {
            "packId": "<string>",
            "classes": [
              "<string>"
            ],
            "name": "<string>",
            "repository": "<string>",
            "latestVersion": "<string>"
          }
        ],
        "unverified": [
          {
            "classType": "<string>",
            "reason": "unknownClass",
            "packId": "<string>"
          }
        ]
      }
    }
    
    
    {
      "error": "<string>",
      "invalid": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ],
      "workflowCoverage": {
        "format": "<string>",
        "complete": true,
        "covered": 123,
        "missing": [
          {
            "packId": "<string>",
            "classes": [
              "<string>"
            ],
            "name": "<string>",
            "repository": "<string>",
            "latestVersion": "<string>"
          }
        ],
        "unverified": [
          {
            "classType": "<string>",
            "reason": "unknownClass",
            "packId": "<string>"
          }
        ]
      },
      "warnings": [
        {
          "field": "<string>",
          "reason": "<string>"
        }
      ],
      "resolved": {}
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

The optional body of POST /v1/builds/{id}/validate.

workflow

object

A ComfyUI workflow, in either export dialect. The API format is a flat object of node id to node, each carrying `class_type` and its values under `inputs`. The UI format carries a `nodes` array with positional `widgets_values` alongside a `links` array, which is what identifies it, and may hold reusable groups under `definitions.subgraphs` that are expanded when read.

Read rather than validated field by field: the node classes and model filenames are taken out, and everything else is ignored. A payload that matches neither dialect is a 400.

#### Ответ

200

application/json

Resolvable

ok

boolean

обязательно

resolved

object

The resolved definition when ok is true.

warnings

object[]

Non-blocking, best-effort advisories: a git ref or repository that could not be resolved against its remote, a model link a deployment could not download at `models[<n>].sourceUri`, a declared sha256 its link's host contradicts at `models[<n>].sha256`, or a custom node that installs a pack known not to work fully on a deployment at `customNodes[<n>]`. Never affects ok, and none blocks a submit. A cut checks the models again and can still refuse a new release with 400 INVALID_DEFINITION, for example where a declared sha256 differs from the one its link's host states.

Show child attributes

workflowCoverage

object

Which of a workflow's custom node classes a definition installs. Every such class is counted in `covered`, listed under one pack in `missing`, or listed in `unverified`, exactly once.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/dry-run-resolve-a-definition.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/dry-run-resolve-a-definition)

[Edit a build's definition](https://docs.comfy.org/ru/api-reference/builder/edit-a-builds-definition)[List a build's releases](https://docs.comfy.org/ru/api-reference/builder/list-a-builds-releases)
