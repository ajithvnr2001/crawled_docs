---
url: https://docs.comfy.org/api-reference/deploy/serverless-spend-grouped-and-bucketed/
title: Serverless spend, grouped and bucketed - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:06:47.198996+00:00
---

# Serverless spend, grouped and bucketed - ComfyUI

> Source: https://docs.comfy.org/api-reference/deploy/serverless-spend-grouped-and-bucketed/

Serverless spend, grouped and bucketed

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/usage/serverless \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/usage/serverless"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/usage/serverless', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/usage/serverless",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/usage/serverless"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/usage/serverless")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/usage/serverless")
    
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

404

503
    
    
    {
      "groupBy": "deployment",
      "granularity": "day",
      "timezone": "<string>",
      "startingOn": "2023-11-07T05:31:56Z",
      "endingBefore": "2023-11-07T05:31:56Z",
      "groups": [
        {
          "key": "<string>",
          "label": "<string>"
        }
      ],
      "buckets": [
        {
          "periodStart": "2023-11-07T05:31:56Z",
          "periodEnd": "2023-11-07T05:31:56Z",
          "groupKey": "<string>",
          "chargedMicroUsd": 123,
          "credits": 123
        }
      ],
      "breakdown": [
        {
          "groupKey": "<string>",
          "chargedMicroUsd": 123,
          "credits": 123,
          "share": 123
        }
      ],
      "totalChargedMicroUsd": 123,
      "totalCredits": 123,
      "truncated": true
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Serverless spend, grouped and bucketed

Copy pageCopy page

Aggregates the workspace’s serverless usage into per-group totals and, unless granularity=none, a time series per group. Sorting and paging operate on groups, not buckets: the chosen page of groups determines which buckets come back, and totalChargedMicroUsd/totalCredits/truncated describe the whole filtered set rather than the returned page, so share stays honest against the real denominator.

GPU time, network-volume storage and container disk are all counted. Use groupBy=resource or the resource filter to tell them apart; without either they are summed into one figure per group. Buckets stored before the meter split container disk out of the endpoint charge carry it inside their compute figure, so a window spanning that change reports less container_disk than the hardware actually used.

Only what the workspace is billed is reported, and only usage actually billed is counted. Workspace scope always comes from the caller’s identity, never from a parameter.

Copy pageCopy page

GET

/

v1

/

usage

/

serverless

Try it

Serverless spend, grouped and bucketed

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/usage/serverless \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/usage/serverless"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/usage/serverless', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/usage/serverless",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/usage/serverless"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/usage/serverless")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/usage/serverless")
    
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

404

