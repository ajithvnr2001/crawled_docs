---
url: https://docs.fish.audio/api-reference/endpoint/agent/resume-campaign/
title: Resume Voice Agent Campaign - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:17.079873+00:00
---

# Resume Voice Agent Campaign - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/resume-campaign/

Resume Campaign

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume")
    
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
    
    
    {
      "id": "<string>",
      "workspace_id": "<string>",
      "name": "<string>",
      "agent_id": "<string>",
      "phone_number_ids": [
        "<string>"
      ],
      "start_at": "<string>",
      "end_at": "<string>",
      "calling_hours": {
        "timezone": "<string>",
        "contact_timezone": "infer",
        "windows": [
          {
            "days": [
              "mon"
            ],
            "start": "<string>",
            "end": "<string>"
          }
        ],
        "excluded_dates": [
          "2023-12-25"
        ]
      },
      "retries": [
        {
          "after_seconds": 1296000
        }
      ],
      "max_concurrency": 123,
      "voicemail_message_on": "last_call",
      "default_dynamic_variables": {},
      "status": "draft",
      "counts": {
        "total": 0,
        "pending": 0,
        "in_progress": 0,
        "reached": 0,
        "not_reached": 0,
        "do_not_call": 0,
        "invalid": 0,
        "removed": 0,
        "canceled": 0,
        "calls_placed": 0
      },
      "started_at": "<string>",
      "finished_at": "<string>",
      "created_at": "<string>",
      "updated_at": "<string>",
      "pause_reason": "<string>",
      "pause_details": {},
      "stop_reason": "<string>",
      "next_call": {
        "at": "<string>",
        "callback": true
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

Campaigns

# Resume Voice Agent Campaign

Copy pageCopy page

Dial again. A campaign the platform paused is checked first and stays paused, with its reason, while the cause still holds.

Copy pageCopy page

POST

/

v1

/

agent

/

campaigns

/

{campaign_id}

/

resume

Try it

Resume Campaign

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/resume")
    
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
    
    
    {
      "id": "<string>",
      "workspace_id": "<string>",
      "name": "<string>",
      "agent_id": "<string>",
      "phone_number_ids": [
        "<string>"
      ],
      "start_at": "<string>",
      "end_at": "<string>",
      "calling_hours": {
        "timezone": "<string>",
        "contact_timezone": "infer",
        "windows": [
          {
            "days": [
              "mon"
            ],
            "start": "<string>",
            "end": "<string>"
          }
        ],
        "excluded_dates": [
          "2023-12-25"
        ]
      },
      "retries": [
        {
          "after_seconds": 1296000
        }
      ],
      "max_concurrency": 123,
      "voicemail_message_on": "last_call",
      "default_dynamic_variables": {},
      "status": "draft",
      "counts": {
        "total": 0,
        "pending": 0,
        "in_progress": 0,
        "reached": 0,
        "not_reached": 0,
        "do_not_call": 0,
        "invalid": 0,
        "removed": 0,
        "canceled": 0,
        "calls_placed": 0
      },
      "started_at": "<string>",
      "finished_at": "<string>",
      "created_at": "<string>",
      "updated_at": "<string>",
      "pause_reason": "<string>",
      "pause_details": {},
      "stop_reason": "<string>",
      "next_call": {
        "at": "<string>",
        "callback": true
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

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

campaign_id

string

required

#### Response

200

application/json

Request fulfilled, document follows

id

string

required

workspace_id

string

required

name

string

required

agent_id

string

required

phone_number_ids

string[]

required

start_at

string | null

required

end_at

string | null

required

calling_hours

CallingHours · object

required

Show child attributes

retries

CampaignRetry · object[]

required

Show child attributes

max_concurrency

integer

required

voicemail_message_on

enum<string>

required

Available options: 

`last_call`, 

`every_call`

default_dynamic_variables

Default Dynamic Variables · object

required

Show child attributes

status

enum<string>

required

Available options: 

`draft`, 

`scheduled`, 

`running`, 

`paused`, 

`completed`, 

`stopped`

counts

CampaignCounts · object

required

Show child attributes

started_at

string | null

required

finished_at

string | null

required

created_at

string

required

updated_at

string

required

pause_reason

string | null

Paused only: `manual`, or the reason a dial was refused with, as on the phone calls API.

pause_details

Pause Details · object | null

stop_reason

string | null

Stopped only: `manual` or `end_at_reached`.

next_call

CampaignNextCall · object | null

Running with no call under way: the call the campaign waits for, the earliest one of the contacts still to call. Null when a contact is due now. Only the list and the read of one campaign work it out.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/resume-campaign.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/resume-campaign)

[Pause Campaign](https://docs.fish.audio/api-reference/endpoint/agent/pause-campaign)[Stop Campaign](https://docs.fish.audio/api-reference/endpoint/agent/stop-campaign)
