---
url: https://docs.comfy.org/ru/api-reference/v2/assets/where-an-asset-came-from-one-step-back/
title: Where an asset came from, one step back - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-23T14:43:30.404949+00:00
---

# Where an asset came from, one step back - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/v2/assets/where-an-asset-came-from-one-step-back/

Where an asset came from, one step back

cURL
    
    
    curl --request GET \
      --url http://127.0.0.1:8189/api/v2/assets/{id}/lineage \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "http://127.0.0.1:8189/api/v2/assets/{id}/lineage"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('http://127.0.0.1:8189/api/v2/assets/{id}/lineage', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_PORT => "8189",
      CURLOPT_URL => "http://127.0.0.1:8189/api/v2/assets/{id}/lineage",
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
    
    	url := "http://127.0.0.1:8189/api/v2/assets/{id}/lineage"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("http://127.0.0.1:8189/api/v2/assets/{id}/lineage")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("http://127.0.0.1:8189/api/v2/assets/{id}/lineage")
    
    http = Net::HTTP.new(url.host, url.port)
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

429

500

501

default
    
    
    {
      "asset": {
        "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
        "hash": "<string>",
        "edit": {
          "via": "<string>",
          "claimed": true
        },
        "sources": [
          {
            "asset_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
            "job_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a"
          }
        ],
        "sources_truncated": true
      },
      "job": {
        "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
        "create_time": "2023-11-07T05:31:56Z",
        "status": "<string>",
        "run_by": {
          "id": "<string>",
          "name": "<string>"
        }
      },
      "capture": {
        "cloud_workflow_id": "<string>",
        "workflow_version_id": "<string>",
        "workflow_name": "<string>",
        "version": 123,
        "pin": "<string>",
        "forked_from_workflow_id": "<string>",
        "forked_from_version_id": "<string>"
      },
      "inputs_recorded": true,
      "inputs_complete": true,
      "stored_graph": "<string>",
      "inputs": [
        {
          "node_id": "<string>",
          "slot": "<string>",
          "item_index": 123,
          "state": "<string>",
          "via": "<string>",
          "match": "<string>",
          "digest": "<string>",
          "asset_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
          "reason": "<string>",
          "groups": [
            {
              "count": 123,
              "asset_ids": [
                "3c90c3cc-0d44-4b50-8888-8dd25736052a"
              ],
              "sources": [
                {
                  "asset_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
                  "job_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a"
                }
              ],
              "sources_truncated": true,
              "edit": {
                "via": "<string>",
                "claimed": true
              }
            }
          ],
          "truncated": true,
          "slot_ref": "<string>"
        }
      ]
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

assets

# Where an asset came from, one step back

Копировать страницуКопировать страницу

Comfy Cloud only. Returns the asset, its producing job and that job’s workflow capture, and each recorded input slot with its `state`, the matched record and the readable records it may have been made from. One step back per call; follow a source’s job to go further. Lineage is enabled per workspace: where it is not enabled, this route answers `404` `asset_not_found`, the same as an unknown asset.

A job the caller cannot read is `job: null` with no capture or inputs. Missing and restricted inputs both read `unavailable`, so a caller never learns that a record it cannot read exists. Every enum in the body (`state`, `via`, `match`, `pin`, `reason`, `stored_graph`) is open: clients tolerate unknown values, and render an unknown `state` as `unavailable`.

Копировать страницуКопировать страницу

GET

http://127.0.0.1:8189https://cloud.comfy.orghttps://{deployment}.run.comfy.app

/

api

/

v2

/

assets

/

{id}

/

lineage

Попробовать

Where an asset came from, one step back

cURL
    
    
    curl --request GET \
      --url http://127.0.0.1:8189/api/v2/assets/{id}/lineage \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "http://127.0.0.1:8189/api/v2/assets/{id}/lineage"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('http://127.0.0.1:8189/api/v2/assets/{id}/lineage', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_PORT => "8189",
      CURLOPT_URL => "http://127.0.0.1:8189/api/v2/assets/{id}/lineage",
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
    
    	url := "http://127.0.0.1:8189/api/v2/assets/{id}/lineage"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("http://127.0.0.1:8189/api/v2/assets/{id}/lineage")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("http://127.0.0.1:8189/api/v2/assets/{id}/lineage")
    
    http = Net::HTTP.new(url.host, url.port)
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

429

500

501

default
    
    
    {
      "asset": {
        "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
        "hash": "<string>",
        "edit": {
          "via": "<string>",
          "claimed": true
        },
        "sources": [
          {
            "asset_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
            "job_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a"
          }
        ],
        "sources_truncated": true
      },
      "job": {
        "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
        "create_time": "2023-11-07T05:31:56Z",
        "status": "<string>",
        "run_by": {
          "id": "<string>",
          "name": "<string>"
        }
      },
      "capture": {
        "cloud_workflow_id": "<string>",
        "workflow_version_id": "<string>",
        "workflow_name": "<string>",
        "version": 123,
        "pin": "<string>",
        "forked_from_workflow_id": "<string>",
        "forked_from_version_id": "<string>"
      },
      "inputs_recorded": true,
      "inputs_complete": true,
      "stored_graph": "<string>",
      "inputs": [
        {
          "node_id": "<string>",
          "slot": "<string>",
          "item_index": 123,
          "state": "<string>",
          "via": "<string>",
          "match": "<string>",
          "digest": "<string>",
          "asset_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
          "reason": "<string>",
          "groups": [
            {
              "count": 123,
              "asset_ids": [
                "3c90c3cc-0d44-4b50-8888-8dd25736052a"
              ],
              "sources": [
                {
                  "asset_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
                  "job_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a"
                }
              ],
              "sources_truncated": true,
              "edit": {
                "via": "<string>",
                "claimed": true
              }
            }
          ],
          "truncated": true,
          "slot_ref": "<string>"
        }
      ]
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

The asset's lineage.

An asset's lineage, one step back. With `job: null`, `capture` is null, `inputs` is empty, `inputs_recorded` and `inputs_complete` are false and `stored_graph` is null.

asset

object

обязательно

Show child attributes

job

object | null

обязательно

The producing job. Null when there is none or the caller cannot read it; the two look the same on purpose.

Show child attributes

capture

object | null

обязательно

The saved workflow the job ran from, as checked at submit. Null when the job has no capture. When the caller cannot read the linked saved workflow, or it was deleted, every field is null, `pin` included. A job linked to no saved workflow returns only `pin: none` set.

Show child attributes

inputs_recorded

boolean

обязательно

As on `JobInputsResponse`.

inputs_complete

boolean

обязательно

As on `JobInputsResponse`.

stored_graph

string | null

обязательно

As on `JobInputsResponse`.

inputs

object[]

обязательно

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/v2/assets/where-an-asset-came-from-one-step-back.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/v2/assets/where-an-asset-came-from-one-step-back)

[Asset bytes](https://docs.comfy.org/ru/api-reference/v2/assets/asset-bytes)[More possible sources for one input slot](https://docs.comfy.org/ru/api-reference/v2/assets/more-possible-sources-for-one-input-slot)
