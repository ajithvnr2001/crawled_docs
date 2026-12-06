---
url: https://docs.comfy.org/de/registry/api-reference/releases/get-release-notes/
title: Get release notes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-06T16:13:18.735110+00:00
---

# Get release notes - ComfyUI

> Source: https://docs.comfy.org/de/registry/api-reference/releases/get-release-notes/

Get release notes

cURL
    
    
    curl --request GET \
      --url https://api.comfy.org/releases
    
    
    import requests
    
    url = "https://api.comfy.org/releases"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://api.comfy.org/releases', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/releases",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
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
    
    	url := "https://api.comfy.org/releases"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.comfy.org/releases")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/releases")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

400

500
    
    
    [
      {
        "attention": "low",
        "content": "<string>",
        "id": 123,
        "project": "comfyui",
        "published_at": "2023-11-07T05:31:56Z",
        "version": "<string>"
      }
    ]
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

Registry-API-Referenz

# Get release notes

Seite kopierenSeite kopieren

Fetch release notes from Strapi with caching

Seite kopierenSeite kopieren

GET

/

releases

Ausprobieren

Get release notes

cURL
    
    
    curl --request GET \
      --url https://api.comfy.org/releases
    
    
    import requests
    
    url = "https://api.comfy.org/releases"
    
    response = requests.get(url)
    
    print(response.text)
    
    
    const options = {method: 'GET'};
    
    fetch('https://api.comfy.org/releases', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/releases",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "GET",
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
    
    	url := "https://api.comfy.org/releases"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.comfy.org/releases")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/releases")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    
    response = http.request(request)
    puts response.read_body

200

400

500
    
    
    [
      {
        "attention": "low",
        "content": "<string>",
        "id": 123,
        "project": "comfyui",
        "published_at": "2023-11-07T05:31:56Z",
        "version": "<string>"
      }
    ]
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Abfrageparameter

project

enum<string>

erforderlich

The project to get release notes for

Verfügbare Optionen: 

`comfyui`, 

`comfyui_frontend`, 

`desktop`, 

`cloud`

current_version

string

The current version to filter release notes

locale

enum<string>

Standard:en

The locale for the release notes

Verfügbare Optionen: 

`en`, 

`es`, 

`fr`, 

`ja`, 

`ko`, 

`ru`, 

`zh`

form_factor

string

The platform requesting the release notes

#### Antwort

200

application/json

Release notes retrieved successfully

attention

enum<string>

erforderlich

The attention level for this release

Verfügbare Optionen: 

`low`, 

`medium`, 

`high`

content

string

erforderlich

The content of the release note in markdown format

id

integer

erforderlich

Unique identifier for the release note

project

enum<string>

erforderlich

The project this release note belongs to

Verfügbare Optionen: 

`comfyui`, 

`comfyui_frontend`, 

`desktop`, 

`cloud`

published_at

string<date-time>

erforderlich

When the release note was published

version

string

erforderlich

The version of the release

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/registry/api-reference/releases/get-release-notes.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/registry/api-reference/releases/get-release-notes)

[Get server feature flags](https://docs.comfy.org/de/registry/api-reference/registry/get-server-feature-flags)
