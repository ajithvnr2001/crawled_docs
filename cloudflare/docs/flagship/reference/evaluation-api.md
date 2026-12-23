---
url: https://developers.cloudflare.com/flagship/reference/evaluation-api/
title: Evaluation API \u00b7 Cloudflare Flagship docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.744138+00:00
---

# Evaluation API · Cloudflare Flagship docs

> Source: https://developers.cloudflare.com/flagship/reference/evaluation-api/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Flagship](https://developers.cloudflare.com/flagship/)
  3. /Reference
  4. /Evaluation API



# Evaluation API

Last updated Dec 23, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSend scalar query contextSend structured JSON contextUse OFREP endpoints

Use the evaluation API when you cannot use the [Workers binding](https://developers.cloudflare.com/flagship/binding/). The API accepts query parameters or a JSON request body.

## Send scalar query context

The [`GET` endpoint](https://developers.cloudflare.com/api/resources/flagship/subresources/apps/subresources/evaluate/methods/get/) accepts context attributes as query parameters. Use it for scalar context values.

Flagship coerces unambiguous number and boolean query values. For example, `42` becomes a number and `true` becomes a boolean. Other values remain strings.

JSON-looking query values remain strings. A value such as `{"plan":"enterprise"}` does not create a nested object.

## Send structured JSON context

Use `POST` to send nested objects, arrays, or `null`. The following request evaluates `new-checkout` with structured context:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Flagship Read`
  * `Flagship Write`
  * `Flagship Evaluate`

Evaluate flag with JSON contextbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/evaluate" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"flagKey": "new-checkout",
    		"context": {
    				"targetingKey": "user-42",
    				"profile": {
    						"plan": "enterprise"
    				},
    				"tags": [
    						"beta"
    				]
    		}
    	}'

The `POST` response contains the same fields as `GET`:
    
    
    {
    	"flagKey": "new-checkout",
    	"value": true,
    	"variant": "on",
    	"reason": "TARGETING_MATCH"
    }

Invalid context returns a `400` response. Refer to [Limits](https://developers.cloudflare.com/flagship/reference/limits/) and [evaluation error codes](https://developers.cloudflare.com/flagship/reference/evaluation-reasons/#error-codes) for details.

## Use OFREP endpoints

Flagship also supports the [OpenFeature Remote Evaluation Protocol (OFREP) ↗︎](https://openfeature.dev/specification/appendix-c) evaluation endpoints. Use them with an OpenFeature OFREP provider for languages without an official SDK, such as .NET. For more information, refer to [OFREP providers](https://developers.cloudflare.com/flagship/sdk/ofrep/).

[PreviousEvaluation reasons and error codes](https://developers.cloudflare.com/flagship/reference/evaluation-reasons/)[NextCLI commands](https://developers.cloudflare.com/flagship/reference/cli-commands/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/flagship/reference/evaluation-api.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
