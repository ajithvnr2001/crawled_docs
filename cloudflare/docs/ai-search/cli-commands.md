---
url: https://developers.cloudflare.com/ai-search/cli-commands/
title: CLI commands \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:42.396390+00:00
---

# CLI commands · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/cli-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /CLI commands



# CLI commands

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Manage AI Search resources from the command line using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) or [Wrangler](https://developers.cloudflare.com/workers/wrangler/).

## `ai-search chat-completions`

Performs a chat completion request against an AI Search instance, using indexed content as context for generating responses.
    
    
    cf ai-search chat-completions <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--ai-search-options-cache-cache-threshold``"super_strict_match" | "close_enough" | "flexible_friend" | "anything_goes"`

The ai_search_options.cache.cache_threshold field

  * `--ai-search-options-cache-enabled``boolean`

The ai_search_options.cache.enabled field

  * `--ai-search-options-custom-metadata``string`

Metadata added to AI Gateway logs for requests this operation triggers. Accepts up to 2 string, number, or boolean entries. Reserved keys: 'ai-search', 'task', 'origin', and any key beginning with 'cf.'. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": (string | number | boolean)}.

  * `--ai-search-options-query-rewrite-enabled``boolean`

The ai_search_options.query_rewrite.enabled field

  * `--ai-search-options-query-rewrite-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--ai-search-options-query-rewrite-rewrite-prompt``string`

The ai_search_options.query_rewrite.rewrite_prompt field

  * `--ai-search-options-reranking-enabled``boolean`

The ai_search_options.reranking.enabled field

  * `--ai-search-options-reranking-match-threshold``number`

Minimum reranker relevance score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.

  * `--ai-search-options-reranking-model``string`

The ai_search_options.reranking.model field

  * `--ai-search-options-retrieval-boost-by``string`

Metadata fields to boost search results by. Overrides the instance-level boost_by config. Direction defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"field": string, "direction"?: "asc" | "desc" | "exists" | ...more}]. ? marks optional keys.

  * `--ai-search-options-retrieval-context-expansion``number`

The ai_search_options.retrieval.context_expansion field

  * `--ai-search-options-retrieval-filters``string`

The ai_search_options.retrieval.filters field. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": unknown}.

  * `--ai-search-options-retrieval-fusion-method``"max" | "rrf"`

The ai_search_options.retrieval.fusion_method field

  * `--ai-search-options-retrieval-keyword-match-mode``"and" | "or"`

Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted, falls back to the instance-level retrieval_options.keyword_match_mode, then to 'and'.

  * `--ai-search-options-retrieval-match-threshold``number`

Minimum similarity score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.

  * `--ai-search-options-retrieval-max-num-results``number`

Maximum number of results to return. When omitted, falls back to the instance-level max_num_results, then to 10.

  * `--ai-search-options-retrieval-retrieval-type``"vector" | "keyword" | "hybrid"`

The ai_search_options.retrieval.retrieval_type field

  * `--ai-search-options-retrieval-return-on-failure``boolean`

The ai_search_options.retrieval.return_on_failure field

  * `--messages``string` required

The messages field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"content": (string | [{...}] | null), "role": "system" | "developer" | "user" | ...more, "<key>": unknown}].

  * `--model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--stream``boolean`

The stream field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search create`

Create a new AI Search instance with the given configuration. If type is omitted or null, a non-blank HTTP(S) source infers web-crawler and any other source infers r2; r2 sources must name an existing bucket. A missing or blank source without a type creates a managed upload-only instance.
    
    
    cf ai-search create <id> [options]

  * `<ID>``string` required

Unique ID for the new AI Search instance.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--ai-gateway-id``string`

The ai_gateway_id field

  * `--ai-search-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--cache``boolean` default: true

The cache field

  * `--cache-threshold``"super_strict_match" | "close_enough" | "flexible_friend" | "anything_goes"` default: close_enough

The cache_threshold field

  * `--cache-ttl``number` default: 172800

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

  * `--chunk``boolean` default: true

The chunk field

  * `--chunk-overlap``number` default: 10

The chunk_overlap field

  * `--chunk-size``number`

The chunk_size field

  * `--custom-metadata``string`

The custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"data_type": "text" | "number" | "boolean" | ...more, "field_name": string}].

  * `--embedding-model``string`

The embedding_model field

  * `--fusion-method``"max" | "rrf"` default: rrf

The fusion_method field

  * `--hybrid-search-enabled``boolean`

Deprecated — use index_method instead. Defaults to true for new instances; set false to create a vector-only instance.

  * `--index-method-keyword``boolean`

Enable keyword (BM25) storage backend.

  * `--index-method-vector``boolean`

Enable vector (embedding) storage backend.

  * `--indexing-options-file-summary``boolean`

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item's context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance's AI Gateway. Changing this triggers a full re-index. Defaults to false.

  * `--indexing-options-keyword-tokenizer``"porter" | "trigram"`

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this triggers a full re-index. Defaults to porter.

  * `--indexing-options-use-ocr``boolean`

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

  * `--max-num-results``number` default: 10

The max_num_results field

  * `--metadata-created-from-aisearch-wizard``boolean`

The metadata.created_from_aisearch_wizard field

  * `--metadata-created-from-emdash-plugin-type``"native" | "rest"`

The metadata.created_from_emdash_plugin.type field

  * `--metadata-created-from-emdash-plugin-version``string`

The metadata.created_from_emdash_plugin.version field

  * `--metadata-worker-domain``string`

The metadata.worker_domain field

  * `--public-endpoint-params-authorized-hosts``string`

The public_endpoint_params.authorized_hosts field

  * `--public-endpoint-params-chat-completions-endpoint-disabled``boolean`

Disable chat completions endpoint for this public endpoint.

  * `--public-endpoint-params-custom-domains``string`

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

  * `--public-endpoint-params-default-domain-enabled``boolean`

When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.

  * `--public-endpoint-params-enabled``boolean`

The public_endpoint_params.enabled field

  * `--public-endpoint-params-mcp-description``string`

The public_endpoint_params.mcp.description field

  * `--public-endpoint-params-mcp-disabled``boolean`

Disable MCP endpoint for this public endpoint.

  * `--public-endpoint-params-rate-limit-period-ms``number`

The public_endpoint_params.rate_limit.period_ms field

  * `--public-endpoint-params-rate-limit-requests``number`

The public_endpoint_params.rate_limit.requests field

  * `--public-endpoint-params-rate-limit-technique``"fixed" | "sliding"`

The public_endpoint_params.rate_limit.technique field

  * `--public-endpoint-params-search-endpoint-disabled``boolean`

Disable search endpoint for this public endpoint.

  * `--reranking``boolean` default: false

The reranking field

  * `--reranking-model``string`

The reranking_model field

  * `--retrieval-options-boost-by``string`

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to 'asc' for numeric/datetime fields and 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"field": string, "direction"?: "asc" | "desc" | "exists" | ...more}]. ? marks optional keys.

  * `--retrieval-options-keyword-match-mode``"and" | "or"`

Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to 'and'.

  * `--rewrite-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--rewrite-query``boolean` default: false

The rewrite_query field

  * `--score-threshold``number`

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

  * `--source``string`

R2 bucket name or HTTP(S) root website URL to index. When type is omitted, the source determines it.

  * `--source-params-d1-query``string`

Read-only SELECT query run against the D1 database. It must return an `id` column that uniquely identifies each row. Columns named `title` and `content` set the document title and body, and up to 5 `meta_*` columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance's token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

  * `--source-params-d1-template``"labelled" | "content_only" | "key_value" | "json"`

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content_only renders the title and content (labelled fields only when there is no content); key_value renders every column as name: value; json renders every column as a JSON object.

  * `--source-params-exclude-items``string`

List of path patterns to exclude. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /admin/** matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

  * `--source-params-include-items``string`

List of path patterns to include. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /blog/** matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

  * `--source-params-prefix``string`

The source_params.prefix field

  * `--source-params-r2-jurisdiction``string`

The source_params.r2_jurisdiction field

  * `--source-params-web-crawler-discover-options-depth``number`

Maximum link-follow depth from the seed URL.

  * `--source-params-web-crawler-discover-options-include-external-links``boolean`

Follow links that point outside the source domain. Must stay `false` because discover crawls only cover the zone you own.

  * `--source-params-web-crawler-discover-options-include-subdomains``boolean`

Follow links to subdomains of the source host.

  * `--source-params-web-crawler-discover-options-limit``number`

Maximum number of pages to crawl (1-100000).

  * `--source-params-web-crawler-discover-options-max-age``number`

Maximum content age in seconds to accept (0–604800).

  * `--source-params-web-crawler-discover-options-source``"all" | "sitemaps" | "links"`

Where the crawler looks for URLs: 'sitemaps' reads sitemap XML only, 'links' follows page links only, 'all' does both.

  * `--source-params-web-crawler-parse-options-browser-rendering-wait-until``"load" | "domcontentloaded" | "networkidle0" | "networkidle2"`

Page load event Browser Rendering waits for before capturing content. Defaults to `networkidle2` when omitted. Use `load` or `domcontentloaded` for pages that keep network connections open and never reach network idle. Ignored when `use_browser_rendering` is false.

  * `--source-params-web-crawler-parse-options-content-selector``string`

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"path": string, "selector": string}].

  * `--source-params-web-crawler-parse-options-include-headers``string`

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": string}.

  * `--source-params-web-crawler-parse-options-include-images``boolean`

The source_params.web_crawler.parse_options.include_images field

  * `--source-params-web-crawler-parse-options-specific-sitemaps``string`

List of specific sitemap URLs to use for crawling. Only valid when parse_type is 'sitemap'.

  * `--source-params-web-crawler-parse-options-use-browser-rendering``boolean`

The source_params.web_crawler.parse_options.use_browser_rendering field

  * `--source-params-web-crawler-parse-type``"sitemap" | "discover"`

How the crawler finds URLs. 'sitemap' reads XML sitemaps; 'discover' follows links recursively and requires the source to belong to a Verified zone on this account.

  * `--sync-interval``number`

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

  * `--token-id``string`

The token_id field

  * `--type``"r2" | "web-crawler" | "d1"`

Data source type: r2 or web-crawler.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search delete`

Deletes an AI Search instance and all its indexed data permanently.
    
    
    cf ai-search delete <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `ai-search get`

Retrieve the configuration and status of an AI Search instance.
    
    
    cf ai-search get <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search items chunks`

Lists chunks for a specific item in an AI Search instance, including their text content.
    
    
    cf ai-search items chunks <item-id> [options]

  * `<ITEM-ID>``string` required

Indexed item ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--limit``number`

Limit

  * `--offset``number`

Offset

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search items delete`

Deletes a file from a managed AI Search instance and removes its indexed data.
    
    
    cf ai-search items delete <item-id> [options]

  * `<ITEM-ID>``string` required

Indexed item ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `ai-search items download`

Downloads the raw file content for a specific item from the managed AI Search instance storage.
    
    
    cf ai-search items download <item-id> [options]

  * `<ITEM-ID>``string` required

Indexed item ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--text``boolean` default: false

Decode the response body as UTF-8 text instead of writing raw bytes




## `ai-search items get`

Retrieves a specific indexed item from an AI Search instance.
    
    
    cf ai-search items get <item-id> [options]

  * `<ITEM-ID>``string` required

Indexed item ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search items list`

Lists indexed items in an AI Search instance.
    
    
    cf ai-search items list [options]

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--page``number`

Page

  * `--per-page``number`

Per page

  * `--search``string`

Search

  * `--sort-by``"status" | "modified_at"`

Sort order for items. "status" (default) sorts items according to status priority, then last_seen_at. "modified_at" sorts items according to file modification time (most recent first), falling back to created_at.

  * `--status``"queued" | "running" | "completed" | "error" | "skipped" | "outdated"`

Status

  * `--source``string`

Return only items with this source_id. Use "builtin" for uploaded files, or a source identifier like "web-crawler:<https://example.com>".

  * `--metadata-filter``string`

JSON-encoded metadata filter using Vectorize filter syntax. Examples: {"folder":"reports/"}, {"timestamp":{"$gte":1700000000000}}, {"folder":{"$in":["docs/","reports/"]}}.

  * `--item-id``string`

Return only the item with this unique ID. Returns at most one item.

  * `--key``string`

Return only items with this exact key (object key / filename). Each key is unique within a source, so combine with `source` to disambiguate across data sources.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search items logs`

Lists processing logs for a specific item in an AI Search instance.
    
    
    cf ai-search items logs <item-id> [options]

  * `<ITEM-ID>``string` required

Indexed item ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--limit``number`

Limit

  * `--cursor``string`

Cursor

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search items sync`

Synchronizes an item to an AI Search instance index.
    
    
    cf ai-search items sync <item-id> [options]

  * `<ITEM-ID>``string` required

Indexed item ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--next-action``"INDEX"` required

The next_action field

  * `--wait-for-completion``boolean`

Wait for indexing before responding. After processing, vector-indexed instances use any time remaining in a 25s wait budget to confirm Vectorize ingestion. Processing itself continues uninterrupted and can exceed that budget. If confirmation times out, the response returns the current item state and background indexing continues. Defaults to false.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search items upload`

Uploads a file to a managed AI Search instance via multipart/form-data.
    
    
    cf ai-search items upload <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)

  * `--file``string`

Path to a file to upload as the request body

  * `--metadata``string`

JSON string of custom metadata key-value pairs.

  * `--wait-for-completion``boolean`

Wait for indexing before responding. After processing, vector-indexed instances use any time remaining in a 25s wait budget to confirm Vectorize ingestion. Processing itself continues uninterrupted and can exceed that budget. If confirmation times out, the response returns the current item state and background indexing continues. Defaults to false.




## `ai-search items upsert`

Creates or updates an indexed item in an AI Search instance.
    
    
    cf ai-search items upsert <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--key``string` required

Item key / filename. Must not exceed 128 characters.

  * `--next-action``"INDEX"` required

The next_action field

  * `--wait-for-completion``boolean`

Wait for indexing before responding. After processing, vector-indexed instances use any time remaining in a 25s wait budget to confirm Vectorize ingestion. Processing itself continues uninterrupted and can exceed that budget. If confirmation times out, the response returns the current item state and background indexing continues. Defaults to false.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search jobs cancel`

Cancels an in-progress indexing job for an AI Search instance.
    
    
    cf ai-search jobs cancel <job-id> [options]

  * `<JOB-ID>``string` required

Indexing job ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--action``"cancel"` required

The action field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search jobs create`

Creates a new indexing job for an AI Search instance.
    
    
    cf ai-search jobs create <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--description``string`

Optional description for the indexing job.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search jobs get`

Retrieves details for a specific AI Search indexing job.
    
    
    cf ai-search jobs get <job-id> [options]

  * `<JOB-ID>``string` required

Indexing job ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search jobs list`

Lists indexing jobs for an AI Search instance.
    
    
    cf ai-search jobs list [options]

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--page``number`

Page

  * `--per-page``number`

Per page

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search jobs logs`

Lists log entries for an AI Search indexing job.
    
    
    cf ai-search jobs logs <job-id> [options]

  * `<JOB-ID>``string` required

Indexing job ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--instance-id``string` required

AI Search instance ID.

  * `--page``number`

Page

  * `--per-page``number`

Per page

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search list`

Lists all AI Search instances in the account.
    
    
    cf ai-search list [options]

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--page``number`

Page number (1-indexed).

  * `--per-page``number`

Number of results per page.

  * `--search``string`

Filter instances whose id contains this string (case-insensitive).

  * `--hostname``string`

Return only instances with this exact Search for Agents hostname (case-insensitive).

  * `--order-by``"created_at"`

Field to order results by.

  * `--order-by-direction``"asc" | "desc"`

Order direction.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search move`

Moves an instance from its current namespace to the specified target namespace. Use 'default' with --destination-namespace to move the instance back to the default namespace. Fails with 400 if the target namespace already has an instance with the same id (ids must be unique within a namespace — the same id can exist in different namespaces).
    
    
    cf ai-search move <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--source-namespace``string` default: default

Namespace currently containing the instance.

  * `--destination-namespace``string` required

Namespace to move the instance into.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search multi-chat-completions`

Performs a chat completion request against multiple AI Search instances in parallel, merging retrieved content as context for generating a response.
    
    
    cf ai-search multi-chat-completions [options]

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--ai-search-options-cache-cache-threshold``"super_strict_match" | "close_enough" | "flexible_friend" | "anything_goes"`

The ai_search_options.cache.cache_threshold field

  * `--ai-search-options-cache-enabled``boolean`

The ai_search_options.cache.enabled field

  * `--ai-search-options-custom-metadata``string`

Metadata added to AI Gateway logs for requests this operation triggers. Accepts up to 2 string, number, or boolean entries. Reserved keys: 'ai-search', 'task', 'origin', and any key beginning with 'cf.'. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": (string | number | boolean)}.

  * `--ai-search-options-instance-ids``string` required

The ai_search_options.instance_ids field

  * `--ai-search-options-query-rewrite-enabled``boolean`

The ai_search_options.query_rewrite.enabled field

  * `--ai-search-options-query-rewrite-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--ai-search-options-query-rewrite-rewrite-prompt``string`

The ai_search_options.query_rewrite.rewrite_prompt field

  * `--ai-search-options-reranking-enabled``boolean`

The ai_search_options.reranking.enabled field

  * `--ai-search-options-reranking-match-threshold``number`

Minimum reranker relevance score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.

  * `--ai-search-options-reranking-model``string`

The ai_search_options.reranking.model field

  * `--ai-search-options-retrieval-boost-by``string`

Metadata fields to boost search results by. Overrides the instance-level boost_by config. Direction defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"field": string, "direction"?: "asc" | "desc" | "exists" | ...more}]. ? marks optional keys.

  * `--ai-search-options-retrieval-context-expansion``number`

The ai_search_options.retrieval.context_expansion field

  * `--ai-search-options-retrieval-filters``string`

The ai_search_options.retrieval.filters field. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": unknown}.

  * `--ai-search-options-retrieval-fusion-method``"max" | "rrf"`

The ai_search_options.retrieval.fusion_method field

  * `--ai-search-options-retrieval-keyword-match-mode``"and" | "or"`

Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted, falls back to the instance-level retrieval_options.keyword_match_mode, then to 'and'.

  * `--ai-search-options-retrieval-match-threshold``number`

Minimum score a chunk must reach to be returned. When omitted, each instance's chunks are filtered by that instance's score_threshold, capped at the lower of the first instance's score_threshold and 0.4.

  * `--ai-search-options-retrieval-max-num-results``number`

Maximum number of merged results to return. When omitted, defaults to the first instance's max_num_results, then 10.

  * `--ai-search-options-retrieval-retrieval-type``"vector" | "keyword" | "hybrid"`

The ai_search_options.retrieval.retrieval_type field

  * `--ai-search-options-retrieval-return-on-failure``boolean`

The ai_search_options.retrieval.return_on_failure field

  * `--messages``string` required

The messages field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"content": (string | [{...}] | null), "role": "system" | "developer" | "user" | ...more, "<key>": unknown}].

  * `--model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--stream``boolean`

The stream field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search multi-search`

Performs a semantic search query against multiple AI Search instances in parallel, merging the retrieved results into a single ranked response.
    
    
    cf ai-search multi-search [query] [options]

  * `[QUERY]``string`

Text to search for.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--ai-search-options-cache-cache-threshold``"super_strict_match" | "close_enough" | "flexible_friend" | "anything_goes"`

The ai_search_options.cache.cache_threshold field

  * `--ai-search-options-cache-enabled``boolean`

The ai_search_options.cache.enabled field

  * `--ai-search-options-custom-metadata``string`

Metadata added to AI Gateway logs for requests this operation triggers. Accepts up to 2 string, number, or boolean entries. Reserved keys: 'ai-search', 'task', 'origin', and any key beginning with 'cf.'. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": (string | number | boolean)}.

  * `--ai-search-options-instance-ids``string` required

The ai_search_options.instance_ids field

  * `--ai-search-options-query-rewrite-enabled``boolean`

The ai_search_options.query_rewrite.enabled field

  * `--ai-search-options-query-rewrite-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--ai-search-options-query-rewrite-rewrite-prompt``string`

The ai_search_options.query_rewrite.rewrite_prompt field

  * `--ai-search-options-reranking-enabled``boolean`

The ai_search_options.reranking.enabled field

  * `--ai-search-options-reranking-match-threshold``number`

Minimum reranker relevance score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.

  * `--ai-search-options-reranking-model``string`

The ai_search_options.reranking.model field

  * `--ai-search-options-retrieval-boost-by``string`

Metadata fields to boost search results by. Overrides the instance-level boost_by config. Direction defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"field": string, "direction"?: "asc" | "desc" | "exists" | ...more}]. ? marks optional keys.

  * `--ai-search-options-retrieval-context-expansion``number`

The ai_search_options.retrieval.context_expansion field

  * `--ai-search-options-retrieval-filters``string`

The ai_search_options.retrieval.filters field. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": unknown}.

  * `--ai-search-options-retrieval-fusion-method``"max" | "rrf"`

The ai_search_options.retrieval.fusion_method field

  * `--ai-search-options-retrieval-keyword-match-mode``"and" | "or"`

Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted, falls back to the instance-level retrieval_options.keyword_match_mode, then to 'and'.

  * `--ai-search-options-retrieval-match-threshold``number`

Minimum score a chunk must reach to be returned. When omitted, each instance's chunks are filtered by that instance's score_threshold, capped at 0.4.

  * `--ai-search-options-retrieval-max-num-results``number`

Maximum number of merged results to return. When omitted, defaults to the sum of the searched instances' max_num_results (each falling back to 10), up to 50.

  * `--ai-search-options-retrieval-retrieval-type``"vector" | "keyword" | "hybrid"`

The ai_search_options.retrieval.retrieval_type field

  * `--ai-search-options-retrieval-return-on-failure``boolean`

The ai_search_options.retrieval.return_on_failure field

  * `--messages``string`

OpenAI-compatible message array. For multimodal queries, set the last user message's `content` to an array of typed parts: `[{type:'text', text:'…'}, {type:'image_url', image_url:{url:'…'}}]`. Image inputs require the RAG's embedding_model to declare 'image' in supported_modalities. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"content": (string | [{...}] | null), "role": "system" | "developer" | "user" | ...more, "<key>": unknown}].

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search namespace create`

Create a namespace for organizing AI Search instances.
    
    
    cf ai-search namespace create <namespace> [options]

  * `<NAMESPACE>``string` required

Name for the new namespace.

  * `--description``string`

Optional description for the namespace. Max 256 characters.

  * `--public-endpoint-params-authorized-hosts``string`

The public_endpoint_params.authorized_hosts field

  * `--public-endpoint-params-chat-completions-endpoint-disabled``boolean`

Disable chat completions endpoint for this public endpoint.

  * `--public-endpoint-params-custom-domains``string`

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

  * `--public-endpoint-params-default-domain-enabled``boolean`

When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.

  * `--public-endpoint-params-enabled``boolean`

The public_endpoint_params.enabled field

  * `--public-endpoint-params-instances-allowed``string`

Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account's multi-instance search limit.

  * `--public-endpoint-params-mcp-description``string`

The public_endpoint_params.mcp.description field

  * `--public-endpoint-params-mcp-disabled``boolean`

Disable MCP endpoint for this public endpoint.

  * `--public-endpoint-params-rate-limit-period-ms``number`

The public_endpoint_params.rate_limit.period_ms field

  * `--public-endpoint-params-rate-limit-requests``number`

The public_endpoint_params.rate_limit.requests field

  * `--public-endpoint-params-rate-limit-technique``"fixed" | "sliding"`

The public_endpoint_params.rate_limit.technique field

  * `--public-endpoint-params-search-endpoint-disabled``boolean`

Disable search endpoint for this public endpoint.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search namespace delete`

Deletes a namespace permanently. The namespace must not contain any instances (instances whose deletion is still in progress do not count), and the default namespace cannot be deleted.
    
    
    cf ai-search namespace delete <namespace>

  * `<NAMESPACE>``string` required

Namespace to delete.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `ai-search namespace get`

Retrieve a namespace and its description.
    
    
    cf ai-search namespace get <namespace>

  * `<NAMESPACE>``string` required

Namespace to retrieve.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search namespace list`

Lists namespaces in the account, including their descriptions and creation times.
    
    
    cf ai-search namespace list [options]

  * `--page``number`

Page number (1-indexed).

  * `--per-page``number`

Number of results per page.

  * `--search``string`

Filter namespaces whose name or description contains this string (case-insensitive).

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search namespace update`

Updates the description and/or the public endpoint configuration of an existing namespace. The default namespace's description cannot be modified, but its public endpoint can.
    
    
    cf ai-search namespace update <namespace> [options]

  * `<NAMESPACE>``string` required

Namespace to update.

  * `--description``string`

Optional description for the namespace. Max 256 characters.

  * `--public-endpoint-params-authorized-hosts``string`

The public_endpoint_params.authorized_hosts field

  * `--public-endpoint-params-chat-completions-endpoint-disabled``boolean`

Disable chat completions endpoint for this public endpoint.

  * `--public-endpoint-params-custom-domains``string`

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

  * `--public-endpoint-params-default-domain-enabled``boolean`

When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.

  * `--public-endpoint-params-enabled``boolean`

The public_endpoint_params.enabled field

  * `--public-endpoint-params-instances-allowed``string`

Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account's multi-instance search limit.

  * `--public-endpoint-params-mcp-description``string`

The public_endpoint_params.mcp.description field

  * `--public-endpoint-params-mcp-disabled``boolean`

Disable MCP endpoint for this public endpoint.

  * `--public-endpoint-params-rate-limit-period-ms``number`

The public_endpoint_params.rate_limit.period_ms field

  * `--public-endpoint-params-rate-limit-requests``number`

The public_endpoint_params.rate_limit.requests field

  * `--public-endpoint-params-rate-limit-technique``"fixed" | "sliding"`

The public_endpoint_params.rate_limit.technique field

  * `--public-endpoint-params-search-endpoint-disabled``boolean`

Disable search endpoint for this public endpoint.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search purge-cache`

Purges all cached search results for an AI Search instance. A new internal cache key is generated, immediately orphaning all prior cached entries.
    
    
    cf ai-search purge-cache <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search search`

Executes a semantic search query against an AI Search instance to find relevant indexed content.
    
    
    cf ai-search search <instance-id> [query] [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `[QUERY]``string`

Text to search for.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--ai-search-options-cache-cache-threshold``"super_strict_match" | "close_enough" | "flexible_friend" | "anything_goes"`

The ai_search_options.cache.cache_threshold field

  * `--ai-search-options-cache-enabled``boolean`

The ai_search_options.cache.enabled field

  * `--ai-search-options-custom-metadata``string`

Metadata added to AI Gateway logs for requests this operation triggers. Accepts up to 2 string, number, or boolean entries. Reserved keys: 'ai-search', 'task', 'origin', and any key beginning with 'cf.'. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": (string | number | boolean)}.

  * `--ai-search-options-query-rewrite-enabled``boolean`

The ai_search_options.query_rewrite.enabled field

  * `--ai-search-options-query-rewrite-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--ai-search-options-query-rewrite-rewrite-prompt``string`

The ai_search_options.query_rewrite.rewrite_prompt field

  * `--ai-search-options-reranking-enabled``boolean`

The ai_search_options.reranking.enabled field

  * `--ai-search-options-reranking-match-threshold``number`

Minimum reranker relevance score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.

  * `--ai-search-options-reranking-model``string`

The ai_search_options.reranking.model field

  * `--ai-search-options-retrieval-boost-by``string`

Metadata fields to boost search results by. Overrides the instance-level boost_by config. Direction defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"field": string, "direction"?: "asc" | "desc" | "exists" | ...more}]. ? marks optional keys.

  * `--ai-search-options-retrieval-context-expansion``number`

