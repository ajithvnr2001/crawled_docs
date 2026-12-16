---
url: https://docs.fish.audio/api-reference/endpoint/agent/create-campaign/
title: Create Voice Agent Campaign - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:15.661975+00:00
---

# Create Voice Agent Campaign - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/create-campaign/

Create Campaign

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/campaigns \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "name": "<string>",
      "agent_id": "<string>",
      "phone_number_ids": [
        "<string>"
      ],
      "calling_hours": {
        "timezone": "<string>",
        "contact_timezone": "infer",
        "windows": [
          {
            "days": [],
            "start": "<string>",
            "end": "<string>"
          }
        ],
        "excluded_dates": [
          "2023-12-25"
        ]
      },
      "start_at": "2023-11-07T05:31:56Z",
      "end_at": "2023-11-07T05:31:56Z",
      "retries": [
        {
          "after_seconds": 1296000
        }
      ],
      "max_concurrency": 2,
      "voicemail_message_on": "last_call",
      "default_dynamic_variables": {}
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns"
    
    payload = {
        "name": "<string>",
        "agent_id": "<string>",
        "phone_number_ids": ["<string>"],
        "calling_hours": {
            "timezone": "<string>",
            "contact_timezone": "infer",
            "windows": [
                {
                    "days": [],
                    "start": "<string>",
                    "end": "<string>"
                }
            ],
            "excluded_dates": ["2023-12-25"]
        },
        "start_at": "2023-11-07T05:31:56Z",
        "end_at": "2023-11-07T05:31:56Z",
        "retries": [{ "after_seconds": 1296000 }],
        "max_concurrency": 2,
        "voicemail_message_on": "last_call",
        "default_dynamic_variables": {}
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
      body: JSON.stringify({
        name: '<string>',
        agent_id: '<string>',
        phone_number_ids: ['<string>'],
        calling_hours: {
          timezone: '<string>',
          contact_timezone: 'infer',
          windows: [{days: [], start: '<string>', end: '<string>'}],
          excluded_dates: ['2023-12-25']
        },
        start_at: '2023-11-07T05:31:56Z',
        end_at: '2023-11-07T05:31:56Z',
        retries: [{after_seconds: 1296000}],
        max_concurrency: 2,
        voicemail_message_on: 'last_call',
        default_dynamic_variables: {}
      })
    };
    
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
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'name' => '<string>',
        'agent_id' => '<string>',
        'phone_number_ids' => [
            '<string>'
        ],
        'calling_hours' => [
            'timezone' => '<string>',
            'contact_timezone' => 'infer',
            'windows' => [
                    [
                                    'days' => [
                                                                    
                                    ],
                                    'start' => '<string>',
                                    'end' => '<string>'
                    ]
            ],
            'excluded_dates' => [
                    '2023-12-25'
            ]
        ],
        'start_at' => '2023-11-07T05:31:56Z',
        'end_at' => '2023-11-07T05:31:56Z',
        'retries' => [
            [
                    'after_seconds' => 1296000
            ]
        ],
        'max_concurrency' => 2,
        'voicemail_message_on' => 'last_call',
        'default_dynamic_variables' => [
            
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\",\n  \"agent_id\": \"<string>\",\n  \"phone_number_ids\": [\n    \"<string>\"\n  ],\n  \"calling_hours\": {\n    \"timezone\": \"<string>\",\n    \"contact_timezone\": \"infer\",\n    \"windows\": [\n      {\n        \"days\": [],\n        \"start\": \"<string>\",\n        \"end\": \"<string>\"\n      }\n    ],\n    \"excluded_dates\": [\n      \"2023-12-25\"\n    ]\n  },\n  \"start_at\": \"2023-11-07T05:31:56Z\",\n  \"end_at\": \"2023-11-07T05:31:56Z\",\n  \"retries\": [\n    {\n      \"after_seconds\": 1296000\n    }\n  ],\n  \"max_concurrency\": 2,\n  \"voicemail_message_on\": \"last_call\",\n  \"default_dynamic_variables\": {}\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/campaigns")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\",\n  \"agent_id\": \"<string>\",\n  \"phone_number_ids\": [\n    \"<string>\"\n  ],\n  \"calling_hours\": {\n    \"timezone\": \"<string>\",\n    \"contact_timezone\": \"infer\",\n    \"windows\": [\n      {\n        \"days\": [],\n        \"start\": \"<string>\",\n        \"end\": \"<string>\"\n      }\n    ],\n    \"excluded_dates\": [\n      \"2023-12-25\"\n    ]\n  },\n  \"start_at\": \"2023-11-07T05:31:56Z\",\n  \"end_at\": \"2023-11-07T05:31:56Z\",\n  \"retries\": [\n    {\n      \"after_seconds\": 1296000\n    }\n  ],\n  \"max_concurrency\": 2,\n  \"voicemail_message_on\": \"last_call\",\n  \"default_dynamic_variables\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\",\n  \"agent_id\": \"<string>\",\n  \"phone_number_ids\": [\n    \"<string>\"\n  ],\n  \"calling_hours\": {\n    \"timezone\": \"<string>\",\n    \"contact_timezone\": \"infer\",\n    \"windows\": [\n      {\n        \"days\": [],\n        \"start\": \"<string>\",\n        \"end\": \"<string>\"\n      }\n    ],\n    \"excluded_dates\": [\n      \"2023-12-25\"\n    ]\n  },\n  \"start_at\": \"2023-11-07T05:31:56Z\",\n  \"end_at\": \"2023-11-07T05:31:56Z\",\n  \"retries\": [\n    {\n      \"after_seconds\": 1296000\n    }\n  ],\n  \"max_concurrency\": 2,\n  \"voicemail_message_on\": \"last_call\",\n  \"default_dynamic_variables\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

