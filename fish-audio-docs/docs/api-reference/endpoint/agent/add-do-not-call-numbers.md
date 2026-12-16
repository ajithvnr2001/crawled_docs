---
url: https://docs.fish.audio/api-reference/endpoint/agent/add-do-not-call-numbers/
title: Add Voice Agent Do-Not-Call Numbers - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:16.032168+00:00
---

# Add Voice Agent Do-Not-Call Numbers - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/add-do-not-call-numbers/

Add Do-Not-Call Numbers

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/do-not-call \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "phone_numbers": [
        "<string>"
      ]
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/do-not-call"
    
    payload = { "phone_numbers": ["<string>"] }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({phone_numbers: ['<string>']})
    };
    
    fetch('https://api.fish.audio/v1/agent/do-not-call', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/do-not-call",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'phone_numbers' => [
            '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/do-not-call"
    
    	payload := strings.NewReader("{\n  \"phone_numbers\": [\n    \"<string>\"\n  ]\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/do-not-call")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"phone_numbers\": [\n    \"<string>\"\n  ]\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/do-not-call")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"phone_numbers\": [\n    \"<string>\"\n  ]\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

422
    
    
    {
      "added": 123,
      "already_listed": 123,
      "invalid": [
        "<string>"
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

Do Not Call

# Add Voice Agent Do-Not-Call Numbers

Copy pageCopy page

Put up to 10,000 numbers on the list. Outbound calls from the workspace to a listed number are refused with the reason `do_not_call`. Numbers already on the list are left as they are, a number sent twice counts once, and values that are not numbers in E.164 come back in `invalid` while the rest are added.

Copy pageCopy page

POST

/

v1

/

agent

/

do-not-call

Try it

Add Do-Not-Call Numbers

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/do-not-call \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "phone_numbers": [
        "<string>"
      ]
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/do-not-call"
    
    payload = { "phone_numbers": ["<string>"] }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.post(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'POST',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({phone_numbers: ['<string>']})
    };
    
    fetch('https://api.fish.audio/v1/agent/do-not-call', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/do-not-call",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'phone_numbers' => [
            '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/do-not-call"
    
    	payload := strings.NewReader("{\n  \"phone_numbers\": [\n    \"<string>\"\n  ]\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/do-not-call")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"phone_numbers\": [\n    \"<string>\"\n  ]\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/do-not-call")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"phone_numbers\": [\n    \"<string>\"\n  ]\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

422
    
    
    {
      "added": 123,
      "already_listed": 123,
      "invalid": [
        "<string>"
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

#### Query Parameters

workspace_id

string | null

The workspace whose list to use. Required when your team has more than one workspace.

#### Body

application/json

phone_numbers

string[]

required

Numbers in E.164, e.g. +14155550123. Spaces, dashes, dots and parentheses are ignored.

Required array length: `1 - 10000` elements

#### Response

200

application/json

Request fulfilled, document follows

added

integer

required

Numbers put on the list by this request.

already_listed

integer

required

Numbers that were on it already.

invalid

string[]

required

Values that are not phone numbers in E.164, as sent.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/add-do-not-call-numbers.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/add-do-not-call-numbers)

[List Numbers](https://docs.fish.audio/api-reference/endpoint/agent/list-do-not-call-numbers)[Remove Numbers](https://docs.fish.audio/api-reference/endpoint/agent/remove-do-not-call-numbers)
