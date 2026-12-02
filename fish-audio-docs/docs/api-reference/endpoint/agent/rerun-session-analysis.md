---
url: https://docs.fish.audio/api-reference/endpoint/agent/rerun-session-analysis/
title: Rerun Voice Agent Session Analysis - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:48:04.298357+00:00
---

# Rerun Voice Agent Session Analysis - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/rerun-session-analysis/

Rerun Session Analysis

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/sessions/<session-id>/analysis/rerun \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun",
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
    
    	url := "https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

201

401

404

409

410

429

503
    
    
    {
      "status": "queued",
      "summary": "<string>",
      "data": [
        {
          "name": "<string>",
          "type": "boolean",
          "value": true,
          "rationale": ""
        }
      ],
      "criteria_results": [
        {
          "name": "<string>",
          "result": "success",
          "rationale": ""
        }
      ],
      "error": "<string>",
      "transcript_incomplete": false,
      "finished_at": "<string>"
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

Sessions

# Rerun Voice Agent Session Analysis

Copy pageCopy page

Run a session’s post-call analysis again when the first run did not give you a usable result

Copy pageCopy page

POST

/

v1

/

agent

/

sessions

/

{session_id}

/

analysis

/

rerun

Try it

Rerun Session Analysis

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/sessions/<session-id>/analysis/rerun \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun",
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
    
    	url := "https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/sessions/{session_id}/analysis/rerun")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

201

401

404

409

410

429

503
    
    
    {
      "status": "queued",
      "summary": "<string>",
      "data": [
        {
          "name": "<string>",
          "type": "boolean",
          "value": true,
          "rationale": ""
        }
      ],
      "criteria_results": [
        {
          "name": "<string>",
          "result": "success",
          "rationale": ""
        }
      ],
      "error": "<string>",
      "transcript_incomplete": false,
      "finished_at": "<string>"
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
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

There is no request body. You can rerun an analysis that:

  * ended in `error` or `skipped`,
  * finished on a transcript that was still incomplete, or
  * is stuck: `queued` for more than 5 minutes, or `running` for more than 15 minutes.

Any other analysis, including one that completed on a full transcript, returns `409`. A session whose content has been deleted under the data retention policy returns `410`. A session with no analysis record returns `404`. The rerun uses the analysis settings pinned when the session started, so changing the agent’s analysis settings afterwards doesn’t change what it produces. The call returns `201` with the analysis as it stands after it was queued: `status` is usually `queued` and the results are empty. The run finishes in the background, so poll [Get Voice Agent Session](https://docs.fish.audio/api-reference/endpoint/agent/get-agent-session) and read its `analysis` for the outcome. When the rerun finishes, Fish sends the `call.analyzed` webhook again; see [Webhooks](https://docs.fish.audio/agents/monitor/webhooks). Each team can make 30 calls per minute to this endpoint. The 31st call within the same minute returns `429`, and the count starts again in the next minute. For what the analysis contains, see [Post-call analysis](https://docs.fish.audio/agents/monitor/post-call-analysis).

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

session_id

string

required

#### Response

201

application/json

The rerun was queued. The body is the session's analysis as it stands right now: `status` is usually `queued` and the results are empty. Poll `GET /v1/agent/sessions/{session_id}` and read its `analysis` for the outcome.

The post-call analysis of the session.

status

enum<string>

required

Available options: 

`queued`, 

`running`, 

`completed`, 

`skipped`, 

`error`

summary

string | null

data

AgentSessionAnalysisDataValue · object[]

Show child attributes

criteria_results

AgentSessionAnalysisCriterionResult · object[]

Show child attributes

error

string | null

error: why the analysis failed. Null for every other status.

transcript_incomplete

boolean

default:false

True when the transcript still looked cut short after the analysis waited for it, so the summary, data and criteria may rest on an incomplete conversation. Can be true for completed and skipped.

finished_at

string | null

When the analysis finished, as an RFC 3339 timestamp in UTC, for example `2026-07-20T06:05:07.250000Z`. Null while it has not finished.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/rerun-session-analysis.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/rerun-session-analysis)

[End Agent Session](https://docs.fish.audio/api-reference/endpoint/agent/end-agent-session)[List Tools](https://docs.fish.audio/api-reference/endpoint/agent/list-tools)
