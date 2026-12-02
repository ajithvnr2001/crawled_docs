---
url: https://docs.fish.audio/api-reference/endpoint/agent/update-agent-version/
title: Update Version Labels - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:48:04.091623+00:00
---

# Update Version Labels - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/update-agent-version/

Update Version Labels

cURL
    
    
    curl --request PATCH \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/versions/3 \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "version_title": "Tighter greeting",
        "version_description": null
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}"
    
    payload = {
        "version_title": "<string>",
        "version_description": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.patch(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PATCH',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({version_title: '<string>', version_description: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => json_encode([
        'version_title' => '<string>',
        'version_description' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}"
    
    	payload := strings.NewReader("{\n  \"version_title\": \"<string>\",\n  \"version_description\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("PATCH", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.patch("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"version_title\": \"<string>\",\n  \"version_description\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Patch.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"version_title\": \"<string>\",\n  \"version_description\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

404

422

503
    
    
    {
      "version_number": 123,
      "config_hash": "<string>",
      "published_at": "2023-11-07T05:31:56Z",
      "is_live": true,
      "version_title": "<string>",
      "version_description": "<string>"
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

# Update Version Labels

Copy pageCopy page

Change the title and description of a published version, including the live one. The frozen configuration does not change.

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

versions

/

{version_number}

Try it

Update Version Labels

cURL
    
    
    curl --request PATCH \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/versions/3 \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "version_title": "Tighter greeting",
        "version_description": null
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}"
    
    payload = {
        "version_title": "<string>",
        "version_description": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.patch(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PATCH',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({version_title: '<string>', version_description: '<string>'})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => json_encode([
        'version_title' => '<string>',
        'version_description' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}"
    
    	payload := strings.NewReader("{\n  \"version_title\": \"<string>\",\n  \"version_description\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("PATCH", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.patch("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"version_title\": \"<string>\",\n  \"version_description\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/versions/{version_number}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Patch.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"version_title\": \"<string>\",\n  \"version_description\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

404

422

503
    
    
    {
      "version_number": 123,
      "config_hash": "<string>",
      "published_at": "2023-11-07T05:31:56Z",
      "is_live": true,
      "version_title": "<string>",
      "version_description": "<string>"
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

Version label edit. Explicit null clears a label, an omitted field keeps it; `{}` writes nothing.

version_title

string | null

Maximum string length: `120`

version_description

string | null

Maximum string length: `2000`

#### Response

200

application/json

Request fulfilled, document follows

version_number

integer

required

config_hash

string

required

published_at

string<date-time>

required

is_live

boolean

required

Whether this is the version new sessions run. Exactly one version of an agent is live, and after a rollback it is not necessarily the highest version_number.

version_title

string | null

version_description

string | null

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/update-agent-version.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/update-agent-version)

[Get Agent Version](https://docs.fish.audio/api-reference/endpoint/agent/get-agent-version)[Roll Back To Version](https://docs.fish.audio/api-reference/endpoint/agent/rollback-agent-version)
