---
url: https://docs.comfy.org/de/api-reference/router/comfy-router/find-where-a-finished-requests-result-can-be-fetched-now/
title: Find where a finished request's result can be fetched now. - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:56.337953+00:00
---

# Find where a finished request's result can be fetched now. - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/router/comfy-router/find-where-a-finished-requests-result-can-be-fetched-now/

Find where a finished request's result can be fetched now.

cURL
    
    
    curl --request GET \
      --url https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery",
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
    
    	url := "https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

429

503

default
    
    
    {
      "request_id": "6f1a1a6e-6a53-4a5f-9d3a-2b3b0a1f9c21",
      "status": "IN_QUEUE",
      "status_url": "https://api.comfy.org/v2/models/bfl/flux-2-pro/requests/b3f1c2d4-5e6f-4a7b-8c9d-0e1f2a3b4c5d/status",
      "recovery": "in_progress",
      "error_type": "invalid_input",
      "result": {
        "url": "https://api.comfy.org/v2/models/bfl/flux-2-pro/requests/b3f1c2d4-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
        "expires_at": "2023-11-07T05:31:56Z"
      },
      "assets": [
        {
          "asset_id": "a1b2c3d4-e5f6-4789-a0b1-c2d3e4f5a6b7",
          "output_index": 0,
          "content_url": "https://cloud.comfy.org/api/assets/a1b2c3d4-e5f6-4789-a0b1-c2d3e4f5a6b7/content"
        }
      ]
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }

Comfy Router

# Find where a finished request's result can be fetched now.

Seite kopierenSeite kopieren

Tells you whether the result of a request you already submitted can still be fetched, and where. It only reads: it never runs the model again, never charges you and never restarts anything. `recovery` is the answer, `result` points at the stored result while it can be collected, and `assets` lists the outputs that were saved to your workspace, which stay available after the stored result is gone.

Seite kopierenSeite kopieren

GET

/

v2

/

models

/

{provider}

/

{model}

/

requests

/

{request_id}

/

recovery

Ausprobieren

Find where a finished request's result can be fetched now.

cURL
    
    
    curl --request GET \
      --url https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery",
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
    
    	url := "https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/v2/models/{provider}/{model}/requests/{request_id}/recovery")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

429

503

default
    
    
    {
      "request_id": "6f1a1a6e-6a53-4a5f-9d3a-2b3b0a1f9c21",
      "status": "IN_QUEUE",
      "status_url": "https://api.comfy.org/v2/models/bfl/flux-2-pro/requests/b3f1c2d4-5e6f-4a7b-8c9d-0e1f2a3b4c5d/status",
      "recovery": "in_progress",
      "error_type": "invalid_input",
      "result": {
        "url": "https://api.comfy.org/v2/models/bfl/flux-2-pro/requests/b3f1c2d4-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
        "expires_at": "2023-11-07T05:31:56Z"
      },
      "assets": [
        {
          "asset_id": "a1b2c3d4-e5f6-4789-a0b1-c2d3e4f5a6b7",
          "output_index": 0,
          "content_url": "https://cloud.comfy.org/api/assets/a1b2c3d4-e5f6-4789-a0b1-c2d3e4f5a6b7/content"
        }
      ]
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }
    
    
    {
      "detail": "<string>",
      "error_type": "invalid_input",
      "upstream_detail": "<string>",
      "refusal_subject": "<string>",
      "refusal_category": "<string>",
      "budget": {
        "scope_kind": "<string>",
        "resets_at": "2023-11-07T05:31:56Z",
        "set_by": "<string>",
        "id": "<string>",
        "scope_id": "<string>",
        "mode": "<string>",
        "limit_micro_usd": 123,
        "spent_micro_usd": 123,
        "limit_credits": 123,
        "spent_credits": 123
      },
      "blocking_budgets": [
        {
          "scope_kind": "<string>",
          "resets_at": "2023-11-07T05:31:56Z",
          "set_by": "<string>",
          "id": "<string>",
          "scope_id": "<string>",
          "mode": "<string>",
          "limit_micro_usd": 123,
          "spent_micro_usd": 123,
          "limit_credits": 123,
          "spent_credits": 123
        }
      ],
      "denied_reason": "<string>",
      "billed_workspace": {
        "type": "<string>",
        "id": "<string>",
        "rail": "<string>"
      },
      "credential_kind": "<string>"
    }

#### Autorisierungen

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

erforderlich

Bearer token authentication. Normally a Firebase or Cloud JWT. A 'comfyui-' prefixed API key is also accepted in this header: the prefix classifies the value as an API key and it is validated exactly as if it had been sent in X-API-Key.

#### Pfadparameter

provider

string

erforderlich

