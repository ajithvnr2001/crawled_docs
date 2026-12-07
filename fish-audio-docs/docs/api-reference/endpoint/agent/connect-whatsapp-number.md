---
url: https://docs.fish.audio/api-reference/endpoint/agent/connect-whatsapp-number/
title: Connect Voice Agent WhatsApp Number - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:56:41.639731+00:00
---

# Connect Voice Agent WhatsApp Number - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/connect-whatsapp-number/

Connect WhatsApp Number

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/whatsapp-accounts \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "app_id": "<string>",
      "app_secret": "<string>",
      "waba_id": "<string>",
      "phone_number_id": "<string>",
      "access_token": "<string>",
      "label": "",
      "agent_id": "<string>",
      "pin": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/whatsapp-accounts"
    
    payload = {
        "app_id": "<string>",
        "app_secret": "<string>",
        "waba_id": "<string>",
        "phone_number_id": "<string>",
        "access_token": "<string>",
        "label": "",
        "agent_id": "<string>",
        "pin": "<string>"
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
        app_id: '<string>',
        app_secret: '<string>',
        waba_id: '<string>',
        phone_number_id: '<string>',
        access_token: '<string>',
        label: '',
        agent_id: '<string>',
        pin: '<string>'
      })
    };
    
    fetch('https://api.fish.audio/v1/agent/whatsapp-accounts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/whatsapp-accounts",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'app_id' => '<string>',
        'app_secret' => '<string>',
        'waba_id' => '<string>',
        'phone_number_id' => '<string>',
        'access_token' => '<string>',
        'label' => '',
        'agent_id' => '<string>',
        'pin' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/whatsapp-accounts"
    
    	payload := strings.NewReader("{\n  \"app_id\": \"<string>\",\n  \"app_secret\": \"<string>\",\n  \"waba_id\": \"<string>\",\n  \"phone_number_id\": \"<string>\",\n  \"access_token\": \"<string>\",\n  \"label\": \"\",\n  \"agent_id\": \"<string>\",\n  \"pin\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/whatsapp-accounts")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"app_id\": \"<string>\",\n  \"app_secret\": \"<string>\",\n  \"waba_id\": \"<string>\",\n  \"phone_number_id\": \"<string>\",\n  \"access_token\": \"<string>\",\n  \"label\": \"\",\n  \"agent_id\": \"<string>\",\n  \"pin\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/whatsapp-accounts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"app_id\": \"<string>\",\n  \"app_secret\": \"<string>\",\n  \"waba_id\": \"<string>\",\n  \"phone_number_id\": \"<string>\",\n  \"access_token\": \"<string>\",\n  \"label\": \"\",\n  \"agent_id\": \"<string>\",\n  \"pin\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

401

403

404

409

422

502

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

# Connect Voice Agent WhatsApp Number

Copy pageCopy page

Connect a WhatsApp Business number through your own Meta app.

Copy pageCopy page

POST

/

v1

/

agent

/

whatsapp-accounts

Try it

Connect WhatsApp Number

cURL
    
    
    curl --request POST \
      --url https://api.fish.audio/v1/agent/whatsapp-accounts \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "app_id": "<string>",
      "app_secret": "<string>",
      "waba_id": "<string>",
      "phone_number_id": "<string>",
      "access_token": "<string>",
      "label": "",
      "agent_id": "<string>",
      "pin": "<string>"
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/whatsapp-accounts"
    
    payload = {
        "app_id": "<string>",
        "app_secret": "<string>",
        "waba_id": "<string>",
        "phone_number_id": "<string>",
        "access_token": "<string>",
        "label": "",
        "agent_id": "<string>",
        "pin": "<string>"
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
        app_id: '<string>',
        app_secret: '<string>',
        waba_id: '<string>',
        phone_number_id: '<string>',
        access_token: '<string>',
        label: '',
        agent_id: '<string>',
        pin: '<string>'
      })
    };
    
    fetch('https://api.fish.audio/v1/agent/whatsapp-accounts', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/whatsapp-accounts",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => json_encode([
        'app_id' => '<string>',
        'app_secret' => '<string>',
        'waba_id' => '<string>',
        'phone_number_id' => '<string>',
        'access_token' => '<string>',
        'label' => '',
        'agent_id' => '<string>',
        'pin' => '<string>'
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
    
    	url := "https://api.fish.audio/v1/agent/whatsapp-accounts"
    
    	payload := strings.NewReader("{\n  \"app_id\": \"<string>\",\n  \"app_secret\": \"<string>\",\n  \"waba_id\": \"<string>\",\n  \"phone_number_id\": \"<string>\",\n  \"access_token\": \"<string>\",\n  \"label\": \"\",\n  \"agent_id\": \"<string>\",\n  \"pin\": \"<string>\"\n}")
    
    	req, _ := http.NewRequest("POST", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.post("https://api.fish.audio/v1/agent/whatsapp-accounts")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"app_id\": \"<string>\",\n  \"app_secret\": \"<string>\",\n  \"waba_id\": \"<string>\",\n  \"phone_number_id\": \"<string>\",\n  \"access_token\": \"<string>\",\n  \"label\": \"\",\n  \"agent_id\": \"<string>\",\n  \"pin\": \"<string>\"\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/whatsapp-accounts")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Post.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"app_id\": \"<string>\",\n  \"app_secret\": \"<string>\",\n  \"waba_id\": \"<string>\",\n  \"phone_number_id\": \"<string>\",\n  \"access_token\": \"<string>\",\n  \"label\": \"\",\n  \"agent_id\": \"<string>\",\n  \"pin\": \"<string>\"\n}"
    
    response = http.request(request)
    puts response.read_body

201

401

403

404

409

422

502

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

#### Body

application/json

app_id

string

required

Id of your Meta app (the one whose webhook you will configure).

Required string length: `1 - 64`

app_secret

string

required

Secret of your Meta app. Write-only: stored encrypted, used to verify Meta's webhook signatures, never returned.

Required string length: `1 - 256`

waba_id

string

required

Id of the WhatsApp Business Account (WABA) the number belongs to.

Required string length: `1 - 64`

phone_number_id

string

required

Meta's id of the phone number to connect.

Required string length: `1 - 64`

access_token

string

required

System User access token issued for your Meta app, with the `whatsapp_business_management` and `whatsapp_business_messaging` permissions. Write-only: stored encrypted, never returned.

Required string length: `1 - 4096`

label

string

default:""

Label of the number. Defaults to the verified business name.

Maximum string length: `120`

agent_id

string | null

Agent to bind to the number. It must live in your default workspace, where the account is created.

pin

string | null

Six-digit two-step verification PIN. Send it only when the number still needs to be registered for the Cloud API.

Pattern: `^\d{6}$`

#### Response

201

application/json

Document created, URL follows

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

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/connect-whatsapp-number.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/connect-whatsapp-number)

[Release Phone Number](https://docs.fish.audio/api-reference/endpoint/agent/release-phone-number)[List WhatsApp Accounts](https://docs.fish.audio/api-reference/endpoint/agent/list-whatsapp-accounts)
