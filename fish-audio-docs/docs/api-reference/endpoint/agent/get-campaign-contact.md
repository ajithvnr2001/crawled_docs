---
url: https://docs.fish.audio/api-reference/endpoint/agent/get-campaign-contact/
title: Get Voice Agent Campaign Contact - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:16.492187+00:00
---

# Get Voice Agent Campaign Contact - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/get-campaign-contact/

Get Contact

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}")
    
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
    
    
    {
      "id": "<string>",
      "campaign_id": "<string>",
      "to_number": "<string>",
      "dynamic_variables": {},
      "metadata": {},
      "timezone": "<string>",
      "start_at": "<string>",
      "status": "pending",
      "attempt_count": 123,
      "created_at": "<string>",
      "calls": [
        {
          "session_id": "<string>",
          "attempt": 123,
          "started_at": "<string>",
          "duration_seconds": 123,
          "dial_status": "<string>",
          "answered_by": "<string>",
          "callback_requested": true,
          "callback_at": "<string>",
          "callback_time_stated": true,
          "voicemail_message_left": true
        }
      ],
      "next_attempt_at": "<string>",
      "next_attempt_callback": false,
      "removal_pending": false,
      "last_call": {
        "session_id": "<string>",
        "attempt": 123,
        "started_at": "<string>",
        "duration_seconds": 123,
        "dial_status": "<string>",
        "answered_by": "<string>",
        "callback_requested": true,
        "callback_at": "<string>",
        "callback_time_stated": true,
        "voicemail_message_left": true
      },
      "callback_summary": "<string>"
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

Contacts & Export

# Get Voice Agent Campaign Contact

Copy pageCopy page

One contact with every call placed to it.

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

contacts

/

{contact_id}

Try it

Get Contact

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}",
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts/{contact_id}")
    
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
    
    
    {
      "id": "<string>",
      "campaign_id": "<string>",
      "to_number": "<string>",
      "dynamic_variables": {},
      "metadata": {},
      "timezone": "<string>",
      "start_at": "<string>",
      "status": "pending",
      "attempt_count": 123,
      "created_at": "<string>",
      "calls": [
        {
          "session_id": "<string>",
          "attempt": 123,
          "started_at": "<string>",
          "duration_seconds": 123,
          "dial_status": "<string>",
          "answered_by": "<string>",
          "callback_requested": true,
          "callback_at": "<string>",
          "callback_time_stated": true,
          "voicemail_message_left": true
        }
      ],
      "next_attempt_at": "<string>",
      "next_attempt_callback": false,
      "removal_pending": false,
      "last_call": {
        "session_id": "<string>",
        "attempt": 123,
        "started_at": "<string>",
        "duration_seconds": 123,
        "dial_status": "<string>",
        "answered_by": "<string>",
        "callback_requested": true,
        "callback_at": "<string>",
        "callback_time_stated": true,
        "voicemail_message_left": true
      },
      "callback_summary": "<string>"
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

contact_id

string

required

#### Response

200

application/json

Request fulfilled, document follows

id

string

required

campaign_id

string

required

to_number

string

required

dynamic_variables

Dynamic Variables · object

required

Show child attributes

metadata

Metadata · object

required

Show child attributes

timezone

string | null

required

start_at

string | null

required

status

enum<string>

required

Available options: 

`pending`, 

`in_progress`, 

`reached`, 

`not_reached`, 

`do_not_call`, 

`invalid`, 

`removed`, 

`canceled`

attempt_count

integer

required

created_at

string

required

calls

CampaignCall · object[]

required

Show child attributes

next_attempt_at

string | null

Pending only: the earliest instant of the next call, moved into the calling hours.

next_attempt_callback

boolean

default:false

removal_pending

boolean

default:false

last_call

CampaignCall · object | null

One call to a contact. The values are the session's.

Show child attributes

callback_summary

string | null

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/get-campaign-contact.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/get-campaign-contact)

[List Contacts](https://docs.fish.audio/api-reference/endpoint/agent/list-campaign-contacts)[Remove Contact](https://docs.fish.audio/api-reference/endpoint/agent/remove-campaign-contact)
