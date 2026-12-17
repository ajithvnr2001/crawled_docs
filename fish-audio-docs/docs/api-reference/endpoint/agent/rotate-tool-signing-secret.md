---
url: https://docs.fish.audio/api-reference/endpoint/agent/rotate-tool-signing-secret/
title: Rotate Voice Agent Tool Signing Secret - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:30:58.075415+00:00
---

# Rotate Voice Agent Tool Signing Secret - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/rotate-tool-signing-secret/

Rotate Tool Signing Secret

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "secret": "<string>",
      "previous_secret_expires_in_seconds": 86400
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate"
    
    payload = {
        "secret": "<string>",
        "previous_secret_expires_in_seconds": 86400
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
      body: JSON.stringify({secret: '<string>', previous_secret_expires_in_seconds: 86400})
    };
    
    fetch('https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'secret' => '<string>',
        'previous_secret_expires_in_seconds' => 86400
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
    
    	url := "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate"
    
    	payload := strings.NewReader("{\n  \"secret\": \"<string>\",\n  \"previous_secret_expires_in_seconds\": 86400\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"secret\": \"<string>\",\n  \"previous_secret_expires_in_seconds\": 86400\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"secret\": \"<string>\",\n  \"previous_secret_expires_in_seconds\": 86400\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

409
    
    
    {
      "secret": "<string>",
      "signing": {
        "enabled": false,
        "secret_created_at": "2023-11-07T05:31:56Z",
        "previous_secret_expires_at": "2023-11-07T05:31:56Z"
      }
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

Tools

# Rotate Voice Agent Tool Signing Secret

Copy pageCopy page

Turn on request signing for a webhook tool, or replace its secret. The response returns the new secret once.

Copy pageCopy page

POST

/

v1

/

agent

/

tools

/

{tool_id}

/

signing-secret

/

rotate

Try it

Rotate Tool Signing Secret

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "secret": "<string>",
      "previous_secret_expires_in_seconds": 86400
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate"
    
    payload = {
        "secret": "<string>",
        "previous_secret_expires_in_seconds": 86400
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
      body: JSON.stringify({secret: '<string>', previous_secret_expires_in_seconds: 86400})
    };
    
    fetch('https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'secret' => '<string>',
        'previous_secret_expires_in_seconds' => 86400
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
    
    	url := "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate"
    
    	payload := strings.NewReader("{\n  \"secret\": \"<string>\",\n  \"previous_secret_expires_in_seconds\": 86400\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"secret\": \"<string>\",\n  \"previous_secret_expires_in_seconds\": 86400\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/rotate")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"secret\": \"<string>\",\n  \"previous_secret_expires_in_seconds\": 86400\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

409
    
    
    {
      "secret": "<string>",
      "signing": {
        "enabled": false,
        "secret_created_at": "2023-11-07T05:31:56Z",
        "previous_secret_expires_at": "2023-11-07T05:31:56Z"
      }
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

Send `{}` to have a secret generated, which is the recommended way, or your own `secret` of 24 to 256 characters. Store the secret from the response: it isn’t shown again. The replaced secret keeps signing next to the new one for `previous_secret_expires_in_seconds` (default 24 hours), so you can deploy the new secret without dropping a request. While that window is open, another rotation returns `409`: end it first with [Revoke Previous Voice Agent Tool Signing Secret](https://docs.fish.audio/api-reference/endpoint/agent/revoke-previous-tool-signing-secret). A change reaches every agent that uses the tool at its next session, published versions included. For the signature header and how to verify it, see [Webhook Tools](https://docs.fish.audio/agents/build/webhook-tools).

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

tool_id

string

required

#### Body

application/json

secret

string | null

The new signing secret. Omit it to have one generated (`whsec_` plus 256 random bits), which is the recommended way.

Required string length: `24 - 256`

previous_secret_expires_in_seconds

integer

default:86400

How long the replaced secret keeps signing next to the new one, as a second `v1`. Default 24 hours, at most 7 days. 0 switches at once. Ignored when signing was off.

Required range: `0 <= x <= 604800`

#### Response

200

application/json

Request fulfilled, document follows

secret

string

required

The new signing secret. Store it now: it is never returned again.

signing

AgentWebhookToolSigningStatus · object

required

Request signing state of a webhook tool. Secret values never appear in reads: the rotate call returns the new secret once.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/rotate-tool-signing-secret.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/rotate-tool-signing-secret)

[List Agents Using Tool](https://docs.fish.audio/api-reference/endpoint/agent/list-agents-using-tool)[Revoke Previous Signing Secret](https://docs.fish.audio/api-reference/endpoint/agent/revoke-previous-tool-signing-secret)
