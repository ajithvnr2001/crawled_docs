---
url: https://developers.cloudflare.com/artifacts/api/workers-binding/
title: Workers binding \u00b7 Artifacts \u00b7 Cloudflare Artifacts docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:54:01.355591+00:00
---

# Workers binding · Artifacts · Cloudflare Artifacts docs

> Source: https://developers.cloudflare.com/artifacts/api/workers-binding/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Artifacts](https://developers.cloudflare.com/artifacts/)
  3. /API
  4. /Workers binding



# Workers binding

Last updated Dec 17, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConfigure the bindingNamespace methods create(name, opts?) get(name) list(opts?) import(params) delete(name)Repository capability methods info() createToken(scope?, ttl?) listTokens() revokeToken(tokenOrId) fork(name, opts?) log(opts?) listRefs(opts?) readCommit(hash) readTree(opts?) / readTree(hash) readBlob(hash) readFile(args)Worker exampleGenerated typesNext steps

Use the Artifacts Workers binding to create, import, inspect, fork, and delete repos directly from your Worker. The Artifacts binding returns disposable repository capabilities that support metadata lookup, token management, Git object inspection, path-based file reads, commit history, and forking.

Review [Namespaces](https://developers.cloudflare.com/artifacts/concepts/namespaces/) first, then choose the namespace name you will bind here.

## Configure the binding

Add the Artifacts binding to your Worker configuration:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "artifacts-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-18",
      	env: {
      		ARTIFACTS: bindings.artifacts({
      			namespace: "default", // replace with your Artifacts namespace
      			// Set dev: { remote: true } to use deployed Artifacts during local development.
      		}),
      	},
      },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "artifacts": [
        {
          "binding": "ARTIFACTS",
          "namespace": "default"
        }
      ]
    }
    
    
    [[artifacts]]
    binding = "ARTIFACTS"
    namespace = "default" # replace with your Artifacts namespace
    # Set remote = true to use deployed Artifacts during local development.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

After you run `cf workers types` (or start `cf dev` in a Vite project), `.cloudflare/types/index.d.ts` infers the binding on the global `Env` interface from `cloudflare.config.ts`:
    
    
    interface Env {
    	ARTIFACTS: Artifacts;
    }

`cf` generates the `Artifacts` type and binds it in your Worker environment.

When types are missing

Make sure `.cloudflare/types` is listed in the `include` array of your `tsconfig.json`, update `cf` to the latest version, and regenerate types:
    
    
    cf workers types

Wrangler

After you run `npx wrangler types`, your Worker environment looks like this:
    
    
    export interface Env {
    	ARTIFACTS: Artifacts;
    }

Wrangler generates the `Artifacts` type for consumers and binds it directly in your environment.

When types are missing

Make sure to update to Wrangler 4.145.0 or later before generating Artifacts binding types or using Blob-returning methods with a remote binding in local development.
    
    
    npm install --save-dev wrangler@latest
    npx wrangler types