The ai_search_options.retrieval.context_expansion field

  * `--ai-search-options-retrieval-filters``string`

The ai_search_options.retrieval.filters field. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": unknown}.

  * `--ai-search-options-retrieval-fusion-method``"max" | "rrf"`

The ai_search_options.retrieval.fusion_method field

  * `--ai-search-options-retrieval-keyword-match-mode``"and" | "or"`

Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted, falls back to the instance-level retrieval_options.keyword_match_mode, then to 'and'.

  * `--ai-search-options-retrieval-match-threshold``number`

Minimum similarity score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.

  * `--ai-search-options-retrieval-max-num-results``number`

Maximum number of results to return. When omitted, falls back to the instance-level max_num_results, then to 10.

  * `--ai-search-options-retrieval-retrieval-type``"vector" | "keyword" | "hybrid"`

The ai_search_options.retrieval.retrieval_type field

  * `--ai-search-options-retrieval-return-on-failure``boolean`

The ai_search_options.retrieval.return_on_failure field

  * `--messages``string`

OpenAI-compatible message array. For multimodal queries, set the last user message's `content` to an array of typed parts: `[{type:'text', text:'…'}, {type:'image_url', image_url:{url:'…'}}]`. Image inputs require the RAG's embedding_model to declare 'image' in supported_modalities. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"content": (string | [{...}] | null), "role": "system" | "developer" | "user" | ...more, "<key>": unknown}].

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search stats`

Retrieve usage and indexing statistics for an AI Search instance.
    
    
    cf ai-search stats <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search tokens create`

