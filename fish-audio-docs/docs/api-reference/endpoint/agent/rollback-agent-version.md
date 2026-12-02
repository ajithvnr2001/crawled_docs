---
url: https://docs.fish.audio/api-reference/endpoint/agent/rollback-agent-version/
title: Roll Back To Version - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:48:04.194543+00:00
---

# Roll Back To Version - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/rollback-agent-version/

Roll Back

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/versions/2/rollback \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "expected_live_version": 3,
        "reason": "The new booking tool returns 404 until the backend ships"
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback"
    
    payload = {
        "expected_live_version": 2,
        "reason": "<string>"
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
      body: JSON.stringify({expected_live_version: 2, reason: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'expected_live_version' => 2,
        'reason' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback"
    
    	payload := strings.NewReader("{\n  \"expected_live_version\": 2,\n  \"reason\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"expected_live_version\": 2,\n  \"reason\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"expected_live_version\": 2,\n  \"reason\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

404

409

422

503
    
    
    {
      "version": {
        "version_number": 123,
        "config_hash": "<string>",
        "published_at": "2023-11-07T05:31:56Z",
        "is_live": true,
        "version_title": "<string>",
        "version_description": "<string>"
      },
      "previous_version_number": 123,
      "changed": true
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Agents

# Roll Back To Version

Copy pageCopy page

Make a published version the live one: the version new sessions run. No version is created and the draft is not touched.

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

versions

/

{version_number}

/

rollback

Try it

Roll Back

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/versions/2/rollback \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "expected_live_version": 3,
        "reason": "The new booking tool returns 404 until the backend ships"
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback"
    
    payload = {
        "expected_live_version": 2,
        "reason": "<string>"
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
      body: JSON.stringify({expected_live_version: 2, reason: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'expected_live_version' => 2,
        'reason' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback"
    
    	payload := strings.NewReader("{\n  \"expected_live_version\": 2,\n  \"reason\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"expected_live_version\": 2,\n  \"reason\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}/rollback")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"expected_live_version\": 2,\n  \"reason\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

404

409

422

503
    
    
    {
      "version": {
        "version_number": 123,
        "config_hash": "<string>",
        "published_at": "2023-11-07T05:31:56Z",
        "is_live": true,
        "version_title": "<string>",
        "version_description": "<string>"
      },
      "previous_version_number": 123,
      "changed": true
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

version_number

integer

required

#### Body

application/json

expected_live_version

integer

Switch only while this is the live version number. Otherwise 409 with reason `live_changed` and nothing is written.

Required range: `x >= 1`

reason

string

Why the live version is moving. Kept on the deployment record.

Maximum string length: `500`

#### Response

200

application/json

Request fulfilled, document follows

version

PublicAgentVersionSummary · object

required

The version that is live now (`is_live: true`).

Show child attributes

previous_version_number

integer

required

The version that was live before the call.

changed

boolean

required

Whether the live version moved. False when the target was already live; nothing is written then.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/rollback-agent-version.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/rollback-agent-version)

[Update Version Labels](https://docs.fish.audio/api-reference/endpoint/agent/update-agent-version)[List Deployments](https://docs.fish.audio/api-reference/endpoint/agent/list-agent-deployments)