In local development, omitting `remote` or setting it to `false` uses the local simulator, and setting it to `true` reaches the deployed service (`dev: { remote }` in `cloudflare.config.ts`). For the local Git prerequisite, storage boundaries, and setup instructions, refer to [Local development](https://developers.cloudflare.com/artifacts/guides/local-development/).

## Namespace methods

Use namespace methods on `env.ARTIFACTS` to create, list, inspect, import, or delete repos.

### `create(name, opts?)`

  * `name` `RepoName` required
  * `opts.readOnly` `boolean` optional
  * `opts.description` `string` optional
  * `opts.setDefaultBranch` `string` optional
  * Returns `Promise<ArtifactsCreateRepoResult>`



`create()` returns repo metadata including `name`, `remote`, `defaultBranch`, and an initial token. Save these values if you need them later.
    
    
    async function createRepo(artifacts) {
    	const created = await artifacts.create("starter-repo", {
    		description: "Repository for automation experiments",
    		readOnly: false,
    		setDefaultBranch: "main",
    	});
    
    	return {
    		defaultBranch: created.defaultBranch,
    		name: created.name,
    		remote: created.remote,
    		initialToken: created.token,
    	};
    }
    
    
    async function createRepo(artifacts: Artifacts) {
    	const created = await artifacts.create("starter-repo", {
    		description: "Repository for automation experiments",
    		readOnly: false,
    		setDefaultBranch: "main",
    	});
    
    	return {
    		defaultBranch: created.defaultBranch,
    		name: created.name,
    		remote: created.remote,
    		initialToken: created.token,
    	};
    }

### `get(name)`

  * `name` `RepoName` required
  * Returns `Promise<ArtifactsRepo>`
  * Throws if the repo does not exist or is not ready yet.



`get()` returns an `ArtifactsRepo` RPC capability that implements `Disposable`. Use the disposable handle to retrieve metadata, manage tokens, inspect Git objects, read files, list commit history, and fork the repository. Declare the handle with `using` so it is released before the request ends.

Note

`get()` returns a disposable repository capability, not repository metadata. Call `repo.info()` to retrieve current metadata.
    
    
    async function getRepoHandle(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const token = await repo.createToken("read", 3600);
    	return token;
    }
    
    
    async function getRepoHandle(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const token = await repo.createToken("read", 3600);
    	return token;
    }

### `list(opts?)`

  * `opts.limit` `number` optional
  * `opts.cursor` `Cursor` optional
  * Returns `Promise<ArtifactsRepoListResult>`


    
    
    async function listRepos(artifacts) {
    	const page = await artifacts.list({ limit: 10 });
    
    	return {
    		repos: page.repos.map((repo) => ({
    			name: repo.name,
    			status: repo.status,
    		})),
    		nextCursor: page.cursor ?? null,
    	};
    }
    
    
    async function listRepos(artifacts: Artifacts) {
    	const page = await artifacts.list({ limit: 10 });
    
    	return {
    		repos: page.repos.map((repo) => ({
    			name: repo.name,
    			status: repo.status,
    		})),
    		nextCursor: page.cursor ?? null,
    	};
    }

Each listed repo includes a `status` value of `ready`, `importing`, or `forking`.

### `import(params)`

Import a repository from an external git remote.

  * `params.source.url` `string` required — HTTPS URL of the source repository.
  * `params.source.branch` `string` optional — Branch to import (defaults to the remote's default branch).
  * `params.source.depth` `number` optional — Shallow clone depth.
  * `params.target.name` `RepoName` required — Name for the imported repo.
  * `params.target.opts.description` `string` optional
  * `params.target.opts.readOnly` `boolean` optional
  * Returns `Promise<ArtifactsCreateRepoResult>`



`import()` returns repo metadata including `name`, `remote`, `defaultBranch`, and an initial token. Save the `remote` and `name` values if you need them later.
    
    
    async function importFromGitHub(artifacts) {
    	const imported = await artifacts.import({
    		source: {
    			url: "https://github.com/cloudflare/workers-sdk",
    			branch: "main",
    		},
    		target: {
    			name: "workers-sdk",
    		},
    	});
    
    	return {
    		name: imported.name,
    		remote: imported.remote,
    		token: imported.token,
    	};
    }
    
    
    async function importFromGitHub(artifacts: Artifacts) {
    	const imported = await artifacts.import({
    		source: {
    			url: "https://github.com/cloudflare/workers-sdk",
    			branch: "main",
    		},
    		target: {
    			name: "workers-sdk",
    		},
    	});
    
    	return {
    		name: imported.name,
    		remote: imported.remote,
    		token: imported.token,
    	};
    }

### `delete(name)`

  * `name` `RepoName` required
  * Returns `Promise<boolean>`


    
    
    async function deleteRepo(artifacts) {
    	return artifacts.delete("starter-repo");
    }
    
    
    async function deleteRepo(artifacts: Artifacts) {
    	return artifacts.delete("starter-repo");
    }

## Repository capability methods

Call `await artifacts.get(name)` to get a disposable repo handle. Declare the handle with `using` so it is released before the request ends.

### `info()`

  * Returns `Promise<ArtifactsRepoInfo>`
  * Throws `NOT_FOUND` if the repo was deleted.



Repository metadata is not exposed as properties on `ArtifactsRepo`. `info()` performs a fresh metadata lookup for the repo.
    
    
    async function getRepoInfo(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.info();
    }
    
    
    async function getRepoInfo(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.info();
    }

### `createToken(scope?, ttl?)`

  * `scope` `"read" | "write"` optional (default: "write")
  * `ttl` `number` optional (seconds)
  * Returns `Promise<ArtifactsCreateTokenResult>`


    
    
    async function mintReadToken(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.createToken("read", 3600);
    }
    
    
    async function mintReadToken(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.createToken("read", 3600);
    }

Unlike `create()` and `import()`, `repo.createToken()` returns a structured result with `plaintext` and `expiresAt`. The `plaintext` value is the Git token string.

### `listTokens()`

  * Returns `Promise<ArtifactsTokenListResult>`


    
    
    async function listRepoTokens(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const result = await repo.listTokens();
    	return {
    		total: result.total,
    		tokens: result.tokens,
    	};
    }
    
    
    async function listRepoTokens(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const result = await repo.listTokens();
    	return {
    		total: result.total,
    		tokens: result.tokens,
    	};
    }

### `revokeToken(tokenOrId)`

  * `tokenOrId` `string` required
  * Returns `Promise<boolean>`


    
    
    async function revokeToken(artifacts, tokenOrId) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.revokeToken(tokenOrId);
    }
    
    
    async function revokeToken(artifacts: Artifacts, tokenOrId: string) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.revokeToken(tokenOrId);
    }

