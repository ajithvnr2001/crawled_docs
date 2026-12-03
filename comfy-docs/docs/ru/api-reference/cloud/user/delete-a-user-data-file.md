---
url: https://docs.comfy.org/ru/api-reference/cloud/user/delete-a-user-data-file/
title: Delete a user data file - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:19.703755+00:00
---

# Delete a user data file - ComfyUI

> Source: https://docs.comfy.org/ru/api-reference/cloud/user/delete-a-user-data-file/

Delete a user data file

cURL
    
    
    curl --request DELETE \
      --url https://cloud.comfy.org/api/userdata/{file} \
      --header 'X-API-Key: <api-key>'
    
    
    import requests
    
    url = "https://cloud.comfy.org/api/userdata/{file}"
    
    headers = {"X-API-Key": "<api-key>"}
    
    response = requests.delete(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'DELETE', headers: {'X-API-Key': '<api-key>'}};
    
    fetch('https://cloud.comfy.org/api/userdata/{file}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://cloud.comfy.org/api/userdata/{file}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "DELETE",
      CURLOPT_HTTPHEADER => [
        "X-API-Key: <api-key>"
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
    
    	url := "https://cloud.comfy.org/api/userdata/{file}"
    
    	req, _ := http.NewRequest("DELETE", url, nil)
    
    	req.Header.Add("X-API-Key", "<api-key>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.delete("https://cloud.comfy.org/api/userdata/{file}")
      .header("X-API-Key", "<api-key>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://cloud.comfy.org/api/userdata/{file}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Delete.new(url)
    request["X-API-Key"] = '<api-key>'
    
    response = http.request(request)
    puts response.read_body

401

404

500
    
    
    <string>
    
    
    <string>
    
    
    <string>

user

# Delete a user data file

Копировать страницуКопировать страницу

Delete a user data file from the database. The file parameter should be the relative path within the user’s data directory.

Копировать страницуКопировать страницу

DELETE

/

api

/

userdata

/

{file}

Попробовать

Delete a user data file

cURL
    
    
    curl --request DELETE \
      --url https://cloud.comfy.org/api/userdata/{file} \
      --header 'X-API-Key: <api-key>'
    
    
    import requests
    
    url = "https://cloud.comfy.org/api/userdata/{file}"
    
    headers = {"X-API-Key": "<api-key>"}
    
    response = requests.delete(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'DELETE', headers: {'X-API-Key': '<api-key>'}};
    
    fetch('https://cloud.comfy.org/api/userdata/{file}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://cloud.comfy.org/api/userdata/{file}",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "DELETE",
      CURLOPT_HTTPHEADER => [
        "X-API-Key: <api-key>"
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
    
    	url := "https://cloud.comfy.org/api/userdata/{file}"
    
    	req, _ := http.NewRequest("DELETE", url, nil)
    
    	req.Header.Add("X-API-Key", "<api-key>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.delete("https://cloud.comfy.org/api/userdata/{file}")
      .header("X-API-Key", "<api-key>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://cloud.comfy.org/api/userdata/{file}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Delete.new(url)
    request["X-API-Key"] = '<api-key>'
    
    response = http.request(request)
    puts response.read_body

401

404

500
    
    
    <string>
    
    
    <string>
    
    
    <string>

#### Авторизации

X-API-Key

string

header

обязательно

API key authentication. Generate an API key from your account settings at <https://platform.comfy.org/profile/api-keys>. Pass the key in the X-API-Key header.

#### Параметры пути

file

string

обязательно

The file path to delete (URL encoded if necessary).

#### Ответ

204

File deleted successfully (No Content).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/api-reference/cloud/user/delete-a-user-data-file.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/api-reference/cloud/user/delete-a-user-data-file)

[Upload or update a user data file](https://docs.comfy.org/ru/api-reference/cloud/user/upload-or-update-a-user-data-file)[Get current user information](https://docs.comfy.org/ru/api-reference/cloud/user/get-current-user-information)
