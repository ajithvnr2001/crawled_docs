---
url: https://developers.cloudflare.com/resource-tagging/reference/limits/
title: Limits and validation \u00b7 Cloudflare Resource Tagging docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:52.384381+00:00
---

# Limits and validation · Cloudflare Resource Tagging docs

> Source: https://developers.cloudflare.com/resource-tagging/reference/limits/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Resource Tagging](https://developers.cloudflare.com/resource-tagging/)
  3. /[Reference](https://developers.cloudflare.com/resource-tagging/reference/)
  4. /Limits and validation



# Limits and validation

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAPI limitsCase sensitivityTag key validation Allowed Not allowed ExamplesPaginationUsage attributionCloudflare-managed API token

## API limits

Limit | Value | Error code  
---|---|---  
Maximum tags per account | 100,000 | N/A  
Maximum tag key length | 256 characters | `1011`  
Maximum tag value length | 1,024 characters | `1012`  
Maximum tag filters per query | 20 | `1010`  
Maximum OR values per filter | 10 | `1013`  
Results per page | 100 (fixed) | N/A  
  
[Access service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/#tag-service-tokens) have resource-specific limits: up to five tags per token, with keys and values each limited to 256 characters.

When a limit is exceeded, the API returns `400 Bad Request` with the corresponding error code.

During the beta, each account is limited to 10,000 total tags. If you need a higher limit, contact [Cloudflare support](https://developers.cloudflare.com/support/contacting-cloudflare-support/).

## Case sensitivity

Tag keys and values are case-sensitive. `Environment`, `environment`, and `ENVIRONMENT` are treated as three distinct keys. Be consistent with casing conventions across your organization to avoid duplicate keys.

## Tag key validation

Tag keys must follow these character rules:

### Allowed

  * Unicode letters (any language)
  * Unicode digits (0-9)
  * Underscores (`_`)
  * Periods (`.`)
  * Hyphens (`-`)



### Not allowed

  * Empty strings
  * Spaces
  * Special characters (except `_`, `.`, `-`)



### Examples

Key | Valid | Reason  
---|---|---  
`environment` | Yes | Letters only  
`team_name` | Yes | Underscore  
`cost-center` | Yes | Hyphen  
`owner.email` | Yes | Period  
`env123` | Yes | Letters and digits  
`env name` | **No** | Contains space  
`team@work` | **No** | Special character `@`  
(empty) | **No** | Empty string  
  
Invalid tag keys return `400 Bad Request` with error code `1014`.

## Pagination

List endpoints use cursor-based pagination with a fixed page size of 100. The page size is not configurable.

Paginated endpoints:

  * `GET /accounts/{account_id}/tags/keys`
  * `GET /accounts/{account_id}/tags/resources`
  * `GET /accounts/{account_id}/tags/values/{tag_key}`



Refer to [Filter resources by tag](https://developers.cloudflare.com/resource-tagging/how-to/filter-resources/#pagination) for pagination examples.

## Usage attribution

Cloudflare adds tags to R2 and Queues usage records when the usage is recorded. Some usage may not have the tags you expect:

  * **Tag changes are not instant.** The Tagging API saves your tags before they are available for usage attribution. Operations shortly after a change can be recorded with the previous tags, or with no tags. A `GET` request that returns the new tags does not mean new usage has them.
  * **Tagging an R2 bucket creates a billed operation.** Before saving tags on an R2 bucket, Cloudflare checks that the bucket exists. Each tag update records a `HeadBucket` request, which is a billed [Class B operation](https://developers.cloudflare.com/r2/pricing/#class-b-operations). This request carries the bucket's previous tags, or no tags if you are tagging the bucket for the first time.



To reduce untagged usage, create and tag resources when you onboard a tenant, not when the tenant first uses them.

## Cloudflare-managed API token

Your account may include an account API token named `Cloudflare Resource Tagging System - Read Only`. Resource Tagging creates this token to check whether tagged resources still exist.

Cloudflare manages this token and does not show you its value. You do not need to create or rotate it.

[PreviousSupported resource types](https://developers.cloudflare.com/resource-tagging/reference/resource-types/)[NextError codes](https://developers.cloudflare.com/resource-tagging/reference/error-codes/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/resource-tagging/reference/limits.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
