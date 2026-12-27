---
url: https://docs.comfy.org/ru/api-reference/builder/get-a-scoped-upload-url-for-private-content/
title: Get a scoped upload URL for private content - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:17:46.031494+00:00
---

# Get a scoped upload URL for private content - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/builder/get-a-scoped-upload-url-for-private-content/

Get a scoped upload URL for private content

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/blobs \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "filename": "<string>",
      "sizeBytes": 123,
      "sha256": "<string>",
      "blake3": "<string>",
      "reuse": true,
      "parts": false
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/blobs"
    
    payload = {
        "filename": "<string>",
        "sizeBytes": 123,
        "sha256": "<string>",
        "blake3": "<string>",
        "reuse": True,
        "parts": False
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
      body: JSON.stringify({
        filename: '<string>',
        sizeBytes: 123,
        sha256: '<string>',
        blake3: '<string>',
        reuse: true,
        parts: false
      })
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/blobs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/blobs",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'filename' => '<string>',
        'sizeBytes' => 123,
        'sha256' => '<string>',
        'blake3' => '<string>',
        'reuse' => true,
        'parts' => false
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
    
    	url := "https://platformapi.comfy.org/builder/v1/blobs"
    
    	payload := strings.NewReader("{\n  \"filename\": \"<string>\",\n  \"sizeBytes\": 123,\n  \"sha256\": \"<string>\",\n  \"blake3\": \"<string>\",\n  \"reuse\": true,\n  \"parts\": false\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/blobs")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"filename\": \"<string>\",\n  \"sizeBytes\": 123,\n  \"sha256\": \"<string>\",\n  \"blake3\": \"<string>\",\n  \"reuse\": true,\n  \"parts\": false\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/blobs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"filename\": \"<string>\",\n  \"sizeBytes\": 123,\n  \"sha256\": \"<string>\",\n  \"blake3\": \"<string>\",\n  \"reuse\": true,\n  \"parts\": false\n}"
    
    response = http.request(request)
    puts response.read_body

201

400
    
    
    {
      "blobId": "<string>",
      "deduplicated": true,
      "uploadUrl": "<string>",
      "expiresAt": "2023-11-07T05:31:56Z",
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

API Reference

# Get a scoped upload URL for private content

Копировать страницуКопировать страницу

Private custom nodes and private models upload the same way: ask for a scoped upload URL, then PUT the bytes straight to GCS so the file never passes through Builder. The returned blobId is referenced from the definition. Builder tries to reuse an existing upload in the same workspace by default, even when the request omits `reuse` or uses a different filename. If `deduplicated` is true, use the returned blobId without transferring anything. Set `reuse: false` to force a fresh upload, for example to replace a blob whose stored bytes are wrong. For a fresh upload with `parts: true`, the response carries one link per piece instead of one uploadUrl (see BlobUpload.parts). PUT each piece, use POST /v1/blobs//parts to refresh links for pieces not yet stored, then call POST /v1/blobs//complete once all pieces are stored. A deduplicated response has no parts and needs no completion call.

Копировать страницуКопировать страницу

POST

/

v1

/

blobs

Попробовать

Get a scoped upload URL for private content

cURL
    
    
    curl --request POST \
      --url https://platformapi.comfy.org/builder/v1/blobs \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "filename": "<string>",
      "sizeBytes": 123,
      "sha256": "<string>",
      "blake3": "<string>",
      "reuse": true,
      "parts": false
    }
    '
    
    
    import requests
    
    url = "https://platformapi.comfy.org/builder/v1/blobs"
    
    payload = {
        "filename": "<string>",
        "sizeBytes": 123,
        "sha256": "<string>",
        "blake3": "<string>",
        "reuse": True,
        "parts": False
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
      body: JSON.stringify({
        filename: '<string>',
        sizeBytes: 123,
        sha256: '<string>',
        blake3: '<string>',
        reuse: true,
        parts: false
      })
    };
    
    fetch('https://platformapi.comfy.org/builder/v1/blobs', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://platformapi.comfy.org/builder/v1/blobs",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'filename' => '<string>',
        'sizeBytes' => 123,
        'sha256' => '<string>',
        'blake3' => '<string>',
        'reuse' => true,
        'parts' => false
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
    
    	url := "https://platformapi.comfy.org/builder/v1/blobs"
    
    	payload := strings.NewReader("{\n  \"filename\": \"<string>\",\n  \"sizeBytes\": 123,\n  \"sha256\": \"<string>\",\n  \"blake3\": \"<string>\",\n  \"reuse\": true,\n  \"parts\": false\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://platformapi.comfy.org/builder/v1/blobs")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"filename\": \"<string>\",\n  \"sizeBytes\": 123,\n  \"sha256\": \"<string>\",\n  \"blake3\": \"<string>\",\n  \"reuse\": true,\n  \"parts\": false\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://platformapi.comfy.org/builder/v1/blobs")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"filename\": \"<string>\",\n  \"sizeBytes\": 123,\n  \"sha256\": \"<string>\",\n  \"blake3\": \"<string>\",\n  \"reuse\": true,\n  \"parts\": false\n}"
    
    response = http.request(request)
    puts response.read_body

201

400
    
    
    {
      "blobId": "<string>",
      "deduplicated": true,
      "uploadUrl": "<string>",
      "expiresAt": "2023-11-07T05:31:56Z",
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

#### Авторизации

BearerAuthApiKeyAuthBearerAuthApiKeyAuth

Authorization

string

header

обязательно

A workspace-scoped Cloud JWT. A missing or invalid token is 401 UNAUTHORIZED in the Error body.

#### Тело

application/json

kind

enum<string>

обязательно

Доступные опции: 

`node_zip`, 

`model`

filename

string

обязательно

sizeBytes

integer<int64>

обязательно

Size of the file in bytes. A node_zip can be at most 2 GiB (2147483648 bytes), the most a build installs; a larger one answers 400.

sha256

string

обязательно

blake3

string

Optional BLAKE3 digest of the same bytes, 64 hex characters. Sealed into the release manifest beside sha256, so a deploy can verify the staged file with whichever hash it holds.

reuse

boolean

по умолчанию:true

Absent or true, Builder looks for an existing upload in the same workspace by kind, declared sha256 and sizeBytes, regardless of filename. For models, Builder checks that the stored object exists and has the expected size without rehashing it during lookup. A stored node_zip can be reused only if it is at most 256 MiB and its bytes match the expected digests, including any declared blake3. A match can return a separate blobId for the requested filename or blake3 that references the same stored object. False skips lookup and forces a fresh upload: one uploadUrl, or parts when parts is true.

parts

boolean

по умолчанию:false

For a fresh upload, true returns a parts list with one link per piece instead of one uploadUrl. sizeBytes is split into at most 32 pieces of at least 64 MiB each (one piece below 128 MiB), and may be at most 128 GiB (137438953472 bytes); a larger fresh multipart request answers 400. Absent or false, a fresh upload gets one uploadUrl. Reuse is checked first in either case: a deduplicated answer has no parts or uploadUrl.

#### Ответ

201

application/json

Created

blobId

string

обязательно

Random, workspace-scoped id referenced from the definition.

deduplicated

boolean

обязательно

True when Builder reuses an existing upload (see CreateBlobRequest.reuse). Use blobId without transferring anything; uploadUrl, expiresAt and parts are absent. False for a fresh upload, including all successful requests with reuse set to false. A fresh response carries uploadUrl and expiresAt, or a parts list with its own per-piece URLs and expiry times. Branch on this rather than on uploadUrl being absent. A presigned PUT is signed create-only, so replaying an old one against content that already exists fails rather than harmlessly re-uploading.

uploadUrl

string

Presigned PUT; size-locked and no-overwrite. The PUT must send the header `x-goog-if-generation-match: 0`. The link is signed with that header, so a PUT without it is refused. Present unless deduplicated is true or the request said `parts: true`.

expiresAt

string<date-time>

When uploadUrl stops being accepted. Absent with it.

parts

object[]

Present only when the request said `parts: true` and the answer is not deduplicated: one link per piece, in order. PUT each piece's bytes to its link with the header `x-goog-if-generation-match: 0`, then call POST /v1/blobs/{id}/complete.

Show child attributes

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/builder/get-a-scoped-upload-url-for-private-content.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/builder/get-a-scoped-upload-url-for-private-content)

[List the workspace's private content](https://docs.comfy.org/ru/api-reference/builder/list-the-workspaces-private-content)[Delete a private upload](https://docs.comfy.org/ru/api-reference/builder/delete-a-private-upload)
