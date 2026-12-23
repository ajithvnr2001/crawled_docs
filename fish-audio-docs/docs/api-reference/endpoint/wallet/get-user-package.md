---
url: https://docs.fish.audio/api-reference/endpoint/wallet/get-user-package/
title: Get User Package - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:44.947105+00:00
---

# Get User Package - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/wallet/get-user-package/

cURL

Python

TypeScript

Go
    
    
    curl --fail https://api.fish.audio/wallet/self/package \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    package = client.account.get_package()
    print(package.type, f"{package.balance} of {package.total} left")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    const pkg = await client.user.get_package();
    console.log(pkg.type, `${pkg.balance} of ${pkg.total} left`);
    
    
    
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
    	pkg, err := client.Account.GetPackage(ctx)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("%s %d of %d left\n", pkg.Type, pkg.Balance, pkg.Total)
    }
    

200

401
    
    
    {
      "_id": "2b8f4d6a0c1e4a3b9d7f5e2c8a6b4d1f",
      "user_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "team_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "total": 8000,
      "balance": 1027,
      "extra_balance": 0,
      "created_at": "2026-11-24T06:40:31.052000+00:00",
      "updated_at": "2026-11-24T06:40:31.052000+00:00",
      "finished_at": "2026-11-24T06:40:31.052000+00:00",
      "type": "free",
      "stripe_subscription_id": null,
      "stripe_price_id": null,
      "billing_period": "month",
      "current_period_end": null,
      "cancel_at_period_end": false,
      "cancel_at": null,
      "scheduled_change": null,
      "last_synced_at": "2026-11-25T10:56:05.702000Z",
      "subscription_currency": null,
      "subscription_status": null,
      "has_used_trial": false,
      "subscription_source": null
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid token"
    }
    

Wallet

# Get User Package

Copy pageCopy page

Get current user premium information

Copy pageCopy page

GET

/

wallet

/

{user_id}

/

package

Try it

cURL

Python

TypeScript

Go
    
    
    curl --fail https://api.fish.audio/wallet/self/package \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    package = client.account.get_package()
    print(package.type, f"{package.balance} of {package.total} left")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    const pkg = await client.user.get_package();
    console.log(pkg.type, `${pkg.balance} of ${pkg.total} left`);
    
    
    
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
    	pkg, err := client.Account.GetPackage(ctx)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("%s %d of %d left\n", pkg.Type, pkg.Balance, pkg.Total)
    }
    

200

401
    
    
    {
      "_id": "2b8f4d6a0c1e4a3b9d7f5e2c8a6b4d1f",
      "user_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "team_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "total": 8000,
      "balance": 1027,
      "extra_balance": 0,
      "created_at": "2026-11-24T06:40:31.052000+00:00",
      "updated_at": "2026-11-24T06:40:31.052000+00:00",
      "finished_at": "2026-11-24T06:40:31.052000+00:00",
      "type": "free",
      "stripe_subscription_id": null,
      "stripe_price_id": null,
      "billing_period": "month",
      "current_period_end": null,
      "cancel_at_period_end": false,
      "cancel_at": null,
      "scheduled_change": null,
      "last_synced_at": "2026-11-25T10:56:05.702000Z",
      "subscription_currency": null,
      "subscription_status": null,
      "has_used_trial": false,
      "subscription_source": null
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid token"
    }
    

Use `self` as `user_id`: the API key decides whose package you get.

cURL

Python

TypeScript

Go
    
    
    curl --fail https://api.fish.audio/wallet/self/package \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    package = client.account.get_package()
    print(package.type, f"{package.balance} of {package.total} left")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    const pkg = await client.user.get_package();
    console.log(pkg.type, `${pkg.balance} of ${pkg.total} left`);
    
    
    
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
    	pkg, err := client.Account.GetPackage(ctx)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("%s %d of %d left\n", pkg.Type, pkg.Balance, pkg.Total)
    }
    

200

401
    
    
    {
      "_id": "2b8f4d6a0c1e4a3b9d7f5e2c8a6b4d1f",
      "user_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "team_id": "0c4f2a9e7d1b4e8f9a6c3b5d2e7f1a08",
      "total": 8000,
      "balance": 1027,
      "extra_balance": 0,
      "created_at": "2026-11-24T06:40:31.052000+00:00",
      "updated_at": "2026-11-24T06:40:31.052000+00:00",
      "finished_at": "2026-11-24T06:40:31.052000+00:00",
      "type": "free",
      "stripe_subscription_id": null,
      "stripe_price_id": null,
      "billing_period": "month",
      "current_period_end": null,
      "cancel_at_period_end": false,
      "cancel_at": null,
      "scheduled_change": null,
      "last_synced_at": "2026-11-25T10:56:05.702000Z",
      "subscription_currency": null,
      "subscription_status": null,
      "has_used_trial": false,
      "subscription_source": null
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

#### Response

200

application/json

Request fulfilled, document follows

user_id

string

required

type

string

required

total

integer

required

balance

integer

required

created_at

string<date-time>

required

updated_at

string<date-time>

required

finished_at

string<date-time>

required

subscription_source

string | null

Allowed value: `"contract"`

anchor_day

integer | null

UTC day of month used for credit refreshes; clamp to the month's last day. Missing/null falls back to updated_at's UTC day.

stripe_subscription_id

string | null

stripe_price_id

string | null

billing_period

string | null

current_period_end

string<date-time> | null

cancel_at_period_end

boolean | null

cancel_at

string<date-time> | null

scheduled_change

Scheduled Change · object | null

last_synced_at

string<date-time> | null

subscription_currency

string | null

subscription_status

string | null

extra_balance

integer | null

default:0

has_used_trial

boolean

default:false

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/wallet/get-user-package.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/wallet/get-user-package)

[Get API Credit](https://docs.fish.audio/api-reference/endpoint/wallet/get-api-credit)[Get Billing Usage](https://docs.fish.audio/api-reference/endpoint/billing/get-billing-usage)
