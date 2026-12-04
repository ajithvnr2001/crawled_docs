---
url: https://docs.comfy.org/ru/api-reference/deploy/locations-a-deployment-can-run-in-the-gpus-sold-there-and-storage-pricing/
title: Locations a deployment can run in, the GPUs sold there, and storage pricing - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:03.632984+00:00
---

# Locations a deployment can run in, the GPUs sold there, and storage pricing - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/deploy/locations-a-deployment-can-run-in-the-gpus-sold-there-and-storage-pricing/

Locations a deployment can run in, the GPUs sold there, and storage pricing

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/compute-catalog \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/compute-catalog"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/compute-catalog', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/compute-catalog",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/compute-catalog"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/compute-catalog")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/compute-catalog")
    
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
      "regions": [
        {
          "region": "<string>",
          "label": "<string>",
          "gpus": [
            {
              "gpuClass": "<string>",
              "label": "<string>",
              "vramGb": 123,
              "availability": "<string>",
              "status": "at_capacity",
              "pricePerHourUsd": 123,
              "creditsPerHour": 123
            }
          ],
          "level": "<string>",
          "parent": "<string>"
        }
      ],
      "requestable": [
        {
          "gpuClass": "<string>",
          "label": "<string>",
          "vramGb": 123,
          "availability": "<string>",
          "status": "at_capacity",
          "pricePerHourUsd": 123,
          "creditsPerHour": 123
        }
      ],
      "storage": [
        {
          "storageType": "<string>",
          "label": "<string>",
          "pricePerGbMonthUsd": 123,
          "creditsPerGbMonth": 123
        }
      ]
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

# Locations a deployment can run in, the GPUs sold there, and storage pricing

Копировать страницуКопировать страницу

Our own list of locations and the GPU classes sold in each. Locations form a tree — today anywhere, then a continent, a country, a region and a datacenter, and the set of levels is open — and a deployment may name ANY node of it, at any level. By default only the datacenters are listed, and levels=all returns the whole tree. A continent or a region row carries what is sold anywhere inside it, priced as pricePerHourUsd describes and with no stock hint, since a stock hint belongs to one provider in one datacenter. A location nothing is sold in, anywhere beneath it, is absent. The compute provider decides none of this: it is asked only what stock it currently has, so a failed provider read costs the availability hints and nothing else. Briefly cached.

The answer varies by workspace. A GPU class closed to new deployments in the caller’s workspace keeps its rows but carries status at_capacity on each row no other provider serves it at (GpuInfo.status), so one workspace’s answer must not be reused for another.

Also carries the storage display rates, so a picker can price a deployment’s storage from the same call it prices its GPU from.

Копировать страницуКопировать страницу

GET

/

v1

/

compute-catalog

Попробовать

Locations a deployment can run in, the GPUs sold there, and storage pricing

cURL
    
    
    curl --request GET \
      --url https://platformapi.comfy.org/deploy/v1/compute-catalog \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/deploy/v1/compute-catalog"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/deploy/v1/compute-catalog', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/deploy/v1/compute-catalog",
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
    
    	url := "https://platformapi.comfy.org/deploy/v1/compute-catalog"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://platformapi.comfy.org/deploy/v1/compute-catalog")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/deploy/v1/compute-catalog")
    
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
      "regions": [
        {
          "region": "<string>",
          "label": "<string>",
          "gpus": [
            {
              "gpuClass": "<string>",
              "label": "<string>",
              "vramGb": 123,
              "availability": "<string>",
              "status": "at_capacity",
              "pricePerHourUsd": 123,
              "creditsPerHour": 123
            }
          ],
          "level": "<string>",
          "parent": "<string>"
        }
      ],
      "requestable": [
        {
          "gpuClass": "<string>",
          "label": "<string>",
          "vramGb": 123,
          "availability": "<string>",
          "status": "at_capacity",
          "pricePerHourUsd": 123,
          "creditsPerHour": 123
        }
      ],
      "storage": [
        {
          "storageType": "<string>",
          "label": "<string>",
          "pricePerGbMonthUsd": 123,
          "creditsPerGbMonth": 123
        }
      ]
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

levels

string

Which levels of the location tree to list. "all", in any case, returns every level, each row carrying its level and its parent. Absent returns the datacenters alone with neither field, which is what a client written before the tree existed expects. Any other value is a 400: silently answering it with the flat shape reads to a client as a service too old to have the tree at all.

#### Ответ

200

application/json

OK

regions

object[]

обязательно

Locations a deployment can be created in, and the GPUs sold in each, in tree order. Datacenters alone unless the request asked for all levels, in which case a continent and a region come before the datacenters under them. A location that sells nothing anywhere beneath it is absent, so every parent names a row that is here.

Show child attributes

requestable

object[]

GPU classes the catalog names that no location is serving right now, listed without a location so a client can record interest in them. A deployment naming one is refused, and they carry no price, nothing being on sale to quote. Always present, an empty array included: read the field's presence, not its length, since it is the statement that the menu was narrowed deliberately rather than arriving short by accident.

Show child attributes

storage

object[]

Display pricing for storage, in published-table order. Provider independent and served even when the GPU catalog is empty, since the rates are static. Absent only when the service could not load its storage rates.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/deploy/locations-a-deployment-can-run-in-the-gpus-sold-there-and-storage-pricing.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/deploy/locations-a-deployment-can-run-in-the-gpus-sold-there-and-storage-pricing)

[How long a deployment of a release would take to come up](https://docs.comfy.org/ru/api-reference/deploy/how-long-a-deployment-of-a-release-would-take-to-come-up)[Public GPU and storage list prices](https://docs.comfy.org/ru/api-reference/deploy/public-gpu-and-storage-list-prices)