Create a stored Cloudflare credential for an AI Search instance to access its data source.
    
    
    cf ai-search tokens create <name> [options]

  * `<NAME>``string` required

Human-readable name for the credential.

  * `--api-token-id``string` required

Cloudflare API token ID.

  * `--api-token``string` required

Cloudflare API token value.

  * `--legacy``boolean` default: true

Whether the credential uses the legacy API key format.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search tokens delete`

Deletes a stored AI Search credential permanently. Credentials in use by an instance cannot be deleted.
    
    
    cf ai-search tokens delete <token-id>

  * `<TOKEN-ID>``string` required

Stored credential record ID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `ai-search tokens get`

Retrieve a stored AI Search credential without exposing its secret.
    
    
    cf ai-search tokens get <token-id>

  * `<TOKEN-ID>``string` required

Stored credential record ID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search tokens list`

Lists stored AI Search credentials in the account without exposing their secrets.
    
    
    cf ai-search tokens list [options]

  * `--page``number`

Page number (1-indexed).

  * `--per-page``number`

Number of results per page.

  * `--search``string`

Filter tokens whose name contains this string (case-insensitive).

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `ai-search tokens update`

Replace a stored AI Search credential and invalidate cached credentials for instances that use it.
    
    
    cf ai-search tokens update <token-id> [options]

  * `<TOKEN-ID>``string` required

