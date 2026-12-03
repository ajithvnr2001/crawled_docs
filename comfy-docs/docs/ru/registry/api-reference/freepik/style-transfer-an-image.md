---
url: https://docs.comfy.org/ru/registry/api-reference/freepik/style-transfer-an-image/
title: Style transfer an image - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:16.995078+00:00
---

# Style transfer an image - ComfyUI

> Source: https://docs.comfy.org/ru/registry/api-reference/freepik/style-transfer-an-image/

Style transfer an image

cURL
    
    
    curl --request POST \
      --url https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
      "style_strength": 80
    }
    '
    
    
    import requests
    
    url = "https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer"
    
    payload = {
        "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
        "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
        "style_strength": 80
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
        image: 'https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80',
        reference_image: 'https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80',
        style_strength: 80
      })
    };
    
    fetch('https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'image' => 'https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80',
        'reference_image' => 'https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80',
        'style_strength' => 80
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
    
    	url := "https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer"
    
    	payload := strings.NewReader("{\n  \"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\",\n  \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\",\n  \"style_strength\": 80\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\",\n  \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\",\n  \"style_strength\": 80\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\",\n  \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\",\n  \"style_strength\": 80\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

500
    
    
    {
      "generated": [
        "<string>"
      ],
      "status": "CREATED",
      "task_id": "046b6c7f-0b8a-43b9-b35d-6489e6daee91"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }
    
    
    {
      "error": "<string>",
      "message": "<string>"
    }

Freepik

# Style transfer an image

Копировать страницуКопировать страницу

Style transfer an image using AI.

Копировать страницуКопировать страницу

POST

/

proxy

/

freepik

/

v1

/

ai

/

image-style-transfer

Попробовать

Style transfer an image

cURL
    
    
    curl --request POST \
      --url https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
      "style_strength": 80
    }
    '
    
    
    import requests
    
    url = "https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer"
    
    payload = {
        "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
        "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
        "style_strength": 80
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
        image: 'https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80',
        reference_image: 'https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80',
        style_strength: 80
      })
    };
    
    fetch('https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'image' => 'https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80',
        'reference_image' => 'https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80',
        'style_strength' => 80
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
    
    	url := "https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer"
    
    	payload := strings.NewReader("{\n  \"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\",\n  \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\",\n  \"style_strength\": 80\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\",\n  \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\",\n  \"style_strength\": 80\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.comfy.org/proxy/freepik/v1/ai/image-style-transfer")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\",\n  \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\",\n  \"style_strength\": 80\n}"
    
    response = http.request(request)
    puts response.read_body

200

400

500
    
    
    {
      "generated": [
        "<string>"
      ],
      "status": "CREATED",
      "task_id": "046b6c7f-0b8a-43b9-b35d-6489e6daee91"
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

Bearer token authentication. Normally a Firebase or Cloud JWT. A 'comfyui-' prefixed API key is also accepted in this header: the prefix classifies the value as an API key and it is validated exactly as if it had been sent in X-API-Key. Accepted on the operations served by the comfyFirebase auth middleware (BE-9720, parity with ingest).

#### Тело

application/json

image

string

обязательно

Base64 or URL of the image to do the style transfer

reference_image

string

обязательно

Base64 or URL of the reference image for style transfer

engine

enum<string>

по умолчанию:balanced

Engine preset for style transfer

Доступные опции: 

`balanced`, 

`definio`, 

`illusio`, 

`3d_cartoon`, 

`colorful_anime`, 

`caricature`, 

`real`, 

`super_real`, 

`softy`

fixed_generation

boolean

по умолчанию:false

When enabled, using the same settings will consistently produce the same image.

flavor

enum<string>

по умолчанию:faithful

Flavor of the transferring style

Доступные опции: 

`faithful`, 

`gen_z`, 

`psychedelia`, 

`detaily`, 

`clear`, 

`donotstyle`, 

`donotstyle_sharp`

is_portrait

boolean

по умолчанию:false

Indicates whether the image should be processed as a portrait.

portrait_beautifier

enum<string>

Facial beautification on portrait images. Only used if is_portrait is true.

Доступные опции: 

`beautify_face`, 

`beautify_face_max`

portrait_style

enum<string>

по умолчанию:standard

Visual style applied to portrait images. Only used if is_portrait is true.

Доступные опции: 

`standard`, 

`pop`, 

`super_pop`

prompt

string

Prompt for the AI model

structure_strength

integer

по умолчанию:50

Allows to maintain the structure of the original image

Требуемый диапазон: `0 <= x <= 100`

style_strength

integer

по умолчанию:100

Percentage of style strength

Требуемый диапазон: `0 <= x <= 100`

webhook_url

string<uri>

Optional callback URL for async notifications.

Пример:

`"https://www.example.com/webhook"`

#### Ответ

200

application/json

OK - The style transfer process has started

generated

string<uri>[]

URLs to the generated images.

status

enum<string>

Доступные опции: 

`CREATED`, 

`IN_PROGRESS`, 

`COMPLETED`, 

`FAILED`

task_id

string<uuid>

Пример:

`"046b6c7f-0b8a-43b9-b35d-6489e6daee91"`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/registry/api-reference/freepik/style-transfer-an-image.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/registry/api-reference/freepik/style-transfer-an-image)

[Get the status of the relight task](https://docs.comfy.org/ru/registry/api-reference/freepik/get-the-status-of-the-relight-task)[Get the status of the style transfer task](https://docs.comfy.org/ru/registry/api-reference/freepik/get-the-status-of-the-style-transfer-task)
