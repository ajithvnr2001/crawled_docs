---
url: https://docs.fish.audio/api-reference/endpoint/agent/update-test-batch/
title: Update Voice Agent Test Batch - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:26:03.649268+00:00
---

# Update Voice Agent Test Batch - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/update-test-batch/

Update Test Batch

cURL
    
    
    curl --request PATCH \
      --url https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id} \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "name": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}"
    
    payload = { "name": "<string>" }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.patch(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PATCH',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({name: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => json_encode([
        'name' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("PATCH", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.patch("https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Patch.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

404

422

503
    
    
    {
      "batch_id": "<string>",
      "agent_id": "<string>",
      "status": "running",
      "completed": true,
      "run_count": 123,
      "queued": 123,
      "running": 123,
      "passed": 123,
      "failed": 123,
      "errors": 123,
      "cancelled": 123,
      "trigger_source": "console",
      "created_at": "2023-11-07T05:31:56Z",
      "runs": [
        {
          "run_id": "<string>",
          "test_id": "<string>",
          "agent_id": "<string>",
          "test_type": "next_reply",
          "status": "queued",
          "created_at": "2023-11-07T05:31:56Z",
          "batch_id": "<string>",
          "repeat_index": 0,
          "needs_review": false,
          "error": "",
          "judge": {
            "model": "<string>",
            "reasoning_level": "off"
          },
          "usage": {
            "agent_replies": 0,
            "cost_usd": "<string>",
            "platform_fee": {
              "rate_usd": "<string>",
              "amount_usd": "<string>"
            },
            "llm": [
              {
                "participant": "agent",
                "model": "<string>",
                "amount_usd": "<string>",
                "input": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "cache_read": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "cache_write_5m": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "cache_write_1h": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "output": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                }
              }
            ]
          },
          "started_at": "2023-11-07T05:31:56Z",
          "finished_at": "2023-11-07T05:31:56Z",
          "agent_reply": "",
          "judge_reasoning": "",
          "config_hash": "",
          "latency_ms": 0,
          "simulation_result": {
            "transcript": [
              {
                "role": "user",
                "text": "",
                "turn_id": 123,
                "node_id": "<string>",
                "created_at": "<string>",
                "seq": 123
              }
            ],
            "tool_calls": [
              {
                "id": "",
                "tool_name": "",
                "tool_source": "",
                "input": {},
                "status": "",
                "output": "<string>",
                "error": "<string>",
                "mocked": false,
                "mock_source": "test",
                "node_id": "",
                "turn_id": 123,
                "created_at": "<string>",
                "seq": 123
              }
            ],
            "assertions": [
              {
                "kind": "tool_call",
                "target": "<string>",
                "passed": true,
                "tool_id": "<string>",
                "tool_type": "webhook",
                "detail": ""
              }
            ],
            "conditions": [
              {
                "name": "<string>",
                "result": "success",
                "rationale": ""
              }
            ],
            "summary": "",
            "passed": false,
            "llm_endpoint_errors": [
              {
                "type": "http_error",
                "consecutive_failures": 123,
                "occurred_at": "<string>",
                "turn_id": 123,
                "reason": "dns_failed",
                "status_code": 123,
                "response_body": "<string>",
                "duration_ms": 123
              }
            ]
          },
          "channel": "web_voice",
          "turns_used": 0,
          "ended_by": "agent",
          "mock_gaps": [
            {
              "tool_name": "<string>",
              "source": "missing",
              "tool_id": "<string>",
              "tool_type": "webhook",
              "calls": 0
            }
          ]
        }
      ],
      "name": "<string>",
      "pass_rate": 123,
      "cancelled_at": "2023-11-07T05:31:56Z",
      "finished_at": "2023-11-07T05:31:56Z"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Tests

# Update Voice Agent Test Batch

Copy pageCopy page

Set, change, or clear the name of a test batch.

Copy pageCopy page

PATCH

/

v1

/

agent

/

agents

/

{agent_id}

/

test-batches

/

{batch_id}

Try it

Update Test Batch

cURL
    
    
    curl --request PATCH \
      --url https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id} \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "name": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}"
    
    payload = { "name": "<string>" }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.patch(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PATCH',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({name: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => json_encode([
        'name' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("PATCH", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.patch("https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/test-batches/{batch_id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Patch.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

404

422

503
    
    
    {
      "batch_id": "<string>",
      "agent_id": "<string>",
      "status": "running",
      "completed": true,
      "run_count": 123,
      "queued": 123,
      "running": 123,
      "passed": 123,
      "failed": 123,
      "errors": 123,
      "cancelled": 123,
      "trigger_source": "console",
      "created_at": "2023-11-07T05:31:56Z",
      "runs": [
        {
          "run_id": "<string>",
          "test_id": "<string>",
          "agent_id": "<string>",
          "test_type": "next_reply",
          "status": "queued",
          "created_at": "2023-11-07T05:31:56Z",
          "batch_id": "<string>",
          "repeat_index": 0,
          "needs_review": false,
          "error": "",
          "judge": {
            "model": "<string>",
            "reasoning_level": "off"
          },
          "usage": {
            "agent_replies": 0,
            "cost_usd": "<string>",
            "platform_fee": {
              "rate_usd": "<string>",
              "amount_usd": "<string>"
            },
            "llm": [
              {
                "participant": "agent",
                "model": "<string>",
                "amount_usd": "<string>",
                "input": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "cache_read": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "cache_write_5m": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "cache_write_1h": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                },
                "output": {
                  "tokens": 123,
                  "amount_usd": "<string>"
                }
              }
            ]
          },
          "started_at": "2023-11-07T05:31:56Z",
          "finished_at": "2023-11-07T05:31:56Z",
          "agent_reply": "",
          "judge_reasoning": "",
          "config_hash": "",
          "latency_ms": 0,
          "simulation_result": {
            "transcript": [
              {
                "role": "user",
                "text": "",
                "turn_id": 123,
                "node_id": "<string>",
                "created_at": "<string>",
                "seq": 123
              }
            ],
            "tool_calls": [
              {
                "id": "",
                "tool_name": "",
                "tool_source": "",
                "input": {},
                "status": "",
                "output": "<string>",
                "error": "<string>",
                "mocked": false,
                "mock_source": "test",
                "node_id": "",
                "turn_id": 123,
                "created_at": "<string>",
                "seq": 123
              }
            ],
            "assertions": [
              {
                "kind": "tool_call",
                "target": "<string>",
                "passed": true,
                "tool_id": "<string>",
                "tool_type": "webhook",
                "detail": ""
              }
            ],
            "conditions": [
              {
                "name": "<string>",
                "result": "success",
                "rationale": ""
              }
            ],
            "summary": "",
            "passed": false,
            "llm_endpoint_errors": [
              {
                "type": "http_error",
                "consecutive_failures": 123,
                "occurred_at": "<string>",
                "turn_id": 123,
                "reason": "dns_failed",
                "status_code": 123,
                "response_body": "<string>",
                "duration_ms": 123
              }
            ]
          },
          "channel": "web_voice",
          "turns_used": 0,
          "ended_by": "agent",
          "mock_gaps": [
            {
              "tool_name": "<string>",
              "source": "missing",
              "tool_id": "<string>",
              "tool_type": "webhook",
              "calls": 0
            }
          ]
        }
      ],
      "name": "<string>",
      "pass_rate": 123,
      "cancelled_at": "2023-11-07T05:31:56Z",
      "finished_at": "2023-11-07T05:31:56Z"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

agent_id

string

required

batch_id

string

required

#### Body

application/json

name

string | null

required

The new name. 1 to 120 characters after leading and trailing whitespace is removed, and a blank name is rejected. null removes the name.

Required string length: `1 - 120`

#### Response

200

application/json

Request fulfilled, document follows

batch_id

string

required

agent_id

string

required

status

enum<string>

required

running until every run has finished.

Available options: 

`running`, 

`completed`

completed

boolean

required

run_count

integer

required

Every run of the batch, one per test and repeat. It is `queued` \+ `running` \+ `passed` \+ `failed` \+ `errors` \+ `cancelled`.

queued

integer

required

Runs that have not started.

running

integer

required

Runs in progress.

passed

integer

required

failed

integer

required

errors

integer

required

Runs in status `error`, which finished without a verdict.

cancelled

integer

required

Runs in status `cancelled`. They are not counted in `errors`.

trigger_source

enum<string>

required

Where the batch was started: the console or the API.

Available options: 

`console`, 

`api`

created_at

string<date-time>

required

When the first run was created.

runs

PublicAgentTestRun · object[]

required

The runs of the batch. The list is empty where the runs are left out, with `include_runs=false` and in the answers to a cancel and to an update.

Show child attributes

name

string | null

The name of the batch, null when it has none.

pass_rate

number | null

passed / (passed + failed), null until a run passed or failed. Runs without a verdict (`error`, `cancelled`) never judged the agent and are left out.

cancelled_at

string<date-time> | null

When the batch was first cancelled, null if it never was.

finished_at

string<date-time> | null

When the last run finished, null until the batch completed.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/update-test-batch.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/update-test-batch)

[Get Test Batch](https://docs.fish.audio/api-reference/endpoint/agent/get-test-batch)[Cancel Test Batch](https://docs.fish.audio/api-reference/endpoint/agent/cancel-test-batch)
