---
url: https://docs.fish.audio/api-reference/endpoint/agent/add-campaign-contacts/
title: Add Voice Agent Campaign Contacts - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:16.126826+00:00
---

# Add Voice Agent Campaign Contacts - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/add-campaign-contacts/

Add Contacts

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "contacts": [
        {
          "to_number": "<string>",
          "dynamic_variables": {},
          "metadata": {},
          "timezone": "<string>",
          "start_at": "<string>"
        }
      ]
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts"
    
    payload = { "contacts": [
            {
                "to_number": "<string>",
                "dynamic_variables": {},
                "metadata": {},
                "timezone": "<string>",
                "start_at": "<string>"
            }
        ] }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({
        contacts: [
          {
            to_number: '<string>',
            dynamic_variables: {},
            metadata: {},
            timezone: '<string>',
            start_at: '<string>'
          }
        ]
      })
    };
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'contacts' => [
            [
                    'to_number' => '<string>',
                    'dynamic_variables' => [
                                    
                    ],
                    'metadata' => [
                                    
                    ],
                    'timezone' => '<string>',
                    'start_at' => '<string>'
            ]
        ]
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts"
    
    	payload := strings.NewReader("{\n  \"contacts\": [\n    {\n      \"to_number\": \"<string>\",\n      \"dynamic_variables\": {},\n      \"metadata\": {},\n      \"timezone\": \"<string>\",\n      \"start_at\": \"<string>\"\n    }\n  ]\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"contacts\": [\n    {\n      \"to_number\": \"<string>\",\n      \"dynamic_variables\": {},\n      \"metadata\": {},\n      \"timezone\": \"<string>\",\n      \"start_at\": \"<string>\"\n    }\n  ]\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"contacts\": [\n    {\n      \"to_number\": \"<string>\",\n      \"dynamic_variables\": {},\n      \"metadata\": {},\n      \"timezone\": \"<string>\",\n      \"start_at\": \"<string>\"\n    }\n  ]\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

409

422
    
    
    {
      "added": 123,
      "rejected": [
        {
          "index": 123,
          "to_number": "<string>",
          "reason": "<string>",
          "contact_id": "<string>",
          "variables": [
            "<string>"
          ]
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Contacts & Export

# Add Voice Agent Campaign Contacts

Copy pageCopy page

Add up to 10,000 contacts. A row that cannot be called is left out and comes back in `rejected` with its reason, and the others are added. A number already in the campaign is rejected as `duplicate`, so sending the same rows again is safe.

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

contacts

Try it

Add Contacts

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "contacts": [
        {
          "to_number": "<string>",
          "dynamic_variables": {},
          "metadata": {},
          "timezone": "<string>",
          "start_at": "<string>"
        }
      ]
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts"
    
    payload = { "contacts": [
            {
                "to_number": "<string>",
                "dynamic_variables": {},
                "metadata": {},
                "timezone": "<string>",
                "start_at": "<string>"
            }
        ] }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({
        contacts: [
          {
            to_number: '<string>',
            dynamic_variables: {},
            metadata: {},
            timezone: '<string>',
            start_at: '<string>'
          }
        ]
      })
    };
    
    fetch('https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'contacts' => [
            [
                    'to_number' => '<string>',
                    'dynamic_variables' => [
                                    
                    ],
                    'metadata' => [
                                    
                    ],
                    'timezone' => '<string>',
                    'start_at' => '<string>'
            ]
        ]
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts"
    
    	payload := strings.NewReader("{\n  \"contacts\": [\n    {\n      \"to_number\": \"<string>\",\n      \"dynamic_variables\": {},\n      \"metadata\": {},\n      \"timezone\": \"<string>\",\n      \"start_at\": \"<string>\"\n    }\n  ]\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"contacts\": [\n    {\n      \"to_number\": \"<string>\",\n      \"dynamic_variables\": {},\n      \"metadata\": {},\n      \"timezone\": \"<string>\",\n      \"start_at\": \"<string>\"\n    }\n  ]\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns/{campaign_id}/contacts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"contacts\": [\n    {\n      \"to_number\": \"<string>\",\n      \"dynamic_variables\": {},\n      \"metadata\": {},\n      \"timezone\": \"<string>\",\n      \"start_at\": \"<string>\"\n    }\n  ]\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

409

422
    
    
    {
      "added": 123,
      "rejected": [
        {
          "index": 123,
          "to_number": "<string>",
          "reason": "<string>",
          "contact_id": "<string>",
          "variables": [
            "<string>"
          ]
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

#### Body

application/json

contacts

CampaignContactInput · object[]

required

Required array length: `1 - 10000` elements

Show child attributes

#### Response

200

application/json

Request fulfilled, document follows

added

integer

required

rejected

CampaignContactRejection · object[]

required

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/add-campaign-contacts.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/add-campaign-contacts)

[Stop Campaign](https://docs.fish.audio/api-reference/endpoint/agent/stop-campaign)[List Contacts](https://docs.fish.audio/api-reference/endpoint/agent/list-campaign-contacts)
