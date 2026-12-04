---
url: https://docs.comfy.org/de/api-reference/deploy/get-a-deployments-status/
title: Get a deployment's status - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:48.012397+00:00
---

# Get a deployment's status - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/deploy/get-a-deployments-status/

Get a deployment's status

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
    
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
      "id": "<string>",
      "status": "queued",
      "releaseId": "<string>",
      "createdAt": "2023-11-07T05:31:56Z",
      "updatedAt": "2023-11-07T05:31:56Z",
      "projectId": "<string>",
      "name": "<string>",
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
      "requestedComputeConfig": {
        "gpuClass": "<string>",
        "region": "<string>",
        "min": 1,
        "max": 2,
        "keepWarmSeconds": 615,
        "startupArgs": [
          "<string>"
        ]
      },
      "editor": true,
      "endpointUrl": "<string>",
      "error": "<string>",
      "stopReason": "user",
      "serving": {
        "workers": {
          "idle": 123,
          "initializing": 123,
          "ready": 123,
          "running": 123,
          "throttled": 123,
          "unhealthy": 123
        },
        "capacity": {
          "ready": 123,
          "busy": 123,
          "starting": 123
        },
        "jobsInQueue": 123,
        "sampledAt": "2023-11-07T05:31:56Z"
      },
      "progress": {
        "step": "staging_models",
        "attempt": 123,
        "startedAt": "2023-11-07T05:31:56Z",
        "updatedAt": "2023-11-07T05:31:56Z",
        "modelsDone": 123,
        "modelsTotal": 123,
        "bytesDone": 123,
        "bytesTotal": 123,
        "bytesTotalIsFloor": true,
        "currentModel": "<string>",
        "bytesPerSecond": 123,
        "etaSeconds": 123,
        "placingModels": true
      },
      "waitingForBuild": "<string>",
      "revision": 123,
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
      },
      "releases": [
        {
          "releaseId": "<string>",
          "status": "queued",
          "current": true,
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
          "storageMonthlyCents": 123,
          "warmHourlyCents": 123
        }
      ],
      "addedModels": [
        {
          "id": "<string>",
          "type": "<string>",
          "filename": "<string>",
          "status": "adding",
          "sizeBytes": 123,
          "failure": "<string>"
        }
      ],
      "modelsAddEnabled": true,
      "deletedAt": "2023-11-07T05:31:56Z",
      "deletedBy": "<string>"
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

# Get a deployment's status

Seite kopierenSeite kopieren

Returns the deployment’s status, its endpoint URL once ready, and a sentence for the customer saying what went wrong if it failed. The UI polls this and stops once the status is final.

Seite kopierenSeite kopieren

GET

/

v1

/

deployments

/

{id}

Ausprobieren

Get a deployment's status

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/deployments/{id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/deployments/{id}",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
    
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
      "id": "<string>",
      "status": "queued",
      "releaseId": "<string>",
      "createdAt": "2023-11-07T05:31:56Z",
      "updatedAt": "2023-11-07T05:31:56Z",
      "projectId": "<string>",
      "name": "<string>",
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
      "requestedComputeConfig": {
        "gpuClass": "<string>",
        "region": "<string>",
        "min": 1,
        "max": 2,
        "keepWarmSeconds": 615,
        "startupArgs": [
          "<string>"
        ]
      },
      "editor": true,
      "endpointUrl": "<string>",
      "error": "<string>",
      "stopReason": "user",
      "serving": {
        "workers": {
          "idle": 123,
          "initializing": 123,
          "ready": 123,
          "running": 123,
          "throttled": 123,
          "unhealthy": 123
        },
        "capacity": {
          "ready": 123,
          "busy": 123,
          "starting": 123
        },
        "jobsInQueue": 123,
        "sampledAt": "2023-11-07T05:31:56Z"
      },
      "progress": {
        "step": "staging_models",
        "attempt": 123,
        "startedAt": "2023-11-07T05:31:56Z",
        "updatedAt": "2023-11-07T05:31:56Z",
        "modelsDone": 123,
        "modelsTotal": 123,
        "bytesDone": 123,
        "bytesTotal": 123,
        "bytesTotalIsFloor": true,
        "currentModel": "<string>",
        "bytesPerSecond": 123,
        "etaSeconds": 123,
        "placingModels": true
      },
      "waitingForBuild": "<string>",
      "revision": 123,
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
      },
      "releases": [
        {
          "releaseId": "<string>",
          "status": "queued",
          "current": true,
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
          "storageMonthlyCents": 123,
          "warmHourlyCents": 123
        }
      ],
      "addedModels": [
        {
          "id": "<string>",
          "type": "<string>",
          "filename": "<string>",
          "status": "adding",
          "sizeBytes": 123,
          "failure": "<string>"
        }
      ],
      "modelsAddEnabled": true,
      "deletedAt": "2023-11-07T05:31:56Z",
      "deletedBy": "<string>"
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

#### Autorisierungen

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

erforderlich

A workspace-scoped Cloud JWT.

#### Pfadparameter

id

string

erforderlich

#### Abfrageparameter

picked

boolean

Set by the Cloud editor's backend when a person picks this deployment or makes it the workspace default; the pick is remembered only when the request comes on the token the editor's backend mints for that pick, and ignored from any other caller. Has no effect on the answer.

#### Antwort

200

application/json

OK

id

string

erforderlich

status

enum<string>

erforderlich

Lifecycle state. unhealthy is a recoverable post-ready state: the deployment was serving but its endpoint degraded or vanished, and the control plane will move it back to ready if it recovers. stop_failed means a stop ran but could not release the compute, so the deployment may still be holding (and billing for) its endpoint; it is not terminal, and stopping it again retries the release. stopped and failed are terminal.

