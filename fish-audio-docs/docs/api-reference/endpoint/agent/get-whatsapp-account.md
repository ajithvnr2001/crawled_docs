---
url: https://docs.fish.audio/api-reference/endpoint/agent/get-whatsapp-account/
title: Get Voice Agent WhatsApp Account - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:56:40.921151+00:00
---

# Get Voice Agent WhatsApp Account - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/get-whatsapp-account/

Get WhatsApp Account

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}",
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
    
    	url := "https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

503
    
    
    {
      "account_id": "<string>",
      "workspace_id": "<string>",
      "waba_id": "<string>",
      "meta_app_id": "<string>",
      "display_name": "<string>",
      "status": "active",
      "status_detail": "<string>",
      "webhook_callback_url": "<string>",
      "webhook_verify_token": "<string>",
      "webhook_verified_at": "2023-11-07T05:31:56Z",
      "phone_numbers": [
        {
          "phone_number_id": "<string>",
          "workspace_id": "<string>",
          "phone_number": "<string>",
          "provider": "livekit",
          "agent_id": "<string>",
          "status": "provisioning",
          "created_at": "2023-11-07T05:31:56Z",
          "updated_at": "2023-11-07T05:31:56Z",
          "label": "",
          "transfer_caller_id": "agent_number",
          "caller_id_sync_status": "carrier_managed",
          "caller_id_sync_error": "",
          "status_reason": "out_of_credit",
          "status_detail": "",
          "supports_outbound": false,
          "termination_uri": "<string>",
          "inbound_auth_username": "<string>",
          "inbound_allowed_addresses": [
            "<string>"
          ],
          "termination_transport": "<string>",
          "termination_auth_username": "<string>",
          "termination_headers": {},
          "whatsapp_phone_number_id": "<string>",
          "whatsapp_account_id": "<string>",
          "whatsapp_settings": {
            "calling_enabled": true,
            "messaging_enabled": true,
            "audio_reply_enabled": true,
            "typing_indicator_enabled": true
          },
          "sip_origination_uri": "<string>"
        }
      ],
      "created_at": "2023-11-07T05:31:56Z"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

WhatsApp Accounts

# Get Voice Agent WhatsApp Account

Copy pageCopy page

Fetch one WhatsApp account and poll its webhook verification.

Copy pageCopy page

GET

/

v1

/

agent

/

whatsapp-accounts

/

{account_id}

Try it

Get WhatsApp Account

cURL
    
    
    curl --request GET \
      --url https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id} \
      --header 'Authorization: Bearer <token>'
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}"
    
    headers = {"Authorization": "Bearer <token>"}
    
    response = requests.get(url, headers=headers)
    
    print(response.text)
    
    
    const options = {method: 'GET', headers: {Authorization: 'Bearer <token>'}};
    
    fetch('https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}",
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
    
    	url := "https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}"
    
    	req, _ := http.NewRequest("GET", url, nil)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.get("https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}")
      .header("Authorization", "Bearer <token>")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/whatsapp-accounts/{account_id}")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Get.new(url)
    request["Authorization"] = 'Bearer <token>'
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

503
    
    
    {
      "account_id": "<string>",
      "workspace_id": "<string>",
      "waba_id": "<string>",
      "meta_app_id": "<string>",
      "display_name": "<string>",
      "status": "active",
      "status_detail": "<string>",
      "webhook_callback_url": "<string>",
      "webhook_verify_token": "<string>",
      "webhook_verified_at": "2023-11-07T05:31:56Z",
      "phone_numbers": [
        {
          "phone_number_id": "<string>",
          "workspace_id": "<string>",
          "phone_number": "<string>",
          "provider": "livekit",
          "agent_id": "<string>",
          "status": "provisioning",
          "created_at": "2023-11-07T05:31:56Z",
          "updated_at": "2023-11-07T05:31:56Z",
          "label": "",
          "transfer_caller_id": "agent_number",
          "caller_id_sync_status": "carrier_managed",
          "caller_id_sync_error": "",
          "status_reason": "out_of_credit",
          "status_detail": "",
          "supports_outbound": false,
          "termination_uri": "<string>",
          "inbound_auth_username": "<string>",
          "inbound_allowed_addresses": [
            "<string>"
          ],
          "termination_transport": "<string>",
          "termination_auth_username": "<string>",
          "termination_headers": {},
          "whatsapp_phone_number_id": "<string>",
          "whatsapp_account_id": "<string>",
          "whatsapp_settings": {
            "calling_enabled": true,
            "messaging_enabled": true,
            "audio_reply_enabled": true,
            "typing_indicator_enabled": true
          },
          "sip_origination_uri": "<string>"
        }
      ],
      "created_at": "2023-11-07T05:31:56Z"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }
    
    
    {
      "status": 123,
      "message": "<string>",
      "reason": "<string>"
    }

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

account_id

string

required

#### Response

200

application/json

Request fulfilled, document follows

account_id

string

required

workspace_id

string

required

waba_id

string

required

Id of the WhatsApp Business Account at Meta.

meta_app_id

string

required

Id of the Meta app the account was connected with.

display_name

string

required

The business's verified name at Meta; empty if Meta has none.

status

enum<string>

required

`error` means the credentials stopped working (for example the access token was revoked); `status_detail` says why. Connecting another number of the same WABA with fresh credentials brings it back to `active`.

Available options: 

`active`, 

`error`

status_detail

string

required

Why the account is in `error`; empty otherwise.

webhook_callback_url

string

required

The callback URL to enter in your Meta app's WhatsApp webhook settings. Empty (`""`) when this deployment has no public origin configured.

webhook_verify_token

string

required

The verify token to enter next to the callback URL in your Meta app's webhook settings. Not a secret of the platform: it is the handshake value Meta sends back.

webhook_verified_at

string<date-time> | null

required

When Meta's webhook handshake last succeeded. `null` until you have entered the callback URL and verify token in Meta and Meta has verified them; calls cannot reach your agent before that.

phone_numbers

PublicPhoneNumberEntity · object[]

required

The account's connected numbers, newest first.

Show child attributes

created_at

string<date-time>

required

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/get-whatsapp-account.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/get-whatsapp-account)

[List WhatsApp Accounts](https://docs.fish.audio/api-reference/endpoint/agent/list-whatsapp-accounts)[Disconnect WhatsApp Account](https://docs.fish.audio/api-reference/endpoint/agent/disconnect-whatsapp-account)
