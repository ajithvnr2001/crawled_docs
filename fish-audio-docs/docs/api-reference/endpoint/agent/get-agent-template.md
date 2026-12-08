---
url: https://docs.fish.audio/api-reference/endpoint/agent/get-agent-template/
title: Get Voice Agent Template - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:40:04.325913+00:00
---

# Get Voice Agent Template - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/get-agent-template/

Get Template

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/templates/<template-key> \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/templates/{key}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/templates/{key}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/templates/{key}",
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
    
    	url := "https://api.fish.audio/v1/agent/templates/{key}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/templates/{key}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/templates/{key}")
    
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

503
    
    
    {
      "key": "<string>",
      "version": 123,
      "direction": "inbound",
      "industry": "<string>",
      "icon": "<string>",
      "languages": [
        "en"
      ],
      "i18n": {},
      "fields": [
        {
          "key": "<string>",
          "required": true
        }
      ],
      "content": {}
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

Templates

# Get Voice Agent Template

Copy pageCopy page

Read one published template: its fields, the text in every UI language, and the configuration and tests for every conversation language.

Copy pageCopy page

GET

/

v1

/

agent

/

templates

/

{key}

Try it

Get Template

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/templates/<template-key> \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/templates/{key}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/templates/{key}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/templates/{key}",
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
    
    	url := "https://api.fish.audio/v1/agent/templates/{key}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/templates/{key}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/templates/{key}")
    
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

503
    
    
    {
      "key": "<string>",
      "version": 123,
      "direction": "inbound",
      "industry": "<string>",
      "icon": "<string>",
      "languages": [
        "en"
      ],
      "i18n": {},
      "fields": [
        {
          "key": "<string>",
          "required": true
        }
      ],
      "content": {}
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

key

string

required

#### Response

200

application/json

Request fulfilled, document follows

key

string

required

version

integer

required

Starts at 1 and goes up when the template's fields, text or content change.

direction

enum<string>

required

Available options: 

`inbound`, 

`outbound`

industry

string | null

required

icon

string

required

A lucide icon name.

languages

enum<string>[]

required

The conversation languages the template has content in, sorted.

Available options: 

`en`, 

`ja`, 

`zh`, 

`ko`, 

`es`, 

`fr`, 

`de`, 

`pt`, 

`it`, 

`nl`, 

`ar`, 

`hi`, 

`id`, 

`tr`, 

`ru`, 

`bg`, 

`sr`, 

`hr`, 

`cs`, 

`sk`, 

`pl`, 

`uk`, 

`ro`, 

`hu`, 

`el`, 

`sv`, 

`da`, 

`no`, 

`fi`, 

`et`, 

`lv`, 

`lt`, 

`ca`, 

`he`, 

`fa`, 

`ur`, 

`kk`, 

`ka`, 

`hy`, 

`bn`, 

`ta`, 

`te`, 

`kn`, 

`mr`, 

`gu`, 

`pa`, 

`ne`, 

`th`, 

`vi`, 

`ms`, 

`tl`, 

`af`

i18n

I18N · object

required

The template's text in each UI language it has. A language may leave a field's label out, then the `en` label stands in.

Show child attributes

fields

PublicAgentTemplateField · object[]

required

The values to give when creating an agent from the template.

Show child attributes

content

Content · object

required

What an agent made from the template has, by conversation language.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/get-agent-template.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/get-agent-template)

[List Templates](https://docs.fish.audio/api-reference/endpoint/agent/list-agent-templates)[Create Agent Session](https://docs.fish.audio/api-reference/endpoint/agent/create-agent-session)
