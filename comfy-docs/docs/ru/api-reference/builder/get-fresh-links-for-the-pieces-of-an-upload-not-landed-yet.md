---
url: https://docs.comfy.org/ru/api-reference/builder/get-fresh-links-for-the-pieces-of-an-upload-not-landed-yet/
title: Get fresh links for the pieces of an upload not landed yet - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:00.710975+00:00
---

# Get fresh links for the pieces of an upload not landed yet - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/get-fresh-links-for-the-pieces-of-an-upload-not-landed-yet/

Get fresh links for the pieces of an upload not landed yet

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/blobs/{id}/parts \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/blobs/{id}/parts"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/blobs/{id}/parts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/blobs/{id}/parts",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/blobs/{id}/parts"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/blobs/{id}/parts")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/blobs/{id}/parts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404

409
    
    
    {
      "blobId": "<string>",
      "parts": [
        {
          "partNumber": 123,
          "offsetBytes": 123,
          "sizeBytes": 123,
          "uploadUrl": "<string>",
          "expiresAt": "2023-11-07T05:31:56Z"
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

API Reference

# Get fresh links for the pieces of an upload not landed yet

Копировать страницуКопировать страницу

For an upload created with `parts: true`: answers a fresh link for every piece not yet stored, so an upload slower than one link’s expiry can go on. A piece already stored gets no link; its link was signed no-overwrite and the piece stays as it is. A refresh counts as use of the upload, so an upload resumed late is not removed as abandoned before it completes. Answers 409 UPLOAD_NOT_IN_PARTS for an upload created without `parts`, and 409 UPLOAD_COMPLETE once the pieces are joined.

Копировать страницуКопировать страницу

POST

/

v1

/

blobs

/

{id}

/

parts

Попробовать

Get fresh links for the pieces of an upload not landed yet

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/blobs/{id}/parts \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/blobs/{id}/parts"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.post(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'POST', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://platformapi.comfy.org/builder/v1/blobs/{id}/parts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/blobs/{id}/parts",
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
    
    	url := "https://platformapi.comfy.org/builder/v1/blobs/{id}/parts"
    
    	req, _ := http.NewRequest("POST", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/blobs/{id}/parts")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/blobs/{id}/parts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

404

409
    
    
    {
      "blobId": "<string>",
      "parts": [
        {
          "partNumber": 123,
          "offsetBytes": 123,
          "sizeBytes": 123,
          "uploadUrl": "<string>",
          "expiresAt": "2023-11-07T05:31:56Z"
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

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Параметры пути

id

string

обязательно

#### Ответ

200

application/json

OK

blobId

string

обязательно

parts

object[]

обязательно

A fresh link for each piece not stored yet, in order; empty when every piece is in.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/get-fresh-links-for-the-pieces-of-an-upload-not-landed-yet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/get-fresh-links-for-the-pieces-of-an-upload-not-landed-yet)

[Delete a private upload](https://docs.comfy.org/ru/api-reference/builder/delete-a-private-upload)[Join an upload's pieces into its one object](https://docs.comfy.org/ru/api-reference/builder/join-an-uploads-pieces-into-its-one-object)
