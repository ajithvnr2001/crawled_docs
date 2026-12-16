---
url: https://docs.fish.audio/api-reference/endpoint/agent/list-campaigns/
title: List Voice Agent Campaigns - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:16.835778+00:00
---

# List Voice Agent Campaigns - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/list-campaigns/

List Campaigns

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/campaigns \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/campaigns")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403
    
    
    {
      "campaigns": [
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
      ],
      "has_more": true,
      "next_cursor": "<string>"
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

# List Voice Agent Campaigns

Copy pageCopy page

Your team’s campaigns with their counts, newest first.

Copy pageCopy page

GET

/

v1

/

agent

/

campaigns

Try it

List Campaigns

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/campaigns \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/campaigns")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403
    
    
    {
      "campaigns": [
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
      ],
      "has_more": true,
      "next_cursor": "<string>"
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

#### Query Parameters

workspace_id

string | null

Only the campaigns of this workspace.

agent_id

string | null

Only the campaigns of this agent.

phone_number_id

string | null

Only the campaigns calling from this number.

status

string | null

Only campaigns in these statuses, comma separated.

page_size

integer

default:30

Required range: `1 <= x <= 100`

cursor

string | null

`next_cursor` of the page before.

#### Response

200

application/json

Request fulfilled, document follows

campaigns

CampaignEntity · object[]

required

Show child attributes

has_more

boolean

required

next_cursor

string | null

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/list-campaigns.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/list-campaigns)

[Create Phone Call](https://docs.fish.audio/api-reference/endpoint/agent/create-phone-call)[Create Campaign](https://docs.fish.audio/api-reference/endpoint/agent/create-campaign)