### `fork(name, opts?)`

  * `name` `RepoName` required
  * `opts.description` `string` optional
  * `opts.readOnly` `boolean` optional
  * `opts.defaultBranchOnly` `boolean` optional
  * Returns `Promise<ArtifactsCreateRepoResult>`



`fork()` returns metadata for the new repo. Save the `remote` and `name` values if you need them later.
    
    
    async function forkRepo(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const forked = await repo.fork("starter-repo-copy", {
    		description: "Fork for testing",
    		defaultBranchOnly: true,
    		readOnly: false,
    	});
    
    	return forked.remote;
    }
    
    
    async function forkRepo(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const forked = await repo.fork("starter-repo-copy", {
    		description: "Fork for testing",
    		defaultBranchOnly: true,
    		readOnly: false,
    	});
    
    	return forked.remote;
    }

### `log(opts?)`

  * `opts.ref` `string` optional (default: "HEAD") — Branch, tag, or commit hash.
  * `opts.limit` `number` optional (default: 50, maximum: 1000)
  * `opts.offset` `number` optional (default: 0)
  * Returns `Promise<ArtifactsCommitMetadata[]>`



`log()` follows the first-parent chain and returns commits newest first. If the ref cannot be resolved, `log()` returns an empty array.
    
    
    async function readCommitHistory(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const history = await repo.log({ ref: "main", limit: 10 });
    	return history;
    }
    
    
    async function readCommitHistory(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const history = await repo.log({ ref: "main", limit: 10 });
    	return history;
    }

### `listRefs(opts?)`

  * `opts.prefix` `string` optional — Filter refs by full ref prefix starting with `refs/` (for example, `refs/heads/` or `refs/tags/`), up to 256 UTF-8 bytes.
  * `opts.limit` `number` optional (default: 100, maximum: 100)
  * `opts.cursor` `Cursor` optional — Pagination cursor returned by a previous `listRefs()` call. Must be paired with the same `prefix`.
  * Returns `Promise<ArtifactsListRefsResult>`



`listRefs()` returns `head` (the symbolic `HEAD` target and its current SHA-1 hash, or `null` for an unborn repository) and `refs` in ascending UTF-8 order. Annotated tags that peel to a commit include `peeledHash`.
    
    
    async function listBranches(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const result = await repo.listRefs({
    		prefix: "refs/heads/",
    		limit: 50,
    	});
    
    	return {
    		head: result.head,
    		branches: result.refs.map((ref) => ({
    			name: ref.shortName,
    			hash: ref.hash,
    		})),
    		nextCursor: result.cursor ?? null,
    	};
    }
    
    
    async function listBranches(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const result = await repo.listRefs({
    		prefix: "refs/heads/",
    		limit: 50,
    	});
    
    	return {
    		head: result.head,
    		branches: result.refs.map((ref) => ({
    			name: ref.shortName,
    			hash: ref.hash,
    		})),
    		nextCursor: result.cursor ?? null,
    	};
    }