201

401

403

404

422
    
    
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

# Create Voice Agent Campaign

Copy pageCopy page

Create an outbound campaign as a draft. It calls nobody until it is started. The campaign belongs to the workspace of its phone number, and its agent has to be in that workspace.

Copy pageCopy page

POST

/

v1

/

agent

/

campaigns

Try it

Create Campaign

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/campaigns \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "name": "<string>",
      "agent_id": "<string>",
      "phone_number_ids": [
        "<string>"
      ],
      "calling_hours": {
        "timezone": "<string>",
        "contact_timezone": "infer",
        "windows": [
          {
            "days": [],
            "start": "<string>",
            "end": "<string>"
          }
        ],
        "excluded_dates": [
          "2023-12-25"
        ]
      },
      "start_at": "2023-11-07T05:31:56Z",
      "end_at": "2023-11-07T05:31:56Z",
      "retries": [
        {
          "after_seconds": 1296000
        }
      ],
      "max_concurrency": 2,
      "voicemail_message_on": "last_call",
      "default_dynamic_variables": {}
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/campaigns"
    
    payload = {
        "name": "<string>",
        "agent_id": "<string>",
        "phone_number_ids": ["<string>"],
        "calling_hours": {
            "timezone": "<string>",
            "contact_timezone": "infer",
            "windows": [
                {
                    "days": [],
                    "start": "<string>",
                    "end": "<string>"
                }
            ],
            "excluded_dates": ["2023-12-25"]
        },
        "start_at": "2023-11-07T05:31:56Z",
        "end_at": "2023-11-07T05:31:56Z",
        "retries": [{ "after_seconds": 1296000 }],
        "max_concurrency": 2,
        "voicemail_message_on": "last_call",
        "default_dynamic_variables": {}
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
      body: JSON.stringify({
        name: '<string>',
        agent_id: '<string>',
        phone_number_ids: ['<string>'],
        calling_hours: {
          timezone: '<string>',
          contact_timezone: 'infer',
          windows: [{days: [], start: '<string>', end: '<string>'}],
          excluded_dates: ['2023-12-25']
        },
        start_at: '2023-11-07T05:31:56Z',
        end_at: '2023-11-07T05:31:56Z',
        retries: [{after_seconds: 1296000}],
        max_concurrency: 2,
        voicemail_message_on: 'last_call',
        default_dynamic_variables: {}
      })
    };
    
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
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'name' => '<string>',
        'agent_id' => '<string>',
        'phone_number_ids' => [
            '<string>'
        ],
        'calling_hours' => [
            'timezone' => '<string>',
            'contact_timezone' => 'infer',
            'windows' => [
                    [
                                    'days' => [
                                                                    
                                    ],
                                    'start' => '<string>',
                                    'end' => '<string>'
                    ]
            ],
            'excluded_dates' => [
                    '2023-12-25'
            ]
        ],
        'start_at' => '2023-11-07T05:31:56Z',
        'end_at' => '2023-11-07T05:31:56Z',
        'retries' => [
            [
                    'after_seconds' => 1296000
            ]
        ],
        'max_concurrency' => 2,
        'voicemail_message_on' => 'last_call',
        'default_dynamic_variables' => [
            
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
    
    	url := "https://api.fish.audio/v1/agent/campaigns"
    
    	payload := strings.NewReader("{\n  \"name\": \"<string>\",\n  \"agent_id\": \"<string>\",\n  \"phone_number_ids\": [\n    \"<string>\"\n  ],\n  \"calling_hours\": {\n    \"timezone\": \"<string>\",\n    \"contact_timezone\": \"infer\",\n    \"windows\": [\n      {\n        \"days\": [],\n        \"start\": \"<string>\",\n        \"end\": \"<string>\"\n      }\n    ],\n    \"excluded_dates\": [\n      \"2023-12-25\"\n    ]\n  },\n  \"start_at\": \"2023-11-07T05:31:56Z\",\n  \"end_at\": \"2023-11-07T05:31:56Z\",\n  \"retries\": [\n    {\n      \"after_seconds\": 1296000\n    }\n  ],\n  \"max_concurrency\": 2,\n  \"voicemail_message_on\": \"last_call\",\n  \"default_dynamic_variables\": {}\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/campaigns")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"name\": \"<string>\",\n  \"agent_id\": \"<string>\",\n  \"phone_number_ids\": [\n    \"<string>\"\n  ],\n  \"calling_hours\": {\n    \"timezone\": \"<string>\",\n    \"contact_timezone\": \"infer\",\n    \"windows\": [\n      {\n        \"days\": [],\n        \"start\": \"<string>\",\n        \"end\": \"<string>\"\n      }\n    ],\n    \"excluded_dates\": [\n      \"2023-12-25\"\n    ]\n  },\n  \"start_at\": \"2023-11-07T05:31:56Z\",\n  \"end_at\": \"2023-11-07T05:31:56Z\",\n  \"retries\": [\n    {\n      \"after_seconds\": 1296000\n    }\n  ],\n  \"max_concurrency\": 2,\n  \"voicemail_message_on\": \"last_call\",\n  \"default_dynamic_variables\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/campaigns")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"name\": \"<string>\",\n  \"agent_id\": \"<string>\",\n  \"phone_number_ids\": [\n    \"<string>\"\n  ],\n  \"calling_hours\": {\n    \"timezone\": \"<string>\",\n    \"contact_timezone\": \"infer\",\n    \"windows\": [\n      {\n        \"days\": [],\n        \"start\": \"<string>\",\n        \"end\": \"<string>\"\n      }\n    ],\n    \"excluded_dates\": [\n      \"2023-12-25\"\n    ]\n  },\n  \"start_at\": \"2023-11-07T05:31:56Z\",\n  \"end_at\": \"2023-11-07T05:31:56Z\",\n  \"retries\": [\n    {\n      \"after_seconds\": 1296000\n    }\n  ],\n  \"max_concurrency\": 2,\n  \"voicemail_message_on\": \"last_call\",\n  \"default_dynamic_variables\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