Stored credential record ID.

  * `--api-token-id``string` required

Cloudflare API token ID.

  * `--api-token``string` required

Cloudflare API token value.

  * `--legacy``boolean`

Whether the credential uses the legacy API key format.

  * `--name``string` required

Human-readable name for the credential.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search update`

Updates the configuration of an AI Search instance.
    
    
    cf ai-search update <instance-id> [options]

  * `<INSTANCE-ID>``string` required

AI Search instance ID.

  * `--namespace``string` default: default

Namespace to use for this operation.

  * `--ai-gateway-id``string`

The ai_gateway_id field

  * `--ai-search-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--cache``boolean`

The cache field

  * `--cache-threshold``"super_strict_match" | "close_enough" | "flexible_friend" | "anything_goes"`

The cache_threshold field

  * `--cache-ttl``number`

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

  * `--chunk``boolean`

The chunk field

  * `--chunk-overlap``number`

The chunk_overlap field

  * `--chunk-size``number`

The chunk_size field

  * `--custom-metadata``string`

The custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"data_type": "text" | "number" | "boolean" | ...more, "field_name": string}].

  * `--embedding-model``string`

The embedding_model field

  * `--fusion-method``"max" | "rrf"`

The fusion_method field

  * `--index-method-keyword``boolean`

Enable keyword (BM25) storage backend.

  * `--index-method-vector``boolean`

Enable vector (embedding) storage backend.

  * `--indexing-options-file-summary``boolean`

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item's context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance's AI Gateway. Changing this triggers a full re-index. Defaults to false.

  * `--indexing-options-keyword-tokenizer``"porter" | "trigram"`

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this triggers a full re-index. Defaults to porter.

  * `--indexing-options-use-ocr``boolean`

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

  * `--max-num-results``number`

The max_num_results field

  * `--metadata-created-from-aisearch-wizard``boolean`

The metadata.created_from_aisearch_wizard field

  * `--metadata-created-from-emdash-plugin-type``"native" | "rest"`

The metadata.created_from_emdash_plugin.type field

  * `--metadata-created-from-emdash-plugin-version``string`

The metadata.created_from_emdash_plugin.version field

  * `--metadata-worker-domain``string`

The metadata.worker_domain field

  * `--paused``boolean`

The paused field

  * `--public-endpoint-params-authorized-hosts``string`

The public_endpoint_params.authorized_hosts field

  * `--public-endpoint-params-chat-completions-endpoint-disabled``boolean`

Disable chat completions endpoint for this public endpoint.

  * `--public-endpoint-params-custom-domains``string`

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

  * `--public-endpoint-params-default-domain-enabled``boolean`

When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.

  * `--public-endpoint-params-enabled``boolean`

The public_endpoint_params.enabled field

  * `--public-endpoint-params-mcp-description``string`

The public_endpoint_params.mcp.description field

  * `--public-endpoint-params-mcp-disabled``boolean`

Disable MCP endpoint for this public endpoint.

  * `--public-endpoint-params-rate-limit-period-ms``number`

The public_endpoint_params.rate_limit.period_ms field

  * `--public-endpoint-params-rate-limit-requests``number`

The public_endpoint_params.rate_limit.requests field

  * `--public-endpoint-params-rate-limit-technique``"fixed" | "sliding"`

The public_endpoint_params.rate_limit.technique field

  * `--public-endpoint-params-search-endpoint-disabled``boolean`

Disable search endpoint for this public endpoint.

  * `--reranking``boolean`

The reranking field

  * `--reranking-model``string`

The reranking_model field

  * `--retrieval-options-boost-by``string`

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to 'asc' for numeric/datetime fields and 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"field": string, "direction"?: "asc" | "desc" | "exists" | ...more}]. ? marks optional keys.

  * `--retrieval-options-keyword-match-mode``"and" | "or"`

Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to 'and'.

  * `--rewrite-model``string`

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

  * `--rewrite-query``boolean`

The rewrite_query field

  * `--score-threshold``number`

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

  * `--source``string`

R2 bucket name or HTTP(S) root website URL to index.

  * `--source-params-d1-query``string`

Read-only SELECT query run against the D1 database. It must return an `id` column that uniquely identifies each row. Columns named `title` and `content` set the document title and body, and up to 5 `meta_*` columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance's token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored. Omit to keep the stored query.

  * `--source-params-d1-template``"labelled" | "content_only" | "key_value" | "json"`

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content_only renders the title and content (labelled fields only when there is no content); key_value renders every column as name: value; json renders every column as a JSON object. Omit to keep the stored template.

  * `--source-params-exclude-items``string`

List of path patterns to exclude. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /admin/** matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

  * `--source-params-include-items``string`

List of path patterns to include. Uses micromatch glob syntax: * matches within a path segment, ** matches across path segments (e.g., /blog/** matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

  * `--source-params-prefix``string`

The source_params.prefix field

  * `--source-params-r2-jurisdiction``string`

The source_params.r2_jurisdiction field

  * `--source-params-web-crawler-discover-options-depth``number`

Maximum link-follow depth from the seed URL.

  * `--source-params-web-crawler-discover-options-include-external-links``boolean`

Follow links that point outside the source domain. Must stay `false` because discover crawls only cover the zone you own.

  * `--source-params-web-crawler-discover-options-include-subdomains``boolean`

Follow links to subdomains of the source host.

  * `--source-params-web-crawler-discover-options-limit``number`

Maximum number of pages to crawl (1-100000).

  * `--source-params-web-crawler-discover-options-max-age``number`

Maximum content age in seconds to accept (0–604800).

  * `--source-params-web-crawler-discover-options-source``"all" | "sitemaps" | "links"`

Where the crawler looks for URLs: 'sitemaps' reads sitemap XML only, 'links' follows page links only, 'all' does both.

  * `--source-params-web-crawler-parse-options-browser-rendering-wait-until``"load" | "domcontentloaded" | "networkidle0" | "networkidle2"`

Page load event Browser Rendering waits for before capturing content. Defaults to `networkidle2` when omitted. Use `load` or `domcontentloaded` for pages that keep network connections open and never reach network idle. Ignored when `use_browser_rendering` is false.

  * `--source-params-web-crawler-parse-options-content-selector``string`

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays. Provide as a JSON array of objects or @path/to/file.json. Shape: [{"path": string, "selector": string}].

  * `--source-params-web-crawler-parse-options-include-headers``string`

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": string}.

  * `--source-params-web-crawler-parse-options-include-images``boolean`

The source_params.web_crawler.parse_options.include_images field

  * `--source-params-web-crawler-parse-options-specific-sitemaps``string`

List of specific sitemap URLs to use for crawling. Only valid when parse_type is 'sitemap'.

  * `--source-params-web-crawler-parse-options-use-browser-rendering``boolean`

The source_params.web_crawler.parse_options.use_browser_rendering field

  * `--source-params-web-crawler-parse-type``"sitemap" | "discover"`

How the crawler finds URLs. 'sitemap' reads XML sitemaps; 'discover' follows links recursively and requires the source to belong to a Verified zone on this account.

  * `--summarization``boolean`

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing_options.file_summary instead.

  * `--summarization-model``string`

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing_options.file_summary instead.

  * `--sync-interval``number`

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

  * `--system-prompt-ai-search``string`

The system_prompt_ai_search field

  * `--system-prompt-index-summarization``string`

Deprecated and has no effect. Use indexing_options.file_summary instead.

  * `--system-prompt-rewrite-query``string`

The system_prompt_rewrite_query field

  * `--token-id``string`

The token_id field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `ai-search list`

List all AI Search instances

npmyarnpnpm
    
    
    npx wrangler ai-search list
    
    
    yarn wrangler ai-search list
    
    
    pnpm wrangler ai-search list

  * `--namespace``string` alias: --ndefault: default

The namespace to list instances from.

  * `--json``boolean` default: false

Return output as clean JSON

  * `--page``number` default: 1

Page number of the results, can configure page size using "per-page"

  * `--per-page``number`

Number of instances to show per page




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search create`

