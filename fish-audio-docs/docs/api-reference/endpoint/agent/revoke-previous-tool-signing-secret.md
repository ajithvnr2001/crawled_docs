---
url: https://docs.fish.audio/api-reference/endpoint/agent/revoke-previous-tool-signing-secret/
title: Revoke Previous Voice Agent Tool Signing Secret - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:30:57.666935+00:00
---

# Revoke Previous Voice Agent Tool Signing Secret - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/revoke-previous-tool-signing-secret/

Revoke Previous Tool Signing Secret

cURL
    
    
    curl --request DELETE \
      --url https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.delete(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'DELETE', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "DELETE",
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
    
    	url := "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous"
    
    	req, _ := http.NewRequest("DELETE", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.delete("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Delete.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404
    
    
    {
      "enabled": false,
      "secret_created_at": "2023-11-07T05:31:56Z",
      "previous_secret_expires_at": "2023-11-07T05:31:56Z"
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

# Revoke Previous Voice Agent Tool Signing Secret

Copy pageCopy page

End a rotation window now: only the current secret signs from the next session on.

Copy pageCopy page

DELETE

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

previous

Try it

Revoke Previous Tool Signing Secret

cURL
    
    
    curl --request DELETE \
      --url https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.delete(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'DELETE', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "DELETE",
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
    
    	url := "https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous"
    
    	req, _ := http.NewRequest("DELETE", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.delete("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/tools/{tool_id}/signing-secret/previous")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Delete.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404
    
    
    {
      "enabled": false,
      "secret_created_at": "2023-11-07T05:31:56Z",
      "previous_secret_expires_at": "2023-11-07T05:31:56Z"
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

A change reaches every agent that uses the tool at its next session, published versions included. For how request signing works, see [Webhook Tools](https://docs.fish.audio/agents/build/webhook-tools).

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

#### Response

200

application/json

Request fulfilled, document follows

Request signing state of a webhook tool. Secret values never appear in reads: the rotate call returns the new secret once.

enabled

boolean

default:false

Whether requests carry `X-Fish-Webhook-Signature` (HMAC-SHA256 over `{t}.{body}`, the post-call webhook scheme).

secret_created_at

string<date-time> | null

previous_secret_expires_at

string<date-time> | null

Set while the rotated-out secret still signs as a second `v1`; null once it expired or was revoked.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/revoke-previous-tool-signing-secret.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/revoke-previous-tool-signing-secret)

[Rotate Tool Signing Secret](https://docs.fish.audio/api-reference/endpoint/agent/rotate-tool-signing-secret)[Disable Tool Signing](https://docs.fish.audio/api-reference/endpoint/agent/disable-tool-signing)
