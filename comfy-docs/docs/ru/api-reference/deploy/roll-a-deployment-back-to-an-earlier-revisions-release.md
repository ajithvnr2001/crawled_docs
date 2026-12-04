---
url: https://docs.comfy.org/ru/api-reference/deploy/roll-a-deployment-back-to-an-earlier-revisions-release/
title: Roll a deployment back to an earlier revision's release - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:04.435623+00:00
---

# Roll a deployment back to an earlier revision's release - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/deploy/roll-a-deployment-back-to-an-earlier-revisions-release/

Roll a deployment back to an earlier revision's release

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "baseRevision": 123,
      "toRevision": 123
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback"
    
    payload = {
        "baseRevision": 123,
        "toRevision": 123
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
      body: JSON.stringify({baseRevision: 123, toRevision: 123})
    };
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'baseRevision' => 123,
        'toRevision' => 123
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback"
    
    	payload := strings.NewReader("{\n  \"baseRevision\": 123,\n  \"toRevision\": 123\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"baseRevision\": 123,\n  \"toRevision\": 123\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"baseRevision\": 123,\n  \"toRevision\": 123\n}"
    
    response = http.request(request)
    puts response.read_body

200

202

400

401

402

403

404

409

429

503
    
    
    {
      "id": "<string>",
      "revision": 123,
      "releaseId": "<string>",
      "kind": "<string>",
      "fromRevision": 123,
      "pendingUpdate": {
        "releaseId": "<string>",
        "baseRevision": 123,
        "status": "queued",
        "since": "2023-11-07T05:31:56Z",
        "instanceGroupId": "<string>",
        "computeConfig": {
          "gpuClass": "<string>",
          "region": "<string>",
          "min": 1,
          "max": 2,
          "keepWarmSeconds": 615,
          "startupArgs": [
            "<string>"
          ]
        },
        "kind": "<string>",
        "fromRevision": 123,
        "waitingForBuild": "<string>"
      }
    }
    
    
    {
      "id": "<string>",
      "revision": 123,
      "releaseId": "<string>",
      "kind": "<string>",
      "fromRevision": 123,
      "pendingUpdate": {
        "releaseId": "<string>",
        "baseRevision": 123,
        "status": "queued",
        "since": "2023-11-07T05:31:56Z",
        "instanceGroupId": "<string>",
        "computeConfig": {
          "gpuClass": "<string>",
          "region": "<string>",
          "min": 1,
          "max": 2,
          "keepWarmSeconds": 615,
          "startupArgs": [
            "<string>"
          ]
        },
        "kind": "<string>",
        "fromRevision": 123,
        "waitingForBuild": "<string>"
      }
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
      "reason": "no_credit_balance",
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
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

API Reference

# Roll a deployment back to an earlier revision's release

Копировать страницуКопировать страницу

Moves the deployment back to the release an earlier revision ran, the revision before the current one unless toRevision names another, so a second rollback undoes the first. The deployment keeps its id and address, and the new revision records kind rollback and the revision it restored in fromRevision. baseRevision is the revision the caller last read: once another change has moved the deployment past it the answer is a 409 STALE_REVISION, and while an update waits it is a 409 PENDING_UPDATE_EXISTS. A stored next-start compute request returns 409 COMPUTE_INTENT_EXISTS; finish it or edit back to the serving placement. A ready source with a failed compute target can roll back, canceling that failed request. A deployment at revision 1 has nothing to return to, a 409 NO_EARLIER_REVISION; a toRevision that is not an earlier revision is a 400; and a target whose release was deleted is a 409 RELEASE_DELETED. A target whose release is already current answers 200 at the current revision with nothing written. A ready copy of the release becomes current at once, a 200. A stopped or failed copy starts again, and a release whose copy is gone gets a new one, under the same credit and plan checks an update takes (402, 429); the 202 carries the pendingUpdate, of kind rollback, and the deployment moves once that copy is ready. A rollback sent again at the same base answers as the first did.

Копировать страницуКопировать страницу

POST

/

v1

/

deployments

/

{id}

/

rollback

Попробовать

Roll a deployment back to an earlier revision's release

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "baseRevision": 123,
      "toRevision": 123
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback"
    
    payload = {
        "baseRevision": 123,
        "toRevision": 123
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
      body: JSON.stringify({baseRevision: 123, toRevision: 123})
    };
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'baseRevision' => 123,
        'toRevision' => 123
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback"
    
    	payload := strings.NewReader("{\n  \"baseRevision\": 123,\n  \"toRevision\": 123\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"baseRevision\": 123,\n  \"toRevision\": 123\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}/rollback")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"baseRevision\": 123,\n  \"toRevision\": 123\n}"
    
    response = http.request(request)
    puts response.read_body

200

202

400

401

402

403

404

409

429

503
    
    
    {
      "id": "<string>",
      "revision": 123,
      "releaseId": "<string>",
      "kind": "<string>",
      "fromRevision": 123,
      "pendingUpdate": {
        "releaseId": "<string>",
        "baseRevision": 123,
        "status": "queued",
        "since": "2023-11-07T05:31:56Z",
        "instanceGroupId": "<string>",
        "computeConfig": {
          "gpuClass": "<string>",
          "region": "<string>",
          "min": 1,
          "max": 2,
          "keepWarmSeconds": 615,
          "startupArgs": [
            "<string>"
          ]
        },
        "kind": "<string>",
        "fromRevision": 123,
        "waitingForBuild": "<string>"
      }
    }
    
    
    {
      "id": "<string>",
      "revision": 123,
      "releaseId": "<string>",
      "kind": "<string>",
      "fromRevision": 123,
      "pendingUpdate": {
        "releaseId": "<string>",
        "baseRevision": 123,
        "status": "queued",
        "since": "2023-11-07T05:31:56Z",
        "instanceGroupId": "<string>",
        "computeConfig": {
          "gpuClass": "<string>",
          "region": "<string>",
          "min": 1,
          "max": 2,
          "keepWarmSeconds": 615,
          "startupArgs": [
            "<string>"
          ]
        },
        "kind": "<string>",
        "fromRevision": 123,
        "waitingForBuild": "<string>"
      }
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
      "reason": "no_credit_balance",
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

#### Параметры пути

id

string

обязательно

#### Тело

application/json

baseRevision

integer

обязательно

The revision the caller last read. The rollback is refused once another change has moved the deployment past it.

toRevision

integer

The earlier revision whose release to return to; the revision before the current one when omitted.

#### Ответ

200

application/json

The deployment runs the earlier revision's release now.

Where a rollback left the deployment.

id

string

обязательно

The deployment's id, which a rollback never changes.

revision

integer

обязательно

The deployment's current revision.

releaseId

string

обязательно

The release the deployment runs at that revision.

kind

string

обязательно

What made that revision: rollback, or, where the target release was already current, that revision's own kind. Open: clients tolerate values they do not know.

fromRevision

integer

The revision a rollback restored; absent on any other kind.

pendingUpdate

object | null

An update that waits for its release's running copy to be ready, or an unfinished cancellation of that copy. Cancellation keeps the original baseRevision and since so existing clients can retry stop/delete after dispatch failure. An unfinished cancellation reads failed, keeping its dismissal available even while the copy is stopping. Null after the move or cancellation finishes.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/deploy/roll-a-deployment-back-to-an-earlier-revisions-release.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/deploy/roll-a-deployment-back-to-an-earlier-revisions-release)

[Get a deployment's revision history](https://docs.comfy.org/ru/api-reference/deploy/get-a-deployments-revision-history)[Delete a release a deployment keeps](https://docs.comfy.org/ru/api-reference/deploy/delete-a-release-a-deployment-keeps)