Verfügbare Optionen: 

`queued`, 

`provisioning`, 

`starting`, 

`ready`, 

`unhealthy`, 

`stopping`, 

`stop_failed`, 

`stopped`, 

`failed`

releaseId

string

erforderlich

The cut release this deployment runs.

createdAt

string<date-time>

erforderlich

updatedAt

string<date-time>

erforderlich

projectId

string

The project the deployment belongs to, set when it is created and never changed. Absent for a deployment in the workspace's default project. It says where the deployment's runs and spend are counted, not what the caller may do to it.

name

string | null

The deployment's name, unique among its build's live deployments; null on a deployment created before names until it is given one.

computeConfig

object

The requested serverless shape. The endpoint autoscales between min and max workers on demand (min 0 scales to zero when idle). region names where the deployment runs, at any level the catalog lists: the endpoint and its network volume stay bound to that placement. Changing GPU class or region creates a separate copy while preserving the deployment id and URL. Deployment reads report serving settings while ready; stopped/failed reads report accepted next-start settings when a compute request is stored.

Show child attributes

requestedComputeConfig

object

Target compute requested by a pending move or stored for the next start. Absent after cutover or cancellation. While the source is ready, computeConfig remains its serving settings until cutover. A stopped or failed deployment also exposes its next-start settings in computeConfig.

Show child attributes

editor

boolean

Whether the deployment keeps a CPU server answering its custom nodes' own routes in the editor. Answered on a read, a rename and an editor change; absent on the answer to a create or a compute edit.

endpointUrl

string | null

The live endpoint once the deployment is ready; null otherwise.

error

string | null

A sentence for the customer saying what went wrong and what to do: why the deployment failed when the status is failed, or that the last stop did not finish and should be retried when the status is stop_failed; null otherwise. It never carries the GPU provider's own error, and is not meant to be parsed.

stopReason

enum<string> | null

Why the deployment was stopped, set when the status is stopped: user (explicit stop), credits (out of funds), or policy (spend gate). Lets the UI show an involuntary credit stop differently from a user stop. Null when the deployment was never stopped or was started again.

Verfügbare Optionen: 

`user`, 

`credits`, 

`policy`

serving

object | null

What the deployment's compute is actually doing right now, as of the last control-plane sample. Descriptive only: status is the lifecycle signal and is never derived from these counts, so a sample that looks healthy beside an unhealthy status is the two answering different questions rather than a disagreement. Present once the control plane has sampled this deployment's current compute, which usually happens within a sampling interval of that compute appearing, so a booting deployment can show workers coming up. A stopped deployment keeps its last sample rather than clearing it, and so does a deleted one. Null before that first sample, and for the whole life of a deployment on a GPU provider that is not sampled where it runs. Null again once a deployment fails, or once it is started again, which discards the sample taken before it. The counts are a snapshot, not a time series, and can be stale: a deployment whose endpoint stopped answering keeps its last sample, so read sampledAt and age it out rather than trusting counts of unknown vintage.

Show child attributes

progress

object | null

Where a deployment that is coming up has got to, as of updatedAt. Present while the status is provisioning or starting and null otherwise: a ready deployment has none, and neither has a stopped or failed one. Descriptive only: status is the lifecycle signal, and the events timeline is the history of what finished, where this is the one object that says what is happening now. It is rewritten every few seconds in every step, the two that count nothing included, so poll the deployment to follow it. The writes are best-effort and never hold a deploy up, so a sample can be missed; read updatedAt and treat an old one as stale rather than as a deploy that stopped. The byte counts, the rate and the time left are present only while step is staging_models. Staging that is retried starts a new attempt and counts again from what is already in place, so bytesDone can fall between two reads that straddle a retry.

Show child attributes

waitingForBuild

string

The release whose build this deployment waits for before it starts. Present only while the status is queued for that build; absent otherwise. Answered on a read and a move.

revision

integer | null

The deployment's current revision, 1 at its create and one more per update. Answered on a read and a move; absent on the answer to a compute edit, and for a deployment with no record or whose serving copy is gone.

pendingUpdate

object | null

An update that waits for its release's running copy to be ready, or an unfinished cancellation of that copy. Cancellation keeps the original baseRevision and since so existing clients can retry stop/delete after dispatch failure. An unfinished cancellation reads failed, keeping its dismissal available even while the copy is stopping. Null after the move or cancellation finishes.

Show child attributes

releases

object[]

Every release the deployment runs a copy of, the one it serves, each it keeps from an earlier update and one an update waits on, with what each costs. Answered on a read of one deployment.

Show child attributes

addedModels

object[]

The model files added straight to the deployment, as the models route lists them. Answered on a read of one deployment that has any, and absent where it has none.

Show child attributes

modelsAddEnabled

boolean

Always true on a read of one deployment, as the models route's addEnabled. Not whether this deployment can take the file now, and not whether a file can be removed.

deletedAt

string<date-time> | null

When this deployment was deleted, stamped once its compute was released; null while it is live. A deleted deployment is kept rather than removed, so it stays listed and fetchable as the record of what was deleted, keeping the status its release settled it at (normally stopped). It cannot be started again.

deletedBy

string | null

The user who deleted it, so a deleted deployment carries who and not only when. Null while it is live, and null when the delete had no acting user behind it.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/deploy/get-a-deployments-status.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/deploy/get-a-deployments-status)

[Create a deployment](https://docs.comfy.org/de/api-reference/deploy/create-a-deployment)[Delete a deployment](https://docs.comfy.org/de/api-reference/deploy/delete-a-deployment)
