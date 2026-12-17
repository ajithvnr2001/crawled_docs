---
url: https://docs.fish.audio/api-reference/endpoint/agent/listen-agent-session/
title: Listen to Live Voice Agent Session - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:30:57.864900+00:00
---

# Listen to Live Voice Agent Session - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/listen-agent-session/

Listen to Live Session

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/sessions/<session-id>/listen \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/sessions/{session_id}/listen"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/sessions/{session_id}/listen', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/sessions/{session_id}/listen",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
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
    
    	url := "https://api.fish.audio/v1/agent/sessions/{session_id}/listen"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/sessions/{session_id}/listen")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/sessions/{session_id}/listen")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

409

429

502
    
    
    {
      "session_id": "<string>",
      "expires_at": "<string>",
      "livekit_url": "<string>",
      "token": "<string>",
      "transport": "livekit"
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Sessions

# Listen to Live Voice Agent Session

Copy pageCopy page

Get short-lived, listen-only credentials to monitor an active phone or web session in real time, hidden from the caller and the agent.

Copy pageCopy page

POST

/

v1

/

agent

/

sessions

/

{session_id}

/

listen

Try it

Listen to Live Session

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/sessions/<session-id>/listen \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/sessions/{session_id}/listen"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/sessions/{session_id}/listen', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/sessions/{session_id}/listen",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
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
    
    	url := "https://api.fish.audio/v1/agent/sessions/{session_id}/listen"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/sessions/{session_id}/listen")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/sessions/{session_id}/listen")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

409

429

502
    
    
    {
      "session_id": "<string>",
      "expires_at": "<string>",
      "livekit_url": "<string>",
      "token": "<string>",
      "transport": "livekit"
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

The credentials are subscribe-only: the observer can’t publish audio or data, and is hidden from the caller and the agent. A session that isn’t active returns `409`.

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

session_id

string

required

#### Response

200

application/json

Request fulfilled, document follows

Read-only live monitor credentials for an active session.

session_id

string

required

expires_at

string

required

livekit_url

string

required

token

string

required

transport

string

default:livekit

Allowed value: `"livekit"`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/listen-agent-session.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/listen-agent-session)

[Get Agent Session Recording](https://docs.fish.audio/api-reference/endpoint/agent/get-agent-session-recording)[End Agent Session](https://docs.fish.audio/api-reference/endpoint/agent/end-agent-session)