Create a new AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search create <NAME>
    
    
    yarn wrangler ai-search create <NAME>
    
    
    pnpm wrangler ai-search create <NAME>

  * `<NAME>``string` required

The name of the AI Search instance to create (must be unique within its namespace).

  * `--namespace``string` alias: --n

The namespace to create the instance in.

  * `--source``string`

Data source identifier (R2 bucket name or web URL).

  * `--type``string`

The source type for the instance.

  * `--parse-type``string`

How website URLs are discovered (--type web-crawler only). 'sitemap' reads XML sitemaps; 'discover' follows links recursively. Defaults to 'sitemap'.

  * `--source-jurisdiction``string`

The R2 jurisdiction of the source bucket (e.g. eu, fedramp). Only valid with --type r2; omit for no specific jurisdiction.

  * `--embedding-model``string`

Embedding model to use.

  * `--generation-model``string`

LLM model for chat completions.

  * `--chunk-size``number`

Chunk size for document splitting (min: 64).

  * `--chunk-overlap``number`

Overlap between document chunks.

  * `--max-num-results``number`

Maximum search results per query.

  * `--reranking``boolean`

Enable reranking of search results.

  * `--reranking-model``string`

Model to use for reranking.

  * `--hybrid-search``boolean`

Enable hybrid (keyword + vector) search.

  * `--cache``boolean`

