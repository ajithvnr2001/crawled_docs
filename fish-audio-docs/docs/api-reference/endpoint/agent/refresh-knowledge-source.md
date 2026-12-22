---
url: https://docs.fish.audio/api-reference/endpoint/agent/refresh-knowledge-source/
title: Refresh Voice Agent Knowledge Source - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-22T15:10:12.801437+00:00
---

# Refresh Voice Agent Knowledge Source - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/refresh-knowledge-source/

Refresh Knowledge Source

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh",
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
    
    	url := "https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

429
    
    
    {
      "knowledge_source_id": "<string>",
      "workspace_id": "<string>",
      "name": "<string>",
      "file_name": "<string>",
      "size_bytes": 123,
      "chunk_count": 123,
      "revision_number": 123,
      "created_at": "2023-11-07T05:31:56Z",
      "updated_at": "2023-11-07T05:31:56Z",
      "content": "<string>",
      "description": "",
      "folder_id": "<string>",
      "source_url": "<string>",
      "last_fetched_at": "2023-11-07T05:31:56Z",
      "refresh_frequency": "off",
      "next_refresh_at": "2023-11-07T05:31:56Z",
      "refresh_error": "<string>"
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

Knowledge Sources

# Refresh Voice Agent Knowledge Source

Copy pageCopy page

Read the web page of a source imported with `url` again and store its text.

Copy pageCopy page

POST

/

v1

/

agent

/

knowledge-sources

/

{source_id}

/

refresh

Try it

Refresh Knowledge Source

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh",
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
    
    	url := "https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/knowledge-sources/{source_id}/refresh")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

400

401

403

404

429
    
    
    {
      "knowledge_source_id": "<string>",
      "workspace_id": "<string>",
      "name": "<string>",
      "file_name": "<string>",
      "size_bytes": 123,
      "chunk_count": 123,
      "revision_number": 123,
      "created_at": "2023-11-07T05:31:56Z",
      "updated_at": "2023-11-07T05:31:56Z",
      "content": "<string>",
      "description": "",
      "folder_id": "<string>",
      "source_url": "<string>",
      "last_fetched_at": "2023-11-07T05:31:56Z",
      "refresh_frequency": "off",
      "next_refresh_at": "2023-11-07T05:31:56Z",
      "refresh_error": "<string>"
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

source_id

string

required

#### Response

200

application/json

Request fulfilled, document follows

knowledge_source_id

string

required

workspace_id

string

required

name

string

required

file_name

string

required

size_bytes

integer

required

chunk_count

integer

required

revision_number

integer

required

Increments every time the content is replaced. Drafts always use the newest revision; published versions pin the revision current at publish time.

created_at

string<date-time>

required

updated_at

string<date-time>

required

content

string

required

The full current text content.

description

string

default:""

folder_id

string | null

The knowledge folder this source is in; null at the root. Folders are managed with `/v1/agent/knowledge-folders`.

source_url

string | null

The web page this source was imported from; null for a source made from an uploaded file. Its text is what the page held when it was last read, and Refresh Knowledge Source reads it again.

last_fetched_at

string<date-time> | null

When the web page at `source_url` was last read, whether or not its text had changed. Null for a source made from a file.

refresh_frequency

enum<string>

default:off

How often the web page at `source_url` is read again by itself. `off` (the default) reads it only when Refresh Knowledge Source is called. While it is `daily` or `weekly`, sessions use the source's newest text without the agent being published again: see `knowledge_base.knowledge_sources[].follows_latest` on the agent config. Always `off` for a source made from a file.

Available options: 

`off`, 

`daily`, 

`weekly`

next_refresh_at

string<date-time> | null

When the page is read next by the automatic refresh. Null while `refresh_frequency` is `off`, and while the refresh is paused after five failed reads in a row (`refresh_error` then says why). Refreshing by hand, or setting `refresh_frequency` again, resumes it.

refresh_error

string | null

Why the last automatic read of the page did not replace the source's text, which stays what it was. Null after a read that worked.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/refresh-knowledge-source.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/refresh-knowledge-source)

[Update Knowledge Source](https://docs.fish.audio/api-reference/endpoint/agent/update-knowledge-source)[Delete Knowledge Source](https://docs.fish.audio/api-reference/endpoint/agent/delete-knowledge-source)
