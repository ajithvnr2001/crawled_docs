---
url: https://docs.comfy.org/ru/api-reference/router/comfy-router/submit-a-kling-40-flash-omni-video-task-in-klings-native-shape/
title: Submit a Kling 4.0 Flash omni-video task in Kling's native shape. - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-10T23:50:06.465547+00:00
---

# Submit a Kling 4.0 Flash omni-video task in Kling's native shape. - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/router/comfy-router/submit-a-kling-40-flash-omni-video-task-in-klings-native-shape/

Submit a Kling 4.0 Flash omni-video task in Kling's native shape.

cURL
    
    
    curl --request POST \
      --url https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "contents": [
        {
          "text": "<string>",
          "url": "<string>",
          "id": "<string>",
          "element_id": "<string>",
          "voice_id": "<string>"
        }
      ],
      "settings": {
        "resolution": "720p",
        "duration": 11
      },
      "options": {
        "callback_url": "<string>",
        "external_task_id": "<string>",
        "watermark_info": {
          "enabled": true
        }
      }
    }
    '
    
    
    import requests
    
    url = "https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash"
    
    payload = {
        "contents": [
            {
                "text": "<string>",
                "url": "<string>",
                "id": "<string>",
                "element_id": "<string>",
                "voice_id": "<string>"
            }
        ],
        "settings": {
            "resolution": "720p",
            "duration": 11
        },
        "options": {
            "callback_url": "<string>",
            "external_task_id": "<string>",
            "watermark_info": { "enabled": True }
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
        contents: [
          {
            text: '<string>',
            url: '<string>',
            id: '<string>',
            element_id: '<string>',
            voice_id: '<string>'
          }
        ],
        settings: {resolution: '720p', duration: 11},
        options: {
          callback_url: '<string>',
          external_task_id: '<string>',
          watermark_info: {enabled: true}
        }
      })
    };
    
    fetch('https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'contents' => [
            [
                    'text' => '<string>',
                    'url' => '<string>',
                    'id' => '<string>',
                    'element_id' => '<string>',
                    'voice_id' => '<string>'
            ]
        ],
        'settings' => [
            'resolution' => '720p',
            'duration' => 11
        ],
        'options' => [
            'callback_url' => '<string>',
            'external_task_id' => '<string>',
            'watermark_info' => [
                    'enabled' => true
            ]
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
    
    	url := "https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash"
    
    	payload := strings.NewReader("{\n  \"contents\": [\n    {\n      \"text\": \"<string>\",\n      \"url\": \"<string>\",\n      \"id\": \"<string>\",\n      \"element_id\": \"<string>\",\n      \"voice_id\": \"<string>\"\n    }\n  ],\n  \"settings\": {\n    \"resolution\": \"720p\",\n    \"duration\": 11\n  },\n  \"options\": {\n    \"callback_url\": \"<string>\",\n    \"external_task_id\": \"<string>\",\n    \"watermark_info\": {\n      \"enabled\": true\n    }\n  }\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"contents\": [\n    {\n      \"text\": \"<string>\",\n      \"url\": \"<string>\",\n      \"id\": \"<string>\",\n      \"element_id\": \"<string>\",\n      \"voice_id\": \"<string>\"\n    }\n  ],\n  \"settings\": {\n    \"resolution\": \"720p\",\n    \"duration\": 11\n  },\n  \"options\": {\n    \"callback_url\": \"<string>\",\n    \"external_task_id\": \"<string>\",\n    \"watermark_info\": {\n      \"enabled\": true\n    }\n  }\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"contents\": [\n    {\n      \"text\": \"<string>\",\n      \"url\": \"<string>\",\n      \"id\": \"<string>\",\n      \"element_id\": \"<string>\",\n      \"voice_id\": \"<string>\"\n    }\n  ],\n  \"settings\": {\n    \"resolution\": \"720p\",\n    \"duration\": 11\n  },\n  \"options\": {\n    \"callback_url\": \"<string>\",\n    \"external_task_id\": \"<string>\",\n    \"watermark_info\": {\n      \"enabled\": true\n    }\n  }\n}"
    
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

# Submit a Kling 4.0 Flash omni-video task in Kling's native shape.

Копировать страницуКопировать страницу

Optional provider-native alternative to `/v2/models/kling/kling-4.0-flash`: the body is Kling’s own omni-video request and the answer is Kling’s own task response shape. Poll the task on `GET /v2/native/kling/tasks`. Admission, limits and billing are the same as for the text-to-video submit, at the Kling 4.0 Flash Router list price. `callback_url` and `external_task_id` are never forwarded to Kling, so poll by the task id the submit returns (`data.id`). Only `application/json` bodies are accepted. This pass-through is enabled per workspace; where it is not enabled the route answers `404`.

Копировать страницуКопировать страницу

POST

/

v2

/

native

/

kling

/

omni-video

/

kling-4.0-flash

Попробовать

Submit a Kling 4.0 Flash omni-video task in Kling's native shape.

cURL
    
    
    curl --request POST \
      --url https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "contents": [
        {
          "text": "<string>",
          "url": "<string>",
          "id": "<string>",
          "element_id": "<string>",
          "voice_id": "<string>"
        }
      ],
      "settings": {
        "resolution": "720p",
        "duration": 11
      },
      "options": {
        "callback_url": "<string>",
        "external_task_id": "<string>",
        "watermark_info": {
          "enabled": true
        }
      }
    }
    '
    
    
    import requests
    
    url = "https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash"
    
    payload = {
        "contents": [
            {
                "text": "<string>",
                "url": "<string>",
                "id": "<string>",
                "element_id": "<string>",
                "voice_id": "<string>"
            }
        ],
        "settings": {
            "resolution": "720p",
            "duration": 11
        },
        "options": {
            "callback_url": "<string>",
            "external_task_id": "<string>",
            "watermark_info": { "enabled": True }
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
        contents: [
          {
            text: '<string>',
            url: '<string>',
            id: '<string>',
            element_id: '<string>',
            voice_id: '<string>'
          }
        ],
        settings: {resolution: '720p', duration: 11},
        options: {
          callback_url: '<string>',
          external_task_id: '<string>',
          watermark_info: {enabled: true}
        }
      })
    };
    
    fetch('https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'contents' => [
            [
                    'text' => '<string>',
                    'url' => '<string>',
                    'id' => '<string>',
                    'element_id' => '<string>',
                    'voice_id' => '<string>'
            ]
        ],
        'settings' => [
            'resolution' => '720p',
            'duration' => 11
        ],
        'options' => [
            'callback_url' => '<string>',
            'external_task_id' => '<string>',
            'watermark_info' => [
                    'enabled' => true
            ]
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
    
    	url := "https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash"
    
    	payload := strings.NewReader("{\n  \"contents\": [\n    {\n      \"text\": \"<string>\",\n      \"url\": \"<string>\",\n      \"id\": \"<string>\",\n      \"element_id\": \"<string>\",\n      \"voice_id\": \"<string>\"\n    }\n  ],\n  \"settings\": {\n    \"resolution\": \"720p\",\n    \"duration\": 11\n  },\n  \"options\": {\n    \"callback_url\": \"<string>\",\n    \"external_task_id\": \"<string>\",\n    \"watermark_info\": {\n      \"enabled\": true\n    }\n  }\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"contents\": [\n    {\n      \"text\": \"<string>\",\n      \"url\": \"<string>\",\n      \"id\": \"<string>\",\n      \"element_id\": \"<string>\",\n      \"voice_id\": \"<string>\"\n    }\n  ],\n  \"settings\": {\n    \"resolution\": \"720p\",\n    \"duration\": 11\n  },\n  \"options\": {\n    \"callback_url\": \"<string>\",\n    \"external_task_id\": \"<string>\",\n    \"watermark_info\": {\n      \"enabled\": true\n    }\n  }\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/v2/native/kling/omni-video/kling-4.0-flash")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"contents\": [\n    {\n      \"text\": \"<string>\",\n      \"url\": \"<string>\",\n      \"id\": \"<string>\",\n      \"element_id\": \"<string>\",\n      \"voice_id\": \"<string>\"\n    }\n  ],\n  \"settings\": {\n    \"resolution\": \"720p\",\n    \"duration\": 11\n  },\n  \"options\": {\n    \"callback_url\": \"<string>\",\n    \"external_task_id\": \"<string>\",\n    \"watermark_info\": {\n      \"enabled\": true\n    }\n  }\n}"
    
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

Kling's native Kling 4.0 Flash omni-video request.

Request body for a Kling 4.0 Flash omni video generation. Up to 15 inputs in total, with at most 10 images, 5 videos (at most 1 "base_video") and 7 elements. A request with a "feature_video", a "base_video" or a video character element bills at the video-input rate. `settings.resolution` is required, and so is `settings.duration` unless `contents` holds a "base_video", so the request never falls back to Kling's own defaults.

contents

object[]

обязательно

The prompt and the reference inputs, up to 15. Each item's type is one of "prompt", "first_frame", "refer_image", "feature_video", "base_video" or "element".

Required array length: `1 - 16` elements

Show child attributes

settings

object

обязательно

Output configuration such as resolution, aspect ratio and duration.

Show child attributes

options

object

General configuration such as callback address and watermark options.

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

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/router/comfy-router/submit-a-kling-40-flash-omni-video-task-in-klings-native-shape.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/router/comfy-router/submit-a-kling-40-flash-omni-video-task-in-klings-native-shape)

[Submit a Kling 4.0 omni-video task in Kling's native shape.](https://docs.comfy.org/ru/api-reference/router/comfy-router/submit-a-kling-40-omni-video-task-in-klings-native-shape)[Poll Kling tasks submitted on the native pass-through.](https://docs.comfy.org/ru/api-reference/router/comfy-router/poll-kling-tasks-submitted-on-the-native-pass-through)