Enable response caching.

  * `--score-threshold``number`

Minimum relevance score threshold (0-1).

  * `--prefix``string`

R2 key prefix to scope indexing.

  * `--include-items``array`

Glob patterns for items to include.

  * `--exclude-items``array`

Glob patterns for items to exclude.

  * `--custom-metadata``array`

Custom metadata fields, formatted as 'field_name:data_type'. data_type must be one of: text, number, boolean, datetime. Repeat the flag for multiple fields (e.g. --custom-metadata title:text --custom-metadata views:number).

  * `--custom-metadata-schema``string`

Path to a JSON file describing custom metadata fields. The file must contain an array of { "field_name", "data_type" } objects. Mutually exclusive with --custom-metadata.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search get`

Get details of an AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search get <NAME>
    
    
    yarn wrangler ai-search get <NAME>
    
    
    pnpm wrangler ai-search get <NAME>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search update`

Update an AI Search instance configuration

npmyarnpnpm
    
    
    npx wrangler ai-search update <NAME>
    
    
    yarn wrangler ai-search update <NAME>
    
    
    pnpm wrangler ai-search update <NAME>

  * `<NAME>``string` required

The name of the AI Search instance to update.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--embedding-model``string`

Update the embedding model.

  * `--generation-model``string`

Update the LLM model for chat completions.

  * `--chunk-size``number`

Update the chunk size.

  * `--chunk-overlap``number`

Update the chunk overlap.

  * `--max-num-results``number`

Update max search results per query.

  * `--reranking``boolean`

Enable or disable reranking.

  * `--reranking-model``string`

Update the reranking model.

  * `--hybrid-search``boolean`

Enable or disable hybrid search.

  * `--cache``boolean`

Enable or disable caching.

  * `--score-threshold``number`

Update the minimum relevance score threshold (0-1).

  * `--paused``boolean`

Pause or resume the instance.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search delete`

