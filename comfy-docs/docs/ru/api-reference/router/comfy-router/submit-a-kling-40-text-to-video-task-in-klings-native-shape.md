---
url: https://docs.comfy.org/ru/api-reference/router/comfy-router/submit-a-kling-40-text-to-video-task-in-klings-native-shape/
title: Submit a Kling 4.0 text-to-video task in Kling's native shape. - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:10.695216+00:00
---

# Submit a Kling 4.0 text-to-video task in Kling's native shape. - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/router/comfy-router/submit-a-kling-40-text-to-video-task-in-klings-native-shape/

Submit a Kling 4.0 text-to-video task in Kling's native shape.

cURL
    
    
    curl --request POST \
      --url https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0 \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "prompt": "A neon-lit alley in the rain, slow dolly forward.",
      "settings": {
        "resolution": "1080p",
        "aspect_ratio": "16:9",
        "duration": 5
      }
    }
    '
    
    
    import requests
    
    url = "https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0"
    
    payload = {
        "prompt": "A neon-lit alley in the rain, slow dolly forward.",
        "settings": {
            "resolution": "1080p",
            "aspect_ratio": "16:9",
            "duration": 5
        }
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
      body: JSON.stringify({
        prompt: 'A neon-lit alley in the rain, slow dolly forward.',
        settings: {resolution: '1080p', aspect_ratio: '16:9', duration: 5}
      })
    };
    
    fetch('https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'prompt' => 'A neon-lit alley in the rain, slow dolly forward.',
        'settings' => [
            'resolution' => '1080p',
            'aspect_ratio' => '16:9',
            'duration' => 5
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
    
    	url := "https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0"
    
    	payload := strings.NewReader("{\n  \"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\",\n  \"settings\": {\n    \"resolution\": \"1080p\",\n    \"aspect_ratio\": \"16:9\",\n    \"duration\": 5\n  }\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\",\n  \"settings\": {\n    \"resolution\": \"1080p\",\n    \"aspect_ratio\": \"16:9\",\n    \"duration\": 5\n  }\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\",\n  \"settings\": {\n    \"resolution\": \"1080p\",\n    \"aspect_ratio\": \"16:9\",\n    \"duration\": 5\n  }\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

413

415

429

500

503

default
    
    
    {
      "code": 123,
      "message": "<string>",
      "request_id": "<string>",
      "data": {
        "id": "<string>",
        "status": "<string>",
        "create_time": 123,
        "update_time": 123,
        "external_id": "<string>"
      }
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

# Submit a Kling 4.0 text-to-video task in Kling's native shape.

Копировать страницуКопировать страницу

Optional provider-native alternative to `/v2/models/kling/kling-4.0`: the body is Kling’s own text-to-video request and the answer is Kling’s own task response shape. Poll the task on `GET /v2/native/kling/tasks`. The call is authenticated, admitted against the same caller limits and concurrency slots, and billed like a Router call to the same model, at the Kling 4.0 Router list price. `callback_url` and `external_task_id` are never forwarded to Kling, so no callback is ever sent: poll by the task id the submit returns (`data.id`). Only `application/json` bodies are accepted. This pass-through is enabled per workspace; where it is not enabled the route answers `404`.

Копировать страницуКопировать страницу

POST

/

v2

/

native

/

kling

/

text-to-video

/

kling-4.0

Попробовать

Submit a Kling 4.0 text-to-video task in Kling's native shape.

cURL
    
    
    curl --request POST \
      --url https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0 \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "prompt": "A neon-lit alley in the rain, slow dolly forward.",
      "settings": {
        "resolution": "1080p",
        "aspect_ratio": "16:9",
        "duration": 5
      }
    }
    '
    
    
    import requests
    
    url = "https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0"
    
    payload = {
        "prompt": "A neon-lit alley in the rain, slow dolly forward.",
        "settings": {
            "resolution": "1080p",
            "aspect_ratio": "16:9",
            "duration": 5
        }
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
      body: JSON.stringify({
        prompt: 'A neon-lit alley in the rain, slow dolly forward.',
        settings: {resolution: '1080p', aspect_ratio: '16:9', duration: 5}
      })
    };
    
    fetch('https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'prompt' => 'A neon-lit alley in the rain, slow dolly forward.',
        'settings' => [
            'resolution' => '1080p',
            'aspect_ratio' => '16:9',
            'duration' => 5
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
    
    	url := "https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0"
    
    	payload := strings.NewReader("{\n  \"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\",\n  \"settings\": {\n    \"resolution\": \"1080p\",\n    \"aspect_ratio\": \"16:9\",\n    \"duration\": 5\n  }\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\",\n  \"settings\": {\n    \"resolution\": \"1080p\",\n    \"aspect_ratio\": \"16:9\",\n    \"duration\": 5\n  }\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/v2/native/kling/text-to-video/kling-4.0")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\",\n  \"settings\": {\n    \"resolution\": \"1080p\",\n    \"aspect_ratio\": \"16:9\",\n    \"duration\": 5\n  }\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

413

415

429

500

503

default
    
    
    {
      "code": 123,
      "message": "<string>",
      "request_id": "<string>",
      "data": {
        "id": "<string>",
        "status": "<string>",
        "create_time": 123,
        "update_time": 123,
        "external_id": "<string>"
      }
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

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

Bearer token authentication. Normally a Firebase or Cloud JWT. A 'comfyui-' prefixed API key is also accepted in this header: the prefix classifies the value as an API key and it is validated exactly as if it had been sent in X-API-Key.

#### Тело

application/json

Kling's native Kling 4.0 text-to-video request.

Request body for a Kling 4.0 text-to-video generation. `settings.duration` and `settings.resolution` are required so the request never falls back to Kling's own defaults, which are the most expensive configuration.

prompt

string

обязательно

Prompt that may include positive and negative descriptions. Up to 26,000 English characters or 11,000 non-English characters; comfy-api enforces 1 to 26,000 characters, and Kling itself refuses longer non-English text.

Required string length: `1 - 26000`

settings

object

обязательно

Output configuration such as resolution, aspect ratio and duration.

Show child attributes

options

object | null

General configuration such as watermark options. `options.callback_url` and `options.external_task_id` are not supported on Kling 4.0; Comfy Router refuses a request that sets either inside `options`. A top-level `callback_url` or `external_task_id` is not part of this schema and is removed before the request reaches Kling. An explicit null `options` is treated as absent, as the /proxy Kling 4.0 check and Kling do.

Show child attributes

#### Ответ

200

application/json

OK - the task-creation response, in Kling's own shape.

Response returned when a Kling 3.0 Turbo task is created.

code

integer

Error code. 0 indicates success.

message

string

Error message.

request_id

string

Request ID generated by the system.

data

object

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/router/comfy-router/submit-a-kling-40-text-to-video-task-in-klings-native-shape.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/router/comfy-router/submit-a-kling-40-text-to-video-task-in-klings-native-shape)

[Poll Kling tasks submitted on the native pass-through.](https://docs.comfy.org/ru/api-reference/router/comfy-router/poll-kling-tasks-submitted-on-the-native-pass-through)[Submit a Kling 4.0 Flash text-to-video task in Kling's native shape.](https://docs.comfy.org/ru/api-reference/router/comfy-router/submit-a-kling-40-flash-text-to-video-task-in-klings-native-shape)
