---
url: https://docs.fish.audio/api-reference/endpoint/agent/update-sip-number-config/
title: Update Voice Agent SIP Number Config - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:30:57.806654+00:00
---

# Update Voice Agent SIP Number Config - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/agent/update-sip-number-config/

Update SIP Number Config

cURL
    
    
    curl --request PUT \
      --url https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "inbound_auth_username": "",
      "inbound_auth_password": "",
      "inbound_allowed_addresses": [
        "<string>"
      ],
      "termination_uri": "",
      "termination_transport": "auto",
      "termination_auth_username": "",
      "termination_auth_password": "",
      "termination_headers": {}
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config"
    
    payload = {
        "inbound_auth_username": "",
        "inbound_auth_password": "",
        "inbound_allowed_addresses": ["<string>"],
        "termination_uri": "",
        "termination_transport": "auto",
        "termination_auth_username": "",
        "termination_auth_password": "",
        "termination_headers": {}
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.put(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PUT',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({
        inbound_auth_username: '',
        inbound_auth_password: '',
        inbound_allowed_addresses: ['<string>'],
        termination_uri: '',
        termination_transport: 'auto',
        termination_auth_username: '',
        termination_auth_password: '',
        termination_headers: {}
      })
    };
    
    fetch('https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => json_encode([
        'inbound_auth_username' => '',
        'inbound_auth_password' => '',
        'inbound_allowed_addresses' => [
            '<string>'
        ],
        'termination_uri' => '',
        'termination_transport' => 'auto',
        'termination_auth_username' => '',
        'termination_auth_password' => '',
        'termination_headers' => [
            
        ]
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
    
    	url := "https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config"
    
    	payload := strings.NewReader("{\n  \"inbound_auth_username\": \"\",\n  \"inbound_auth_password\": \"\",\n  \"inbound_allowed_addresses\": [\n    \"<string>\"\n  ],\n  \"termination_uri\": \"\",\n  \"termination_transport\": \"auto\",\n  \"termination_auth_username\": \"\",\n  \"termination_auth_password\": \"\",\n  \"termination_headers\": {}\n}")
    
    	req, _ := http.NewRequest("PUT", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.put("https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"inbound_auth_username\": \"\",\n  \"inbound_auth_password\": \"\",\n  \"inbound_allowed_addresses\": [\n    \"<string>\"\n  ],\n  \"termination_uri\": \"\",\n  \"termination_transport\": \"auto\",\n  \"termination_auth_username\": \"\",\n  \"termination_auth_password\": \"\",\n  \"termination_headers\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Put.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"inbound_auth_username\": \"\",\n  \"inbound_auth_password\": \"\",\n  \"inbound_allowed_addresses\": [\n    \"<string>\"\n  ],\n  \"termination_uri\": \"\",\n  \"termination_transport\": \"auto\",\n  \"termination_auth_username\": \"\",\n  \"termination_auth_password\": \"\",\n  \"termination_headers\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

409

422

502
    
    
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
      "cold_transfer_use_original_caller": true,
      "cold_transfer_use_original_caller_effective": true,
      "caller_id_sync_status": "carrier_managed",
      "caller_id_sync_error": "",
      "status_reason": "out_of_credit",
      "unpaid_release_at": "2023-11-07T05:31:56Z",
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

Phone Numbers

# Update Voice Agent SIP Number Config

Copy pageCopy page

Replace the trunk configuration of an imported SIP number in place: credentials, allowed source addresses and termination.

Copy pageCopy page

PUT

/

v1

/

agent

/

phone-numbers

/

{phone_number_id}

/

sip-config

Try it

Update SIP Number Config

cURL
    
    
    curl --request PUT \
      --url https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config \
      --header 'Authorization: Bearer <token>' \
      --header 'Content-Type: application/json' \
      --data '
    {
      "inbound_auth_username": "",
      "inbound_auth_password": "",
      "inbound_allowed_addresses": [
        "<string>"
      ],
      "termination_uri": "",
      "termination_transport": "auto",
      "termination_auth_username": "",
      "termination_auth_password": "",
      "termination_headers": {}
    }
    '
    
    
    import requests
    
    url = "https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config"
    
    payload = {
        "inbound_auth_username": "",
        "inbound_auth_password": "",
        "inbound_allowed_addresses": ["<string>"],
        "termination_uri": "",
        "termination_transport": "auto",
        "termination_auth_username": "",
        "termination_auth_password": "",
        "termination_headers": {}
    }
    headers = {
        "Authorization": "Bearer <token>",
        "Content-Type": "application/json"
    }
    
    response = requests.put(url, json=payload, headers=headers)
    
    print(response.text)
    
    
    const options = {
      method: 'PUT',
      headers: {Authorization: 'Bearer <token>', 'Content-Type': 'application/json'},
      body: JSON.stringify({
        inbound_auth_username: '',
        inbound_auth_password: '',
        inbound_allowed_addresses: ['<string>'],
        termination_uri: '',
        termination_transport: 'auto',
        termination_auth_username: '',
        termination_auth_password: '',
        termination_headers: {}
      })
    };
    
    fetch('https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config', options)
      .then(res => res.json())
      .then(res => console.log(res))
      .catch(err => console.error(err));
    
    
    <?php
    
    $curl = curl_init();
    
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_ENCODING => "",
      CURLOPT_MAXREDIRS => 10,
      CURLOPT_TIMEOUT => 30,
      CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => json_encode([
        'inbound_auth_username' => '',
        'inbound_auth_password' => '',
        'inbound_allowed_addresses' => [
            '<string>'
        ],
        'termination_uri' => '',
        'termination_transport' => 'auto',
        'termination_auth_username' => '',
        'termination_auth_password' => '',
        'termination_headers' => [
            
        ]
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
    
    	url := "https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config"
    
    	payload := strings.NewReader("{\n  \"inbound_auth_username\": \"\",\n  \"inbound_auth_password\": \"\",\n  \"inbound_allowed_addresses\": [\n    \"<string>\"\n  ],\n  \"termination_uri\": \"\",\n  \"termination_transport\": \"auto\",\n  \"termination_auth_username\": \"\",\n  \"termination_auth_password\": \"\",\n  \"termination_headers\": {}\n}")
    
    	req, _ := http.NewRequest("PUT", url, payload)
    
    	req.Header.Add("Authorization", "Bearer <token>")
    	req.Header.Add("Content-Type", "application/json")
    
    	res, _ := http.DefaultClient.Do(req)
    
    	defer res.Body.Close()
    	body, _ := io.ReadAll(res.Body)
    
    	fmt.Println(string(body))
    
    }
    
    
    HttpResponse<String> response = Unirest.put("https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config")
      .header("Authorization", "Bearer <token>")
      .header("Content-Type", "application/json")
      .body("{\n  \"inbound_auth_username\": \"\",\n  \"inbound_auth_password\": \"\",\n  \"inbound_allowed_addresses\": [\n    \"<string>\"\n  ],\n  \"termination_uri\": \"\",\n  \"termination_transport\": \"auto\",\n  \"termination_auth_username\": \"\",\n  \"termination_auth_password\": \"\",\n  \"termination_headers\": {}\n}")
      .asString();
    
    
    require 'uri'
    require 'net/http'
    
    url = URI("https://api.fish.audio/v1/agent/phone-numbers/{phone_number_id}/sip-config")
    
    http = Net::HTTP.new(url.host, url.port)
    http.use_ssl = true
    
    request = Net::HTTP::Put.new(url)
    request["Authorization"] = 'Bearer <token>'
    request["Content-Type"] = 'application/json'
    request.body = "{\n  \"inbound_auth_username\": \"\",\n  \"inbound_auth_password\": \"\",\n  \"inbound_allowed_addresses\": [\n    \"<string>\"\n  ],\n  \"termination_uri\": \"\",\n  \"termination_transport\": \"auto\",\n  \"termination_auth_username\": \"\",\n  \"termination_auth_password\": \"\",\n  \"termination_headers\": {}\n}"
    
    response = http.request(request)
    puts response.read_body

200

401

403

404

409

422

502
    
    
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
      "cold_transfer_use_original_caller": true,
      "cold_transfer_use_original_caller_effective": true,
      "caller_id_sync_status": "carrier_managed",
      "caller_id_sync_error": "",
      "status_reason": "out_of_credit",
      "unpaid_release_at": "2023-11-07T05:31:56Z",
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

Send the complete configuration you want. An empty password next to a set username (`inbound_auth_password`, `termination_auth_password`) keeps the stored password. Trunk IDs stay the same across updates, so calls in flight are not affected. Only an active number imported with `provider` `sip` can be updated: any other number returns `409`. For the whole flow, see [Bring your own number](https://docs.fish.audio/agents/telephony/byo-sip#update-the-configuration).

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

phone_number_id

string

required

#### Body

application/json

Full desired trunk config for PUT /v1/agent/phone-numbers/{id}/sip-config. Send the complete configuration; leaving a password empty beside a set username keeps the stored one. `termination_headers` replaces the whole header map (send `{}` to remove all custom headers).

inbound_auth_username

string

default:""

Maximum string length: `128`

inbound_auth_password

string

default:""

Maximum string length: `128`

inbound_allowed_addresses

string[]

Maximum array length: `32`

termination_uri

string

default:""

termination_transport

enum<string>

default:auto

Available options: 

`auto`, 

`udp`, 

`tcp`, 

`tls`

termination_auth_username

string

default:""

Maximum string length: `128`

termination_auth_password

string

default:""

Maximum string length: `128`

termination_headers

Termination Headers · object

Show child attributes

#### Response

200

application/json

Request fulfilled, document follows

phone_number_id

string

required

workspace_id

string

required

phone_number

string

required

E.164, e.g. +14155550123.

provider

enum<string>

required

Available options: 

`livekit`, 

`twilio`, 

`sip`, 

`whatsapp`

agent_id

string | null

required

Inbound calls route to this agent; unbound numbers ring busy.

status

enum<string>

required

Available options: 

`provisioning`, 

`active`, 

`error`, 

`released`

created_at

string<date-time>

required

updated_at

string<date-time>

required

label

string

default:""

transfer_caller_id

enum<string> | null

Managed `twilio` numbers: the caller ID a transfer target sees, on cold and warm transfers alike. `agent_number` shows this number, `original_caller` shows the caller's own number (a warm transfer falls back to this number when the caller withholds theirs). `null` for imported `sip` numbers, whose carrier decides.

Available options: 

`agent_number`, 

`original_caller`

cold_transfer_use_original_caller

boolean | null

deprecated

Deprecated, read `transfer_caller_id`. True when it is `original_caller`.

cold_transfer_use_original_caller_effective

boolean | null

deprecated

Deprecated, read `caller_id_sync_status`. Whether the carrier has confirmed the original caller policy for cold transfers, `null` while unknown.

caller_id_sync_status

enum<string>

default:carrier_managed

`synced` once the carrier confirmed the policy, `pending` while it is being applied, `error` when the last attempt failed (send `retry_caller_id_sync`), `carrier_managed` for imported `sip` numbers.

Available options: 

`synced`, 

`pending`, 

`error`, 

`carrier_managed`

caller_id_sync_error

string

default:""

Why the last synchronization failed; empty otherwise.

status_reason

enum<string> | null

Why the number is in `error`, `null` in every other status. `out_of_credit` means the API credit balance could not pay the number's monthly fee, so the number is suspended and refuses calls. Top up API credit and it resumes by itself. A number left unpaid for 30 days is released, see `unpaid_release_at`. The team's owner and admins get an email when the number is suspended, a week before its release, and once it was released. `provisioning_failed` means buying or importing the number did not finish and it cannot take calls. Release it, then buy or import the number again. `released_by_carrier` means the carrier took the number back, so it can no longer place or take calls, and its monthly fee has stopped. Release it and buy another number. More values may be added, so treat an unknown one as a generic error.

Available options: 

`out_of_credit`, 

`provisioning_failed`, 

`released_by_carrier`

unpaid_release_at

string<date-time> | null

When the number is released if its fee is still unpaid, set while `status_reason` is `out_of_credit`. The first daily check after this time releases it. `null` for every other number.

status_detail

string

default:""

What failed when status is `error`; empty otherwise.

supports_outbound

boolean

default:false

Whether the number can place calls (outbound and warm-transfer consult legs): managed `twilio` always, imported `sip` only when a termination was configured.

termination_uri

string | null

Imported `sip` numbers: the customer trunk's termination host.

inbound_auth_username

string | null

Imported `sip` numbers: the inbound digest username. Passwords are never echoed.

inbound_allowed_addresses

string[]

Imported `sip` numbers: allowed source IPs/CIDRs.

termination_transport

string | null

Imported `sip` numbers: termination transport.

termination_auth_username

string | null

Imported `sip` numbers: the termination digest username. Passwords are never echoed.

termination_headers

Termination Headers · object

Imported `sip` numbers: custom SIP headers added to every outbound INVITE through the termination.

Show child attributes

whatsapp_phone_number_id

string | null

`whatsapp` numbers: the phone number id at Meta (the one in the Meta app's WhatsApp settings). `null` for every other provider.

whatsapp_account_id

string | null

`whatsapp` numbers: id of the WhatsApp account (WABA connection) this number belongs to. `null` for every other provider.

whatsapp_settings

PublicWhatsAppSettings · object | null

`whatsapp` numbers: the four switches, all keys always present (a key never set reads as its default: calling, messaging and typing indicator on, audio reply off). Change them with `PATCH /v1/agent/phone-numbers/{phone_number_id}`. `null` for every other provider.

Show child attributes

sip_origination_uri

string | null

Imported `sip` numbers: point your trunk's origination (inbound calls) at this address. `null` for other numbers.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/agent/update-sip-number-config.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/agent/update-sip-number-config)

[Update Phone Number](https://docs.fish.audio/api-reference/endpoint/agent/update-phone-number)[Release Phone Number](https://docs.fish.audio/api-reference/endpoint/agent/release-phone-number)
