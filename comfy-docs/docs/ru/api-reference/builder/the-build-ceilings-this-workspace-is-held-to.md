---
url: https://docs.comfy.org/ru/api-reference/builder/the-build-ceilings-this-workspace-is-held-to/
title: The build ceilings this workspace is held to - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:02.443441+00:00
---

# The build ceilings this workspace is held to - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/the-build-ceilings-this-workspace-is-held-to/

The build ceilings this workspace is held to

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/limits \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/limits"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/limits', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/limits",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/limits"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/limits")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/limits")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

402
    
    
    {
      "maxRunningBuilds": 50,
      "used": {
        "builds": 3,
        "runningBuilds": 1,
        "totalReleases": 3
      },
      "maxBuilds": 50,
      "maxTotalReleases": 5
    }
    
    
    {
      "error": "<string>",
      "reason": "no_credit_balance",
      "message": "<string>"
    }

API Reference

# The build ceilings this workspace is held to

Копировать страницуКопировать страницу

The caps the caller’s workspace is actually held to right now, resolved through the same gate a create and a cut run, so a number reported here is the number those refuse at. Every cap is raisable per workspace, so a client must read them rather than hold its own copy.

A cap that does not apply is absent from the response, which is the normal answer for a workspace billing did not resolve: it may keep any number of builds, and its running-build cap is a fixed default rather than the configured one. An absent cap is a statement about enforcement as it stands right now, including while a billing check is failing open; a request the client could not complete is not, and a client that got no response shows nothing rather than inferring an absent cap.

Beside the caps, used carries what the workspace holds against each one, counted by the query the create and the cut compare to the cap, so a client can show “3 of 20”. It is present on every 200, including when a cap is absent.

A workspace an operator blocked is refused here with 402, exactly as a create and a cut refuse it, because no count is what stops it and reporting one would name a ceiling that governs nothing. A workspace with no credit is not refused; it is held to the Standard plan’s caps.

Копировать страницуКопировать страницу

GET

/

v1

/

limits

Попробовать

The build ceilings this workspace is held to

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/builder/v1/limits \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/limits"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/limits', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/limits",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/limits"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/builder/v1/limits")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/limits")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

402
    
    
    {
      "maxRunningBuilds": 50,
      "used": {
        "builds": 3,
        "runningBuilds": 1,
        "totalReleases": 3
      },
      "maxBuilds": 50,
      "maxTotalReleases": 5
    }
    
    
    {
      "error": "<string>",
      "reason": "no_credit_balance",
      "message": "<string>"
    }

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Ответ

200

application/json

OK

The build ceilings a workspace is held to. An absent optional field means no ceiling of that kind applies rather than that the value is unknown: a client that could not reach this route knows nothing and shows nothing, while one that read an absent field knows the cap is off.

maxRunningBuilds

integer

обязательно

How many of the workspace's releases may be building at once, which is what a cut is refused on -- not how many builds it may keep, which is maxBuilds. Always present, because a cut is capped on every path. Where billing resolves the workspace, with or without credit, it is the configured number, the same on every plan. Where billing does not resolve it, a fixed default applies instead, which a per-workspace build cap can only lower.

Пример:

`50`

used

object

обязательно

How much of each cap the workspace holds right now, counted by the same query the create and the cut compare to the cap, so once used.totalReleases reaches maxTotalReleases a cut that would make a new build version is refused. An identical re-cut of a definition that already has a build version is answered with that version before any cap is checked, so it is accepted even at the cap. Always present, every count included, even where the cap beside it is absent: an absent cap means no ceiling, not that nothing is counted.

Show child attributes

maxBuilds

integer

How many builds the workspace may keep at once. Deleting one frees a slot. The same number on every plan: a build is a definition and costs nothing to keep, so plans differ on releases, not builds. Absent when billing could not resolve the workspace and no build cap has been turned on for it, which is when a create applies no count cap at all.

Пример:

`50`

maxTotalReleases

integer

How many build versions the workspace may hold, counting every status. A build version costs to keep whether or not anything deploys it, which is what this bounds; maxRunningBuilds bounds concurrent building instead. The number is the workspace's plan's own where the plan has one (Standard and Creator 5, Pro 10, Team 40), and the deployment's default for any other plan. Comfy can also save a number from 1 to 100 for one workspace, which replaces the one above from its next request; a saved number outside that range is ignored. A workspace Comfy has set a number for in code gets that number or the one above, whichever is higher. Enforced wherever it is present, whether or not billing resolves the workspace. Deleted build versions do not count, so a workspace that reaches this number makes room by deleting one, or by moving to a plan with a higher one. Absent means no ceiling, the same way an absent maxBuilds does, which is what a deployment that has set the cap to zero reports. That zero turns the cap off for every workspace, including one with its own number.

Пример:

`5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/the-build-ceilings-this-workspace-is-held-to.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/the-build-ceilings-this-workspace-is-held-to)

[List the build targets a release can be cut for](https://docs.comfy.org/ru/api-reference/builder/list-the-build-targets-a-release-can-be-cut-for)[List the workspace's builds](https://docs.comfy.org/ru/api-reference/builder/list-the-workspaces-builds)
