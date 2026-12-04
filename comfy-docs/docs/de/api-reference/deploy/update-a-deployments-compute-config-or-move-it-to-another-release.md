---
url: https://docs.comfy.org/de/api-reference/deploy/update-a-deployments-compute-config-or-move-it-to-another-release/
title: Update a deployment's compute config, or move it to another release - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:49.538373+00:00
---

# Update a deployment's compute config, or move it to another release - ComfyUI

> Source: https://docs.comfy.org/de/api-reference/deploy/update-a-deployments-compute-config-or-move-it-to-another-release/

Update a deployment's compute config, or move it to another release

cURL
    
    
    curl --request PATCH \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id} \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "editor": true,
      "name": "<string>",
      "baseRevision": 123,
      "releaseId": "<string>",
      "fromDeploymentId": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    payload = {
        "editor": True,
        "name": "<string>",
        "baseRevision": 123,
        "releaseId": "<string>",
        "fromDeploymentId": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.patch(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PATCH',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({
        editor: true,
        name: '<string>',
        baseRevision: 123,
        releaseId: '<string>',
        fromDeploymentId: '<string>'
      })
    };
    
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
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => json_encode([
        'editor' => true,
        'name' => '<string>',
        'baseRevision' => 123,
        'releaseId' => '<string>',
        'fromDeploymentId' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    	payload := strings.NewReader("{\n  \"editor\": true,\n  \"name\": \"<string>\",\n  \"baseRevision\": 123,\n  \"releaseId\": \"<string>\",\n  \"fromDeploymentId\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("PATCH", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.patch("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"editor\": true,\n  \"name\": \"<string>\",\n  \"baseRevision\": 123,\n  \"releaseId\": \"<string>\",\n  \"fromDeploymentId\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Patch.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"editor\": true,\n  \"name\": \"<string>\",\n  \"baseRevision\": 123,\n  \"releaseId\": \"<string>\",\n  \"fromDeploymentId\": \"<string>\"\n}"
    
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

# Update a deployment's compute config, or move it to another release

Seite kopierenSeite kopieren

Adjusts the serverless shape (GPU class, region, min/max workers) of an existing deployment, or, with baseRevision, moves it to another release of its build without changing its id or address. A body with baseRevision moves the deployment to releaseId, or to the release fromDeploymentId currently runs, once that release is running for it. The deployment must still be at baseRevision, or the request is a 409 STALE_REVISION; one update waits at a time, so a second is a 409 PENDING_UPDATE_EXISTS. A release already current answers 200 with nothing changed, and a release the deployment still runs from an earlier revision answers 200 at the next revision at once. Otherwise a new running copy starts under the same credit and plan checks a create takes, the active-deployment limit aside, which a running deployment already fits, and the 202 carries the pendingUpdate it waits as; the deployment moves once that copy is ready, and a repeat of the same update answers the same 202. A release of another build is a 400 RELEASE_NOT_IN_BUILD, naming both a release and a source deployment is a 400 RELEASE_AND_SOURCE_BOTH, and a move with no baseRevision, or with computeConfig beside it, is a 400 INVALID_REQUEST. A body with only name renames the deployment: the 200 body is the deployment under its new name, and nothing else about it changes. A name a live deployment of the same build already holds is a 409 NAME_TAKEN, a malformed one a 400 INVALID_NAME, and name beside any other field a 400 INVALID_REQUEST. A deployment with no build cannot take a name, a 409 CONFLICT. A body with computeConfig and no baseRevision edits the copy the deployment currently runs, as follows. A ready deployment applies min/max worker changes in place and returns 200. Changing GPU class or region provisions a separate target copy, selected by the compute catalog, and returns 202 with pendingUpdate. The original id and URL stay unchanged. computeConfig stays on the source until cutover; requestedComputeConfig shows the target. Identical pending requests return the same target, conflicting requests return 409, and a repeat after success applies the bounds in place and returns 200. Unsupported pairs return 400; target spend and capacity limits return 402. Failure keeps the source serving. A stopped/failed placement edit stores requestedComputeConfig without provisioning or changing retained provider ownership. Its computeConfig also reports these next-start settings so later edits preserve them. Explicit start creates a separate target and moves the same id/URL once it is ready. An edit matching the serving GPU and region cancels an unstarted or failed compute request and applies its settings in place. A release change or rollback with an unstarted compute request returns 409 COMPUTE_INTENT_EXISTS; complete it or edit back to the serving placement first. A ready source whose compute target failed can change release or roll back; that admission cancels the failed request atomically. Editing an in-flight deployment is a 409. Raising either worker bound is subject to two independent 402s, told apart by the body’s reason: on a ready deployment it commits paid compute immediately, so the spend gate applies (reason spend_blocked); on any status it is also subject to the same plan-limits gate a create and a start apply (reason no_credit_balance) — on a stopped/failed deployment this only stores a bound a later start would separately refuse for the same reason, so the edit 402s here rather than commit dead weight.

Seite kopierenSeite kopieren

PATCH

/

v1

/

deployments

/

{id}

Ausprobieren

Update a deployment's compute config, or move it to another release

cURL
    
    
    curl --request PATCH \
      --url https://platformapi.comfy.org/deploy/v1/deployments/{id} \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "editor": true,
      "name": "<string>",
      "baseRevision": 123,
      "releaseId": "<string>",
      "fromDeploymentId": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    payload = {
        "editor": True,
        "name": "<string>",
        "baseRevision": 123,
        "releaseId": "<string>",
        "fromDeploymentId": "<string>"
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.patch(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PATCH',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({
        editor: true,
        name: '<string>',
        baseRevision: 123,
        releaseId: '<string>',
        fromDeploymentId: '<string>'
      })
    };
    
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
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => json_encode([
        'editor' => true,
        'name' => '<string>',
        'baseRevision' => 123,
        'releaseId' => '<string>',
        'fromDeploymentId' => '<string>'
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/deployments/{id}"
    
    	payload := strings.NewReader("{\n  \"editor\": true,\n  \"name\": \"<string>\",\n  \"baseRevision\": 123,\n  \"releaseId\": \"<string>\",\n  \"fromDeploymentId\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("PATCH", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.patch("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"editor\": true,\n  \"name\": \"<string>\",\n  \"baseRevision\": 123,\n  \"releaseId\": \"<string>\",\n  \"fromDeploymentId\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/deployments/{id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Patch.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"editor\": true,\n  \"name\": \"<string>\",\n  \"baseRevision\": 123,\n  \"releaseId\": \"<string>\",\n  \"fromDeploymentId\": \"<string>\"\n}"
    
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

#### Body

application/json

Either computeConfig alone, which edits worker bounds in place (200), moves ready GPU/location to a separate copy (202), or stores stopped/failed target intent until explicit start (200), baseRevision with releaseId or fromDeploymentId, which moves the deployment to another release of its build, name alone, which renames it, or editor alone or with a move, which turns the deployment's editor CPU server on or off.

editor

boolean

Turns the deployment's editor CPU server on (true) or off (false). Alone it answers 200 and touches no compute; with a move the value carries to the deployment the new copy serves.

name

string

The deployment's name, unique among its build's live deployments: 1 to 40 of a-z, 0-9 and -, starting and ending with a letter or a digit and never with dep-, so no name reads as an id.

Required string length: `1 - 40`

Pattern: `^[a-z0-9]([a-z0-9-]{0,38}[a-z0-9])?$`

computeConfig

object

The requested serverless shape. The endpoint autoscales between min and max workers on demand (min 0 scales to zero when idle). region names where the deployment runs, at any level the catalog lists: the endpoint and its network volume stay bound to that placement. Changing GPU class or region creates a separate copy while preserving the deployment id and URL. Deployment reads report serving settings while ready; stopped/failed reads report accepted next-start settings when a compute request is stored.

Show child attributes

baseRevision

integer

The revision the caller last read. The update is refused once another change has moved the deployment past it.

releaseId

string

A release of the deployment's build to move to.

fromDeploymentId

string

Another deployment of the same build in the workspace, whose current release this deployment moves to, on a running copy of its own.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/api-reference/deploy/update-a-deployments-compute-config-or-move-it-to-another-release.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/api-reference/deploy/update-a-deployments-compute-config-or-move-it-to-another-release)

[Delete a deployment](https://docs.comfy.org/de/api-reference/deploy/delete-a-deployment)[Get a deployment's status timeline](https://docs.comfy.org/de/api-reference/deploy/get-a-deployments-status-timeline)