Lowercase provider segment of the canonical `{provider}/{model}` model ID - the partner whose model is being run. Lowercase `provider` segment of the canonical `{provider}/{model}` model ID - the partner whose model is being addressed. The invocation route's `provider` path parameter and a catalog entry's `provider` field both reference this one schema, which is what keeps the listed IDs and the accepted IDs from drifting apart.

Maximum string length: `64`

Pattern: `^[a-z0-9]+([._-][a-z0-9]+)*$`

Beispiel:

`"bfl"`

model

string

erforderlich

Lowercase model segment of the canonical `{provider}/{model}` model ID - the model to run within that provider. Lowercase `model` segment of the canonical `{provider}/{model}` model ID - the model to run within that provider. Shared by the invocation route's `model` path parameter and a catalog entry's `model` field, for the same no-drift reason as `RouterProviderSegment`.

Maximum string length: `128`

Pattern: `^[a-z0-9]+([._-][a-z0-9]+)*$`

Beispiel:

`"flux-2-pro"`

request_id

string<uuid>

erforderlich

The queued request to address - the `request_id` the submission returned in its body. It is not the submission's `X-Comfy-Request-Id`: that header carries the id of one HTTP call and addresses nothing, as the `RouterQueueRequestId` schema spells out. Identifier of one queued Router request - the handle a caller polls, cancels and collects a result by.

Maximum string length: `36`

Pattern: `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`

Beispiel:

`"6f1a1a6e-6a53-4a5f-9d3a-2b3b0a1f9c21"`

#### Antwort

200

application/json

OK - what can be recovered for the request now. A request that failed or was cancelled is also a `200`: the read worked, and `error_type` says how the request ended.

What can be recovered for one submitted request now, and where.

request_id

string<uuid>

erforderlich

Identifier of one queued Router request - the handle a caller polls, cancels and collects a result by.

Maximum string length: `36`

Pattern: `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`

Beispiel:

`"6f1a1a6e-6a53-4a5f-9d3a-2b3b0a1f9c21"`

status

enum<string>

erforderlich

The state of a queued Router request. It has exactly three values, and unlike `RouterErrorType` this one is a closed `enum`, because the two schemas are closed in opposite directions on purpose. `RouterErrorType` classifies failures and its set is expected to grow, so a generated client that hard-rejected an unrecognised bucket would fail hardest exactly when something had already gone wrong. This one is a lifecycle, and a lifecycle with a fourth state added later is a breaking change to every polling loop written against it whether it is declared as an enum or not - so it is declared as one, and the constraint is stated where a client can see it.

Verfügbare Optionen: 

`IN_QUEUE`, 

`IN_PROGRESS`, 

`COMPLETED`

Beispiel:

`"IN_QUEUE"`

status_url

string

erforderlich

The request's status URL, the same one its submission returned.

Beispiel:

`"https://api.comfy.org/v2/models/bfl/flux-2-pro/requests/b3f1c2d4-5e6f-4a7b-8c9d-0e1f2a3b4c5d/status"`

recovery

enum<string>

erforderlich

What can be recovered for the request now. `in_progress` \- it has not finished; keep polling its status. `available` \- fetch it from `result`, `assets` or both. `awaiting_late_result` \- the request ran out of time less than 24 hours ago, no late result has arrived yet and the provider may still deliver, so check again later; submitting the request again can be charged a second time. `failed` \- it ended without a result to fetch, and `error_type` says why; a late result that arrived but can no longer be fetched also reads `failed`. In rare cases a request that was charged receives its result shortly after it ended, and then reads `available`. If the request may have been charged, check again before submitting it again: a new submission can be charged a second time. `expired` \- it succeeded, but its result is no longer held and no output was saved.

Verfügbare Optionen: 

`in_progress`, 

`available`, 

`awaiting_late_result`, 

`failed`, 

`expired`

error_type

string

Present only on a `COMPLETED` request that did not succeed, with the same meaning as on the status read. It can be present beside `recovery: available`: a request cancelled after the provider had already run and charged for it keeps its result.

Beispiel:

`"invalid_input"`

result

object

Where the stored result can be collected. Present only while the collect can serve it. The stored file itself is not checked here: if it is missing, the collect answers `410` with `error_type: result_expired`.

Show child attributes

assets

object[]

The outputs of this request that were saved to your workspace, in output order. Absent when none was. They stay available after the stored result is gone.

Show child attributes

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/router/comfy-router/find-where-a-finished-requests-result-can-be-fetched-now.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/router/comfy-router/find-where-a-finished-requests-result-can-be-fetched-now)

[Ask for one submitted request to be cancelled.](https://docs.comfy.org/de/api-reference/router/comfy-router/ask-for-one-submitted-request-to-be-cancelled)[Read the queue state of one submitted request.](https://docs.comfy.org/de/api-reference/router/comfy-router/read-the-queue-state-of-one-submitted-request)