Delete an AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search delete <NAME>
    
    
    yarn wrangler ai-search delete <NAME>
    
    
    pnpm wrangler ai-search delete <NAME>

  * `<NAME>``string` required

The name of the AI Search instance to delete.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--force``boolean` alias: --ydefault: false

Skip confirmation




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search stats`

Get usage statistics for an AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search stats <NAME>
    
    
    yarn wrangler ai-search stats <NAME>
    
    
    pnpm wrangler ai-search stats <NAME>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search search`

Execute a semantic search query against an AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search search <NAME> --query <QUERY>
    
    
    yarn wrangler ai-search search <NAME> --query <QUERY>
    
    
    pnpm wrangler ai-search search <NAME> --query <QUERY>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--query``string` required

The search query text.

  * `--max-num-results``number`

Override maximum number of results.

  * `--score-threshold``number`

Override minimum relevance score (0-1).

  * `--reranking``boolean`

Override reranking setting.

  * `--filter``array`

Metadata filter as key=value (repeatable, e.g. --filter type=docs --filter lang=en).

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search namespace list`

List all AI Search namespaces

npmyarnpnpm
    
    
    npx wrangler ai-search namespace list
    
    
    yarn wrangler ai-search namespace list
    
    
    pnpm wrangler ai-search namespace list

  * `--json``boolean` default: false

Return output as clean JSON

  * `--page``number` default: 1

Page number of the results, can configure page size using "per-page"

  * `--per-page``number`

Number of namespaces to show per page

  * `--search``string`

Filter namespaces whose name or description contains this string (case-insensitive).




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search namespace create`

