---
url: https://docs.fish.audio/api-reference/endpoint/wallet/get-api-credit/
title: Get API Credit - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:45.072918+00:00
---

# Get API Credit - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/wallet/get-api-credit/

cURL

Python

TypeScript

Go
    
    
    curl --fail https://api.fish.audio/wallet/self/api-credit \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    credits = client.account.get_credits()
    print(f"API credit: {credits.credit} USD")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    const credits = await client.user.get_api_credit();
    console.log(`API credit: ${credits.credit} USD`);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	credits, err := client.Account.GetCredits(ctx, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("API credit: %s USD\n", credits.Credit)
    }
    

200

401
    
    
    {
      "has_billing_history": true,
      "balance_status": "normal",
      "package_credit": "0",
      "reserved_credit": "0",
      "available_credit": "9981.272641896667",
      "has_credit": true,
      "_id": "7d3e9b1c5a2f4c6e8b0d1f3a5c7e9b2d",
      "user_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "credit": "9981.272641896667",
      "cumulative_top_up": "1E+4",
      "created_at": "2026-11-24T06:40:31.061000Z",
      "updated_at": "2026-12-17T10:02:45.240000Z",
      "has_phone_sha256": false,
      "has_free_credit": null
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid token"
    }
    

Wallet

# Get API Credit

Copy pageCopy page

Get current API credit balance

Copy pageCopy page

GET

/

wallet

/

{user_id}

/

api-credit

Try it

cURL

Python

TypeScript

Go
    
    
    curl --fail https://api.fish.audio/wallet/self/api-credit \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    credits = client.account.get_credits()
    print(f"API credit: {credits.credit} USD")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    const credits = await client.user.get_api_credit();
    console.log(`API credit: ${credits.credit} USD`);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	credits, err := client.Account.GetCredits(ctx, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("API credit: %s USD\n", credits.Credit)
    }
    

200

401
    
    
    {
      "has_billing_history": true,
      "balance_status": "normal",
      "package_credit": "0",
      "reserved_credit": "0",
      "available_credit": "9981.272641896667",
      "has_credit": true,
      "_id": "7d3e9b1c5a2f4c6e8b0d1f3a5c7e9b2d",
      "user_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "credit": "9981.272641896667",
      "cumulative_top_up": "1E+4",
      "created_at": "2026-11-24T06:40:31.061000Z",
      "updated_at": "2026-12-17T10:02:45.240000Z",
      "has_phone_sha256": false,
      "has_free_credit": null
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid token"
    }
    

Use `self` as `user_id`: the API key decides whose balance you get.

cURL

Python

TypeScript

Go
    
    
    curl --fail https://api.fish.audio/wallet/self/api-credit \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    credits = client.account.get_credits()
    print(f"API credit: {credits.credit} USD")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    const credits = await client.user.get_api_credit();
    console.log(`API credit: ${credits.credit} USD`);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	credits, err := client.Account.GetCredits(ctx, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("API credit: %s USD\n", credits.Credit)
    }
    

200

401
    
    
    {
      "has_billing_history": true,
      "balance_status": "normal",
      "package_credit": "0",
      "reserved_credit": "0",
      "available_credit": "9981.272641896667",
      "has_credit": true,
      "_id": "7d3e9b1c5a2f4c6e8b0d1f3a5c7e9b2d",
      "user_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "credit": "9981.272641896667",
      "cumulative_top_up": "1E+4",
      "created_at": "2026-11-24T06:40:31.061000Z",
      "updated_at": "2026-12-17T10:02:45.240000Z",
      "has_phone_sha256": false,
      "has_free_credit": null
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid token"
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

user_id

string

default:self

User ID or 'self'

#### Query Parameters

check_free_credit

boolean

default:false

team_id

string | null

#### Response

200

application/json

Request fulfilled, document follows

_id

string

required

user_id

string

required

credit

string

required

cumulative_top_up

string

required

created_at

string<date-time>

required

updated_at

string<date-time>

required

has_phone_sha256

boolean

required

has_billing_history

boolean

default:false

balance_status

enum<string>

default:normal

Available options: 

`normal`, 

`low`, 

`empty`, 

`zero`

package_credit

string

default:0

reserved_credit

string

default:0

available_credit

string

default:0

has_credit

boolean

default:false

has_free_credit

boolean | null

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/wallet/get-api-credit.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/wallet/get-api-credit)

[Revoke Exposed API Keys](https://docs.fish.audio/api-reference/endpoint/apikey/revoke-api-keys)[Get User Package](https://docs.fish.audio/api-reference/endpoint/wallet/get-user-package)
