---
url: https://docs.fish.audio/api-reference/endpoint/agent/delete-agent-sessions/
title: Delete Voice Agent Sessions - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:30:57.726767+00:00
---

# Delete Voice Agent Sessions - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/delete-agent-sessions/

Delete Sessions

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/sessions/delete \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "session_ids": ["<session-id>"]
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/sessions/delete"
    
    payload = { "session_ids": ["<string>"] }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({session_ids: ['<string>']})
    };
    
    fetch('https://api.fish.audio/v1/agent/sessions/delete', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/sessions/delete",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'session_ids' => [
            '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/sessions/delete"
    
    	payload := strings.NewReader("{\n  \"session_ids\": [\n    \"<string>\"\n  ]\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/sessions/delete")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"session_ids\": [\n    \"<string>\"\n  ]\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/sessions/delete")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"session_ids\": [\n    \"<string>\"\n  ]\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

422
    
    
    {
      "results": [
        {
          "session_id": "<string>",
          "outcome": "deleted"
        }
      ]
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

Sessions

# Delete Voice Agent Sessions

Copy pageCopy page

Delete one session or a batch of up to 100, with their transcript, recording and post-call analysis. Deletion cannot be undone.

Copy pageCopy page

POST

/

v1

/

agent

/

sessions

/

delete

Try it

Delete Sessions

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/sessions/delete \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "session_ids": ["<session-id>"]
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/sessions/delete"
    
    payload = { "session_ids": ["<string>"] }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({session_ids: ['<string>']})
    };
    
    fetch('https://api.fish.audio/v1/agent/sessions/delete', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/sessions/delete",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'session_ids' => [
            '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/sessions/delete"
    
    	payload := strings.NewReader("{\n  \"session_ids\": [\n    \"<string>\"\n  ]\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/sessions/delete")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"session_ids\": [\n    \"<string>\"\n  ]\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/sessions/delete")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"session_ids\": [\n    \"<string>\"\n  ]\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

422
    
    
    {
      "results": [
        {
          "session_id": "<string>",
          "outcome": "deleted"
        }
      ]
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

Send between 1 and 100 session IDs in `session_ids`. One session that can’t be deleted doesn’t stop the others, so the call returns `200` with one result per ID in `results`. Read each result’s `outcome`:

  * `deleted`: the session is deleted, or was deleted earlier.
  * `not_found`: your team has no session with this ID.
  * `in_progress`: the call, or the work that follows it, is still running. End the session first, or try again shortly.
  * `failed`: the session was left unchanged. Try again.

A deleted session stays in [List Voice Agent Sessions](https://docs.fish.audio/api-reference/endpoint/agent/list-agent-sessions) and in its `total`. It comes back with `conversation_status` `deleted` and `deleted_at` set, and keeps only `session_id`, `agent_id`, `agent_name`, `status`, `source`, `direction`, `created_at` and `campaign`. Its recording and an analysis rerun return `410`. Billing and usage records are kept: deleting a session doesn’t change what the call cost.

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Body

application/json

session_ids

string[]

required

IDs of the sessions to delete, between 1 and 100. One ID deletes one session. An ID listed more than once is handled once.

Required array length: `1 - 100` elements

Required string length: `1 - 200`

#### Response

200

application/json

Request fulfilled, document follows

results

AgentSessionDeleteResult · object[]

required

One result per requested session ID, in the order the IDs were first listed.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/delete-agent-sessions.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/delete-agent-sessions)

[Rerun Session Analysis](https://docs.fish.audio/api-reference/endpoint/agent/rerun-session-analysis)[List Tools](https://docs.fish.audio/api-reference/endpoint/agent/list-tools)
