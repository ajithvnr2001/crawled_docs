---
url: https://docs.fish.audio/api-reference/endpoint/agent/clone-agent/
title: Clone Agent - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:48:04.450836+00:00
---

# Clone Agent - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/clone-agent/

Clone Agent

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/clone \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{"name": "Aria (Spanish)"}'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/clone"
    
    payload = { "name": "<string>" }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({name: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/clone', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/clone",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/clone"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/agents/{agent_id}/clone")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/clone")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

401

404

422

503
    
    
    {
      "agent_id": "<string>",
      "workspace_id": "<string>",
      "name": "<string>",
      "status": "active",
      "publication_state": "live",
      "created_at": "2023-11-07T05:31:56Z",
      "updated_at": "2023-11-07T05:31:56Z",
      "description": "",
      "public_enabled": false,
      "allowed_origins": [
        "<string>"
      ],
      "restrict_origins": false,
      "overrides_allowed": [
        "first_message"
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Agents

# Clone Agent

Copy pageCopy page

Copy an agent into a new unpublished agent in the same workspace, with the source’s draft configuration.

Copy pageCopy page

POST

/

v1

/

agent

/

agents

/

{agent_id}

/

clone

Try it

Clone Agent

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/clone \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{"name": "Aria (Spanish)"}'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/clone"
    
    payload = { "name": "<string>" }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({name: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/clone', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/clone",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/clone"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/agents/{agent_id}/clone")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/clone")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

401

404

422

503
    
    
    {
      "agent_id": "<string>",
      "workspace_id": "<string>",
      "name": "<string>",
      "status": "active",
      "publication_state": "live",
      "created_at": "2023-11-07T05:31:56Z",
      "updated_at": "2023-11-07T05:31:56Z",
      "description": "",
      "public_enabled": false,
      "allowed_origins": [
        "<string>"
      ],
      "restrict_origins": false,
      "overrides_allowed": [
        "first_message"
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

#### Body

application/json

name

string

Name of the copy. Omitted, the copy is named `<source name> copy`.

Required string length: `1 - 120`

#### Response

201

application/json

Document created, URL follows

agent_id

string

required

workspace_id

string

required

name

string

required

status

enum<string>

required

Available options: 

`active`, 

`archived`

publication_state

enum<string>

required

`live` once at least one version is published; `draft` agents cannot take sessions yet.

Available options: 

`live`, 

`draft`

created_at

string<date-time>

required

updated_at

string<date-time>

required

description

string

default:""

public_enabled

boolean

default:false

allowed_origins

string[]

restrict_origins

boolean

default:false

Whether public access is limited to `allowed_origins`. When false, any origin can start a public session.

overrides_allowed

enum<string>[]

Available options: 

`first_message`, 

`system_prompt`, 

`voice_id`, 

`language`, 

`asr.model`, 

`llm.fallback`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/clone-agent.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/clone-agent)

[Update Agent](https://docs.fish.audio/api-reference/endpoint/agent/update-agent)[Delete Agent](https://docs.fish.audio/api-reference/endpoint/agent/delete-agent)