### `readCommit(hash)`

  * `hash` `string` required — Commit SHA-1 hash.
  * Returns `Promise<ArtifactsCommitMetadata | null>`



`readCommit()` returns `null` if the object does not exist or is not a commit (for example, a tree, blob, or tag).
    
    
    async function readCommit(artifacts, hash) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.readCommit(hash);
    }
    
    
    async function readCommit(artifacts: Artifacts, hash: string) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.readCommit(hash);
    }

### `readTree(opts?)` / `readTree(hash)`

`readTree()` has two overloads:

  * **Path and ref lookup (`readTree(opts?)`)**: resolves a directory at a ref and optional path, with optional recursion, depth bounds, blob sizes, and cursor pagination. 
    * `opts.ref` `string` optional (default: "HEAD") — Branch, tag, or commit SHA-1.
    * `opts.path` `string` optional (default: "") — Repository-relative directory path.
    * `opts.recursive` `boolean` optional (default: false) — Descend into subdirectories.
    * `opts.limit` `number` optional (default: 1000, maximum: 1000)
    * `opts.maxDepth` `number` optional (default: 64, maximum: 64) — Maximum directory depth when `recursive` is `true`.
    * `opts.cursor` `Cursor` optional — Pagination cursor pinned to the resolved `treeHash` from the first page.
    * Returns `Promise<ArtifactsTreeListing | null>` — Returns `null` if the ref or path does not exist, or if `path` points to a non-directory entry. File entries (`blob`, `exec`, `symlink`) include uncompressed byte `size` when available.
  * **Direct object lookup (`readTree(hash)`)**: lists immediate entries of a Git tree or commit object. 
    * `hash` `string` required — Lowercase, 40-character tree or commit SHA-1 hash. Commit hashes resolve to the commit's root tree.
    * Returns `Promise<ArtifactsTreeEntry[] | null>` — Returns `null` if the object does not exist. Throws `INVALID_INPUT` if `hash` identifies a blob or tag.


    
    
    async function listDirectory(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    
    	// List files under src/ at main recursively
    	const listing = await repo.readTree({
    		ref: "main",
    		path: "src",
    		recursive: true,
    		limit: 100,
    	});
    
    	if (listing === null) {
    		return null;
    	}
    
    	return {
    		treeHash: listing.treeHash,
    		truncated: listing.truncated,
    		entries: listing.entries,
    		nextCursor: listing.cursor ?? null,
    	};
    }
    
    async function readTreeByHash(artifacts, hash) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.readTree(hash);
    }
    
    
    async function listDirectory(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    
    	// List files under src/ at main recursively
    	const listing = await repo.readTree({
    		ref: "main",
    		path: "src",
    		recursive: true,
    		limit: 100,
    	});
    
    	if (listing === null) {
    		return null;
    	}
    
    	return {
    		treeHash: listing.treeHash,
    		truncated: listing.truncated,
    		entries: listing.entries,
    		nextCursor: listing.cursor ?? null,
    	};
    }
    
    async function readTreeByHash(artifacts: Artifacts, hash: string) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.readTree(hash);
    }

### `readBlob(hash)`

  * `hash` `string` required — Lowercase, 40-character Git SHA-1 object ID.
  * Returns `Promise<Blob | null>`



`readBlob()` returns an untyped `Blob`, so `blob.type` is empty. It returns `null` if the object is missing or is not a blob. Use `readFile()` when you need path resolution or a content type.
    
    
    async function readBlob(artifacts, hash) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.readBlob(hash);
    }
    
    
    async function readBlob(artifacts: Artifacts, hash: string) {
    	using repo = await artifacts.get("starter-repo");
    	return await repo.readBlob(hash);
    }

### `readFile(args)`

  * `args.ref` `string` required — Branch, tag, or commit ID.
  * `args.path` `string` required — Non-empty repository-relative path.
  * Returns `Promise<Blob | null>`
  * Throws `INVALID_INPUT` if `ref` or `path` is empty.