503
    
    
    {
      "groupBy": "deployment",
      "granularity": "day",
      "timezone": "<string>",
      "startingOn": "2023-11-07T05:31:56Z",
      "endingBefore": "2023-11-07T05:31:56Z",
      "groups": [
        {
          "key": "<string>",
          "label": "<string>"
        }
      ],
      "buckets": [
        {
          "periodStart": "2023-11-07T05:31:56Z",
          "periodEnd": "2023-11-07T05:31:56Z",
          "groupKey": "<string>",
          "chargedMicroUsd": 123,
          "credits": 123
        }
      ],
      "breakdown": [
        {
          "groupKey": "<string>",
          "chargedMicroUsd": 123,
          "credits": 123,
          "share": 123
        }
      ],
      "totalChargedMicroUsd": 123,
      "totalCredits": 123,
      "truncated": true
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

#### Authorizations

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

required

A workspace-scoped Cloud JWT.

#### Query Parameters

groupBy

enum<string>

default:deployment

Aggregation key. none collapses every row into a single group. resource answers one group per kind: compute, storage and container_disk. deployment answers one group per deployment, with every release it ran; release answers each release a deployment ran apart.

Available options: 

`deployment`, 

`user`, 

`gpuClass`, 

`resource`, 

`none`, 

`release`

granularity

enum<string>

default:day

Time-bucket size. none returns totals only (breakdown/totals), with an empty buckets array — no series to draw.

Available options: 

`hour`, 

`day`, 

`week`, 

`month`, 

`none`

timezone

string

IANA zone name (e.g. America/Los_Angeles), not a fixed offset. Default UTC. Applies to day/week/month bucketing; irrelevant for hour/none. An unrecognized name is a 400.

startingOn

string<date-time>

Inclusive. Default: 30 days before endingBefore (which itself defaults to the request time), truncated down to the granularity boundary in the requested timezone.

endingBefore

string<date-time>

Exclusive. Default the request time.

deploymentId

string[]

Repeatable. OR within the field. At most 100 values.

Maximum array length: `100`

userId

string[]

Repeatable. Required by scope=user (identifies whose spend); usable as a plain narrowing filter under scope=workspace. Rejected under scope=self, which is already the caller. At most 100 values.

Maximum array length: `100`

buildId

string[]

Repeatable. OR within the field. At most 100 values. Narrows to deployments cut from these builds; a deployment records the release it came from, and the release records its build.

Maximum array length: `100`

resource

enum<string>[]

Repeatable. OR within the field. Omitted, or naming all three kinds, returns every kind together; naming only compute and storage leaves container_disk out.

Maximum array length: `100`

What a charge is for. compute is GPU time; storage is the deployment's network volume, which bills continuously whether or not anything runs; container_disk is the worker's own local disk, itemised inside the endpoint's bucket by the provider. It is not charged: its rows are recorded at zero charge, though buckets stored before that change carry a charge for it.

Available options: 

`compute`, 

`storage`, 

`container_disk`

gpuClass

string[]

Repeatable. OR within the field. At most 100 values.

Maximum array length: `100`

scope

enum<string>

default:workspace

Whose spend to return. workspace (the default) is every row in the workspace, self is the deployments the caller created, user is the rows for the given userId. Spend is visible workspace-wide to every member, so no scope is role-gated; the workspace comes from the caller's identity and is the only boundary.

Available options: 

`self`, 

`workspace`, 

`user`

sort

enum<string>

default:costDesc

Ranks groups by their total charged amount over the whole filtered set, or by group key. Accepted but inert when groupBy=none, since a single group has no order to rank.

Available options: 

`costDesc`, 

`costAsc`, 

`keyAsc`, 

`keyDesc`

limit

integer

default:20

Required range: `1 <= x <= 100`

offset

integer

default:0

Pages groups (not buckets). Default 0.

Required range: `x >= 0`

#### Response

200

application/json

OK

groupBy

enum<string>

default:deployment

required

Aggregation key. none collapses every row into a single group. resource answers one group per kind: compute, storage and container_disk. deployment answers one group per deployment, with every release it ran; release answers each release a deployment ran apart.

Available options: 

`deployment`, 

`user`, 

`gpuClass`, 

`resource`, 

`none`, 

`release`

granularity

enum<string>

default:day

required

Time-bucket size. none returns totals only (breakdown/totals), with an empty buckets array — no series to draw.

Available options: 

`hour`, 

`day`, 

`week`, 

`month`, 

`none`

timezone

string

required

The IANA zone actually used (the request's timezone, or UTC).

startingOn

string<date-time>

required

endingBefore

string<date-time>

required

groups

object[]

required

The selected page of groups, in sort order.

Show child attributes

buckets

object[]

required

Sparse: a period with no matching rows is omitted, not zero-filled. Only covers the groups on this page. Empty when granularity=none.

Show child attributes

breakdown

object[]

required

Per-group totals for the groups on this page, with share.

Show child attributes

totalChargedMicroUsd

integer<int64>

required

What the workspace was charged across every group in the filtered set, not just this page.

totalCredits

integer<int64>

required

truncated

boolean

required

True when more groups exist beyond this page (limit/offset).

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/api-reference/deploy/serverless-spend-grouped-and-bucketed.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/deploy/serverless-spend-grouped-and-bucketed)

[Public GPU and storage list prices](https://docs.comfy.org/api-reference/deploy/public-gpu-and-storage-list-prices)[Stop a deployment](https://docs.comfy.org/api-reference/deploy/stop-a-deployment)
