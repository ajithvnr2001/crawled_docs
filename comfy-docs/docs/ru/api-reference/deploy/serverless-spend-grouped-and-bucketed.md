---
url: https://docs.comfy.org/ru/api-reference/deploy/serverless-spend-grouped-and-bucketed/
title: Serverless spend, grouped and bucketed - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.425021+00:00
---

# Serverless spend, grouped and bucketed - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/deploy/serverless-spend-grouped-and-bucketed/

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

Копировать страницуКопировать страницу

Aggregates the workspace’s serverless usage into per-group totals and, unless granularity=none, a time series per group. Sorting and paging operate on groups, not buckets: the chosen page of groups determines which buckets come back, and totalChargedMicroUsd/totalCredits/truncated describe the whole filtered set rather than the returned page, so share stays honest against the real denominator.

GPU time, network-volume storage and container disk are all counted. Use groupBy=resource or the resource filter to tell them apart; without either they are summed into one figure per group. Buckets stored before the meter split container disk out of the endpoint charge carry it inside their compute figure, so a window spanning that change reports less container_disk than the hardware actually used.

Only what the workspace is billed is reported, and only usage actually billed is counted. Workspace scope always comes from the caller’s identity, never from a parameter.

Копировать страницуКопировать страницу

GET

/

v1

/

usage

/

serverless

Попробовать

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

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT.

#### Параметры запроса

groupBy

enum<string>

по умолчанию:deployment

Aggregation key. none collapses every row into a single group. resource answers one group per kind: compute, storage and container_disk. deployment answers one group per deployment, with every release it ran; release answers each release a deployment ran apart.

Доступные опции: 

`deployment`, 

`user`, 

`gpuClass`, 

`resource`, 

`none`, 

`release`

granularity

enum<string>

по умолчанию:day

Time-bucket size. none returns totals only (breakdown/totals), with an empty buckets array — no series to draw.

Доступные опции: 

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

Доступные опции: 

`compute`, 

`storage`, 

`container_disk`

gpuClass

string[]

Repeatable. OR within the field. At most 100 values.

Maximum array length: `100`

scope

enum<string>

по умолчанию:workspace

Whose spend to return. workspace (the default) is every row in the workspace, self is the deployments the caller created, user is the rows for the given userId. Spend is visible workspace-wide to every member, so no scope is role-gated; the workspace comes from the caller's identity and is the only boundary.

Доступные опции: 

`self`, 

`workspace`, 

`user`

sort

enum<string>

по умолчанию:costDesc

Ranks groups by their total charged amount over the whole filtered set, or by group key. Accepted but inert when groupBy=none, since a single group has no order to rank.

Доступные опции: 

`costDesc`, 

`costAsc`, 

`keyAsc`, 

`keyDesc`

limit

integer

по умолчанию:20

Требуемый диапазон: `1 <= x <= 100`

offset

integer

по умолчанию:0

Pages groups (not buckets). Default 0.

Требуемый диапазон: `x >= 0`

#### Ответ

200

application/json

OK

groupBy

enum<string>

по умолчанию:deployment

обязательно

Aggregation key. none collapses every row into a single group. resource answers one group per kind: compute, storage and container_disk. deployment answers one group per deployment, with every release it ran; release answers each release a deployment ran apart.

Доступные опции: 

`deployment`, 

`user`, 

`gpuClass`, 

`resource`, 

`none`, 

`release`

granularity

enum<string>

по умолчанию:day

обязательно

Time-bucket size. none returns totals only (breakdown/totals), with an empty buckets array — no series to draw.

Доступные опции: 

`hour`, 

`day`, 

`week`, 

`month`, 

`none`

timezone

string

обязательно

The IANA zone actually used (the request's timezone, or UTC).

startingOn

string<date-time>

обязательно

endingBefore

string<date-time>

обязательно

groups

object[]

обязательно

The selected page of groups, in sort order.

Show child attributes

buckets

object[]

обязательно

Sparse: a period with no matching rows is omitted, not zero-filled. Only covers the groups on this page. Empty when granularity=none.

Show child attributes

breakdown

object[]

обязательно

Per-group totals for the groups on this page, with share.

Show child attributes

totalChargedMicroUsd

integer<int64>

обязательно

What the workspace was charged across every group in the filtered set, not just this page.

totalCredits

integer<int64>

обязательно

truncated

boolean

обязательно

True when more groups exist beyond this page (limit/offset).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/deploy/serverless-spend-grouped-and-bucketed.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/deploy/serverless-spend-grouped-and-bucketed)

[Public GPU and storage list prices](https://docs.comfy.org/ru/api-reference/deploy/public-gpu-and-storage-list-prices)[Stop a deployment](https://docs.comfy.org/ru/api-reference/deploy/stop-a-deployment)