`readFile()` returns a MIME-typed `Blob`. It returns `null` if the path does not exist or points to a directory.
    
    
    async function readReadme(artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const file = await repo.readFile({
    		ref: "main",
    		path: "README.md",
    	});
    
    	if (file === null) {
    		return null;
    	}
    
    	return {
    		content: await file.text(),
    		contentType: file.type,
    	};
    }
    
    
    async function readReadme(artifacts: Artifacts) {
    	using repo = await artifacts.get("starter-repo");
    	const file = await repo.readFile({
    		ref: "main",
    		path: "README.md",
    	});
    
    	if (file === null) {
    		return null;
    	}
    
    	return {
    		content: await file.text(),
    		contentType: file.type,
    	};
    }

Tested MIME types include:

  * Text: `text/plain;charset=utf-8`
  * Unknown binary data: `application/octet-stream`



## Worker example

This example combines the binding methods in one Worker route.

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    
    		if (request.method === "POST" && url.pathname === "/repos") {
    			const created = await env.ARTIFACTS.create("starter-repo");
    			return Response.json({
    				name: created.name,
    				remote: created.remote,
    			});
    		}
    
    		if (request.method === "POST" && url.pathname === "/tokens") {
    			using repo = await env.ARTIFACTS.get("starter-repo");
    			const token = await repo.createToken("read", 3600);
    			return Response.json(token);
    		}
    
    		if (request.method === "GET" && url.pathname === "/readme") {
    			using repo = await env.ARTIFACTS.get("starter-repo");
    			const file = await repo.readFile({
    				ref: "main",
    				path: "README.md",
    			});
    
    			if (file === null) {
    				return new Response("Not found", { status: 404 });
    			}
    
    			return new Response(file, {
    				headers: {
    					"content-type": file.type,
    				},
    			});
    		}
    
    		return Response.json(
    			{ message: "Use POST /repos, POST /tokens, or GET /readme." },
    			{ status: 404 },
    		);
    	},
    };

src/index.tsts
    
    
    interface Env {
    	ARTIFACTS: Artifacts;
    }
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const url = new URL(request.url);
    
    		if (request.method === "POST" && url.pathname === "/repos") {
    			const created = await env.ARTIFACTS.create("starter-repo");
    			return Response.json({
    				name: created.name,
    				remote: created.remote,
    			});
    		}
    
    		if (request.method === "POST" && url.pathname === "/tokens") {
    			using repo = await env.ARTIFACTS.get("starter-repo");
    			const token = await repo.createToken("read", 3600);
    			return Response.json(token);
    		}
    
    		if (request.method === "GET" && url.pathname === "/readme") {
    			using repo = await env.ARTIFACTS.get("starter-repo");
    			const file = await repo.readFile({
    				ref: "main",
    				path: "README.md",
    			});
    
    			if (file === null) {
    				return new Response("Not found", { status: 404 });
    			}
    
    			return new Response(file, {
    				headers: {
    					"content-type": file.type,
    				},
    			});
    		}
    
    		return Response.json(
    			{ message: "Use POST /repos, POST /tokens, or GET /readme." },
    			{ status: 404 },
    		);
    	},
    } satisfies ExportedHandler<Env>;

Protect token routes

This example omits authentication so it can focus on the binding surface. In production, authorize the caller before creating repos or returning tokens.

## Generated types

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Run `cf workers types` in your project and treat the generated `.cloudflare/types/index.d.ts` file as the source of truth for the Artifacts binding types in that environment. Projects using the Cloudflare Vite plugin also update this file during `cf dev` and `cf build`.

Wrangler

Run `npx wrangler types` in your own project and treat the generated `worker-configuration.d.ts` file as the source of truth for the Artifacts binding types in that environment.

## Next steps

### [REST API](https://developers.cloudflare.com/artifacts/api/rest-api/)

Compare the binding methods with the underlying HTTP routes.

### [Get started with Workers](https://developers.cloudflare.com/artifacts/get-started/workers/)

Use the binding in a full Worker project from local development through deploy.

### [Git protocol](https://developers.cloudflare.com/artifacts/api/git-protocol/)

Use repo remotes and tokens with standard git-over-HTTPS clients.

[PreviousBest practices for Artifacts](https://developers.cloudflare.com/artifacts/concepts/best-practices/)[NextREST API](https://developers.cloudflare.com/artifacts/api/rest-api/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/artifacts/api/workers-binding.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
