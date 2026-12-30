---
url: https://docs.comfy.org/ru/api-reference/v2/jobs/the-workflow-behind-a-job-—-authoring-version-if-verified-executed-graph-otherwise/
title: The workflow behind a job \u2014 authoring version if verified, executed graph otherwise - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-30T14:56:38.480727+00:00
---

# The workflow behind a job — authoring version if verified, executed graph otherwise - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/v2/jobs/the-workflow-behind-a-job-—-authoring-version-if-verified-executed-graph-otherwise/

The workflow behind a job — authoring version if verified, executed graph otherwise

cURL
    
    
    curl --request GET \
      --url http://127.0.0.1:8189/api/v2/jobs/{id}/workflow \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "http://127.0.0.1:8189/api/v2/jobs/{id}/workflow"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('http://127.0.0.1:8189/api/v2/jobs/{id}/workflow', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_PORT => "8189",
      CURLOPT_URL => "http://127.0.0.1:8189/api/v2/jobs/{id}/workflow",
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
    
    	url := "http://127.0.0.1:8189/api/v2/jobs/{id}/workflow"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("http://127.0.0.1:8189/api/v2/jobs/{id}/workflow")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("http://127.0.0.1:8189/api/v2/jobs/{id}/workflow")
    
    http = Net::HTTP.new(url.host, url.port)
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

429

500

503
    
    
    {
      "workflow": {},
      "format": "save",
      "cloud_workflow_id": "<string>",
      "workflow_version_id": "<string>",
      "pin": "<string>",
      "forked_from_workflow_id": "<string>",
      "forked_from_version_id": "<string>",
      "stored_graph": "<string>",
      "run_canvas": {}
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }

jobs

# The workflow behind a job — authoring version if verified, executed graph otherwise

Копировать страницуКопировать страницу

Returns the workflow behind a job. The response’s `format` field says which of two different shapes `workflow` is in:

  * `format: save` — the authoring workflow exactly as saved in the Comfy Cloud editor at the version the job named, including canvas layout and frontend-only nodes (e.g. Note nodes; Get/Set nodes not yet expanded). Returned only when Comfy Cloud checked that the editor canvas submitted with the job matched that saved version — see the “when you get which” note below. It is the saved version, not proof of what executed: use `format: api` for that.
  * `format: api` — the executed API-format prompt graph the job actually ran: frontend-only constructs are gone and Get/Set nodes are expanded. This is the same shape `POST /api/v2/jobs`’s `workflow` request field takes. `workflow` never includes the submission’s `extra_data`, which can carry a live credential.



Always branch on `format`, never assume one or the other — which shape comes back depends on how the job was submitted, not on anything the caller controls per-request.

A deliberate sub-resource, not a field on `GET /api/v2/jobs/{id}` — so the polling workhorse stays cheap and a caller pays for this only when it actually wants the workflow (for example, to recover what produced a given output).

Tied to the job record: this 404s under the same conditions `GET /api/v2/jobs/{id}` does (unknown or not yours) — there is no separate lifetime for the workflow, and `expires_at` does not end it. Account deletion is an exception: it clears the stored workflow of a job in a personal workspace the account occupies alone, while the job itself still answers `200`. This operation then answers `200` with `format: api` and an empty `workflow`, even if a saved version remains referenced. Comfy Cloud returns all lineage fields as null for these cleared workflows.

**When you get which:** a job only carries a pinned workflow version when it was submitted with that association. Jobs submitted directly through this v2 API (`POST /api/v2/jobs`) do not carry that association — v2 job submission has no version-linking fields yet — so they always get `format: api`. This is expected, not a bug: it will change once v2 submission grows the same version pinning.

`format: save` means the job named a saved version and Comfy Cloud checked that the canvas submitted with it matched that version. A job whose canvas was not checked (the check is not enabled for the workspace, or did not run) or did not match gets `format: api`. The check compares the editor canvas, not the API prompt that ran.

A job pinned to a version also falls back to `format: api` if that version, or the workflow it belongs to, is no longer readable by the caller — for example the caller deleted the workflow since the job ran. This is the same fallback as an unpinned job, and for the same reason: it is preferable to the alternative of erroring the whole request over data that is genuinely gone.

Копировать страницуКопировать страницу

GET

http://127.0.0.1:8189https://cloud.comfy.orghttps://{deployment}.run.comfy.app

/

api

/

v2

/

jobs

/

{id}

/

workflow

Попробовать

The workflow behind a job — authoring version if verified, executed graph otherwise

