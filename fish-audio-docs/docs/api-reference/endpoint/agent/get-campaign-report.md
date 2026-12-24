---
url: https://docs.fish.audio/api-reference/endpoint/agent/get-campaign-report/
title: Get Voice Agent Campaign Report - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:59:24.543314+00:00
---

# Get Voice Agent Campaign Report - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/get-campaign-report/

Get Campaign Report

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

422
    
    
    {
      "called": 123,
      "answered": 123,
      "call_results": [
        {
          "result": "conversation",
          "calls": 123
        }
      ],
      "calls_by_attempt": [
        {
          "attempt": 123,
          "calls": 123,
          "conversations": 123
        }
      ],
      "calls_by_hour": [
        {
          "hour": 11,
          "calls": 123,
          "conversations": 123
        }
      ],
      "analysis_fields": [
        {
          "name": "<string>",
          "type": "text",
          "description": "",
          "enum_options": [
            "<string>"
          ]
        }
      ],
      "outcomes": {
        "funnels": [
          {
            "steps": [
              {
                "id": "<string>",
                "name": "<string>",
                "contacts": 123
              }
            ]
          }
        ],
        "others": [
          {
            "id": "<string>",
            "name": "<string>",
            "contacts": 123
          }
        ],
        "other": 123,
        "do_not_call": 123,
        "outdated": {
          "calls": 123,
          "rate_usd": "<string>",
          "amount_usd": "<string>"
        }
      },
      "not_answered": [
        {
          "called": true,
          "status": "pending",
          "contacts": 123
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Campaigns

# Get Voice Agent Campaign Report

Copy pageCopy page

What a campaign’s calls reached and where its contacts stand, by outcome and by funnel step.

Copy pageCopy page

GET

/

v1

/

agent

/

campaigns

/

{campaign_id}

/

report

Try it

Get Campaign Report

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/report")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

422
    
    
    {
      "called": 123,
      "answered": 123,
      "call_results": [
        {
          "result": "conversation",
          "calls": 123
        }
      ],
      "calls_by_attempt": [
        {
          "attempt": 123,
          "calls": 123,
          "conversations": 123
        }
      ],
      "calls_by_hour": [
        {
          "hour": 11,
          "calls": 123,
          "conversations": 123
        }
      ],
      "analysis_fields": [
        {
          "name": "<string>",
          "type": "text",
          "description": "",
          "enum_options": [
            "<string>"
          ]
        }
      ],
      "outcomes": {
        "funnels": [
          {
            "steps": [
              {
                "id": "<string>",
                "name": "<string>",
                "contacts": 123
              }
            ]
          }
        ],
        "others": [
          {
            "id": "<string>",
            "name": "<string>",
            "contacts": 123
          }
        ],
        "other": 123,
        "do_not_call": 123,
        "outdated": {
          "calls": 123,
          "rate_usd": "<string>",
          "amount_usd": "<string>"
        }
      },
      "not_answered": [
        {
          "called": true,
          "status": "pending",
          "contacts": 123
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

What a campaign's calls reached and what came of its contacts. A removed contact leaves the contact counts. One removed after the content of its call was gone stays in them: what it was counted as cannot be taken out any more. The calls of a removed contact stay in the call counts.

called

integer

required

Contacts called at least once.

answered

integer

required

Contacts a person answered at least once, whatever their status now: one waiting for a callback and one who asked not to be called again are among them.

call_results

CampaignCallResultCount · object[]

required

Show child attributes

calls_by_attempt

CampaignAttemptCount · object[]

required

Show child attributes

calls_by_hour

CampaignHourCount · object[]

required

Show child attributes

analysis_fields

AgentAnalysisDataField · object[]

required

The data fields of the agent's published post-call analysis: what the campaign's `contact_fields` can name.

Show child attributes

outcomes

CampaignOutcomeCounts · object

required

The contacts a person answered, by what their last such call was sorted into. Each is in one place.

Show child attributes

not_answered

CampaignNotAnsweredCount · object[]

required

The contacts no person has answered, by whether a call was placed to them and by their status. With `answered` they are every contact of the campaign.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/get-campaign-report.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/get-campaign-report)

[Get Campaign](https://docs.fish.audio/api-reference/endpoint/agent/get-campaign)[Sort Earlier Calls Again](https://docs.fish.audio/api-reference/endpoint/agent/rejudge-campaign-outcomes)
