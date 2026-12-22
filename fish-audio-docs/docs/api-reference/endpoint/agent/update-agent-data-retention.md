---
url: https://docs.fish.audio/api-reference/endpoint/agent/update-agent-data-retention/
title: Update Voice Agent Data Retention - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-22T15:10:12.905403+00:00
---

# Update Voice Agent Data Retention - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/update-agent-data-retention/

Update Agent Data Retention

cURL
    
    
    curl --request PUT \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/data-retention \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "hours": 720
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention"
    
    payload = { "hours": 1 }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.put(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PUT',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({hours: 1})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => json_encode([
        'hours' => 1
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention"
    
    	payload := strings.NewReader("{\n  \"hours\": 1\n}")
    
    	req, _ := http.NewRequest("PUT", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.put("https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"hours\": 1\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Put.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"hours\": 1\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

422
    
    
    {
      "agent_id": "<string>",
      "hours": 123,
      "effective_hours": 123,
      "policy": {
        "zero_data_retention": true,
        "default_hours": 123,
        "min_hours": 123,
        "max_hours": 123
      },
      "rescheduled_sessions": 0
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

# Update Voice Agent Data Retention

Copy pageCopy page

Set how long an agent keeps its session content, in integer hours.

Copy pageCopy page

PUT

/

v1

/

agent

/

agents

/

{agent_id}

/

data-retention

Try it

Update Agent Data Retention

cURL
    
    
    curl --request PUT \
      --url https://api.fish.audio/v1/agent/agents/<agent-id>/data-retention \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '{
        "hours": 720
      }'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention"
    
    payload = { "hours": 1 }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.put(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PUT',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({hours: 1})
    };
    
    fetch('https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => json_encode([
        'hours' => 1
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
    
    	url := "https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention"
    
    	payload := strings.NewReader("{\n  \"hours\": 1\n}")
    
    	req, _ := http.NewRequest("PUT", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.put("https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"hours\": 1\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/agents/{agent_id}/data-retention")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Put.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"hours\": 1\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

422
    
    
    {
      "agent_id": "<string>",
      "hours": 123,
      "effective_hours": 123,
      "policy": {
        "zero_data_retention": true,
        "default_hours": 123,
        "min_hours": 123,
        "max_hours": 123
      },
      "rescheduled_sessions": 0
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

Shortening the period also shortens it for the agent’s existing sessions that are not purged yet (the response counts them in `rescheduled_sessions`), and their content is then deleted on the new schedule. This cannot be undone. Lengthening the period applies to new sessions only. `null` resets the agent to the team default: if that default is shorter than the agent’s current period, it shortens existing sessions in the same way.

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

hours

integer | null

required

Data retention duration in integer hours, bounded by `policy.min_hours` and `policy.max_hours`. Pass `0` to delete session content right after each call, or `null` to reset the agent to the team default.

Required range: `x >= 0`

#### Response

200

application/json

Request fulfilled, document follows

agent_id

string

required

The agent ID.

hours

integer | null

required

The agent's configured retention in hours. Null follows the team default. 0 deletes session content right after each call.

effective_hours

integer | null

required

The retention in hours applied to new sessions after enforcing the team policy. Null means content is kept indefinitely.

policy

PublicAgentDataRetentionPolicy · object

required

The team policy that determines defaults and allowed bounds.

Show child attributes

rescheduled_sessions

integer

default:0

Number of existing unpurged sessions whose retention this change shortened. Their content is deleted once the new period has passed since each call ended.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/update-agent-data-retention.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/update-agent-data-retention)

[Get Data Retention](https://docs.fish.audio/api-reference/endpoint/agent/get-agent-data-retention)[Publish Agent](https://docs.fish.audio/api-reference/endpoint/agent/publish-agent)