Create a new AI Search namespace

npmyarnpnpm
    
    
    npx wrangler ai-search namespace create <NAME>
    
    
    yarn wrangler ai-search namespace create <NAME>
    
    
    pnpm wrangler ai-search namespace create <NAME>

  * `<NAME>``string` required

The name of the AI Search namespace to create.

  * `--description``string`

Optional description for the namespace (max 256 chars).

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search namespace get`

Get details of an AI Search namespace

npmyarnpnpm
    
    
    npx wrangler ai-search namespace get <NAME>
    
    
    yarn wrangler ai-search namespace get <NAME>
    
    
    pnpm wrangler ai-search namespace get <NAME>

  * `<NAME>``string` required

The name of the AI Search namespace.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search namespace update`

Update an AI Search namespace

npmyarnpnpm
    
    
    npx wrangler ai-search namespace update <NAME>
    
    
    yarn wrangler ai-search namespace update <NAME>
    
    
    pnpm wrangler ai-search namespace update <NAME>

  * `<NAME>``string` required

The name of the AI Search namespace to update.

  * `--description``string`

Updated description for the namespace (max 256 chars).

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search namespace delete`

Delete an AI Search namespace

npmyarnpnpm
    
    
    npx wrangler ai-search namespace delete <NAME>
    
    
    yarn wrangler ai-search namespace delete <NAME>
    
    
    pnpm wrangler ai-search namespace delete <NAME>

  * `<NAME>``string` required

The name of the AI Search namespace to delete.

  * `--force``boolean` alias: --ydefault: false

Skip confirmation




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search jobs list`

List indexing jobs for an AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search jobs list <NAME>
    
    
    yarn wrangler ai-search jobs list <NAME>
    
    
    pnpm wrangler ai-search jobs list <NAME>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--json``boolean` default: false

Return output as clean JSON

  * `--page``number` default: 1

Page number of the results, can configure page size using "per-page"

  * `--per-page``number`

Number of jobs to show per page




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search jobs create`

Trigger a new indexing job for an AI Search instance

npmyarnpnpm
    
    
    npx wrangler ai-search jobs create <NAME>
    
    
    yarn wrangler ai-search jobs create <NAME>
    
    
    pnpm wrangler ai-search jobs create <NAME>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--description``string`

Optional description for the indexing job.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search jobs get`

Get details of an AI Search indexing job

npmyarnpnpm
    
    
    npx wrangler ai-search jobs get <NAME> <JOB-ID>
    
    
    yarn wrangler ai-search jobs get <NAME> <JOB-ID>
    
    
    pnpm wrangler ai-search jobs get <NAME> <JOB-ID>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `<JOB-ID>``string` required

The ID of the indexing job.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--json``boolean` default: false

Return output as clean JSON




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search jobs cancel`

Cancel an in-progress AI Search indexing job

npmyarnpnpm
    
    
    npx wrangler ai-search jobs cancel <NAME> <JOB-ID>
    
    
    yarn wrangler ai-search jobs cancel <NAME> <JOB-ID>
    
    
    pnpm wrangler ai-search jobs cancel <NAME> <JOB-ID>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `<JOB-ID>``string` required

The ID of the indexing job to cancel.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--force``boolean` alias: --ydefault: false

Skip confirmation




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `ai-search jobs logs`

List log entries for an AI Search indexing job

npmyarnpnpm
    
    
    npx wrangler ai-search jobs logs <NAME> <JOB-ID>
    
    
    yarn wrangler ai-search jobs logs <NAME> <JOB-ID>
    
    
    pnpm wrangler ai-search jobs logs <NAME> <JOB-ID>

  * `<NAME>``string` required

The name of the AI Search instance.

  * `<JOB-ID>``string` required

The ID of the indexing job.

  * `--namespace``string` alias: --ndefault: default

The namespace the instance belongs to.

  * `--json``boolean` default: false

Return output as clean JSON

  * `--page``number` default: 1

Page number of the results, can configure page size using "per-page"

  * `--per-page``number`

Number of log entries to show per page




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




[PreviousMetadata filter (legacy)](https://developers.cloudflare.com/ai-search/api/migration/autorag-filter-format/)[NextAgents SDK](https://developers.cloudflare.com/ai-search/agent-sdks/agents-sdk/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/cli-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