201

401

403

404

422
    
    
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

#### Headers

idempotency-key

string | null

Retry-safe replay key: the same key with the same body returns the campaign already created (24h window).

#### Body

application/json

name

string

required

Required string length: `1 - 120`

agent_id

string

required

phone_number_ids

string[]

required

The number the campaign calls from. One for now.

Required array length: `1` element

calling_hours

CallingHours · object

required

Show child attributes

start_at

string<date-time> | null

The earliest call. Null starts as soon as `start` is called.

end_at

string<date-time> | null

No call is placed after it, and the campaign stops.

retries

CampaignRetry · object[] | null

The redials after the first call, in order. Omitted: 1 hour, 1 day and 3 days. An empty list: no redial.

Maximum array length: `29`

Show child attributes

max_concurrency

integer | null

Calls of this campaign in progress at once. Omitted: half of the team's lines.

Required range: `x >= 1`

voicemail_message_on

enum<string>

default:last_call

Available options: 

`last_call`, 

`every_call`

default_dynamic_variables

Default Dynamic Variables · object | null

Show child attributes

#### Response

201

application/json

Document created, URL follows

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

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/create-campaign.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/create-campaign)

[List Campaigns](https://docs.fish.audio/api-reference/endpoint/agent/list-campaigns)[Get Campaign](https://docs.fish.audio/api-reference/endpoint/agent/get-campaign)