cURL
    
    
    curl --request GET \
      --url http://127.0.0.1:8189/api/v2/jobs/{id}/workflow \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "http://127.0.0.1:8189/api/v2/jobs/{id}/workflow"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('http://127.0.0.1:8189/api/v2/jobs/{id}/workflow', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_PORT => "8189",
      CURLOPT_URL => "http://127.0.0.1:8189/api/v2/jobs/{id}/workflow",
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
    
    	url := "http://127.0.0.1:8189/api/v2/jobs/{id}/workflow"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("http://127.0.0.1:8189/api/v2/jobs/{id}/workflow")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("http://127.0.0.1:8189/api/v2/jobs/{id}/workflow")
    
    http = Net::HTTP.new(url.host, url.port)
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

429

500

503
    
    
    {
      "workflow": {},
      "format": "save",
      "cloud_workflow_id": "<string>",
      "workflow_version_id": "<string>",
      "pin": "<string>",
      "forked_from_workflow_id": "<string>",
      "forked_from_version_id": "<string>",
      "stored_graph": "<string>",
      "run_canvas": {}
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }
    
    
    {
      "error": {
        "code": "invalid_workflow",
        "message": "Node 12 (KSampler): required input 'model' is not connected",
        "organization_id": "org_01HXYZEXAMPLE",
        "details": {
          "node_errors": {
            "12": {
              "class_type": "SomeCustomNode",
              "errors": [
                {
                  "type": "unknown_node_class",
                  "message": "this deployment's build does not contain the node class SomeCustomNode."
                }
              ]
            }
          },
          "unknown_node_classes": [
            "SomeCustomNode"
          ]
        }
      }
    }

#### Авторизации

Authorization

string

header

обязательно

`Authorization: Bearer <credential>`. The credential is one of: an account-scoped API key (`comfyui-…`), accepted on Cloud and serverless; a Comfy Cloud session JWT; or an OAuth access token issued for the Comfy Cloud resource. Which kinds a given deployment accepts is deployment configuration — an API key always works on Cloud and serverless, and a deployment that does not accept JWT bearers answers `401` with a message saying so. Self-hosted accepts unauthenticated requests by default and can be configured with a static bearer token.

#### Параметры пути

id

string

обязательно

#### Ответ

200

application/json

The workflow graph.

The workflow behind a job. See GET /api/v2/jobs/{id}/workflow's description for exactly when `format` is `save` vs `api`.

workflow

object

обязательно

The workflow, verbatim, in the shape `format` says.

format

enum<string>

обязательно

Discriminates the `workflow` field's shape. `save`: the original authoring workflow JSON, at the version pinned to the job. `api`: the executed API-format prompt graph.

Доступные опции: 

`save`, 

`api`

cloud_workflow_id

string | null

Comfy Cloud only. The saved workflow the job ran from, as checked at submit. Null when lineage is not enabled for the workspace, when not captured, or when the caller cannot read that workflow; then `workflow_version_id`, `pin`, `forked_from_workflow_id` and `forked_from_version_id` are null too. `stored_graph` and `run_canvas` do not follow this rule. All seven fields are null when account deletion cleared the job's workflow. Comfy Cloud always sends all seven of these fields; other surfaces may send them as null or leave them out, so treat a missing field as null.

workflow_version_id

string | null

The saved version the job ran from, as checked at submit.

pin

string | null

Whether the submitted canvas matched `workflow_version_id`: `verified`, `mismatch` or `none`. Open: clients tolerate unknown values.

forked_from_workflow_id

string | null

The workflow the job's workflow was copied from, if the caller can read it.

forked_from_version_id

string | null

The version the job's workflow was copied from, if the caller can read it.

stored_graph

string | null

Whether the stored executed graph is the one that ran: `intact` or `removed`. Follows the job's capture, not the caller's access to the saved workflow: the same value as the job's inputs read. Not yet computed on this route: always null for now. Open: clients tolerate unknown values.

run_canvas

object | null

Set when the canvas was checked (`pin` is not null) and the response is `format: api`; null otherwise, and when no canvas was submitted. It is the editor canvas submitted with the job, what ran, not a saved version: `extra_data.extra_pnginfo.workflow` only, the one part of `extra_data` this route ever returns; the rest can carry credentials.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/v2/jobs/the-workflow-behind-a-job-%E2%80%94-authoring-version-if-verified-executed-graph-otherwise.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/v2/jobs/the-workflow-behind-a-job-%E2%80%94-authoring-version-if-verified-executed-graph-otherwise)

[Job status (the polling workhorse)](https://docs.comfy.org/ru/api-reference/v2/jobs/job-status-the-polling-workhorse)[A job's recorded inputs and where each came from](https://docs.comfy.org/ru/api-reference/v2/jobs/a-jobs-recorded-inputs-and-where-each-came-from)
