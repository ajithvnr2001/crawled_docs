---
url: https://docs.comfy.org/comfy-cli/reference/
title: Comfy CLI Command Reference - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:13.991787+00:00
---

# Comfy CLI Command Reference - ComfyUI

> Source: https://docs.comfy.org/comfy-cli/reference/

## On this page

Back to top

  * CLI
  * Commands
    * help
    * install
    * update
    * outdated
    * run
    * upload
    * download
    * run-cli
    * system-stats
    * free
    * stop
    * launch
    * logs
    * setup
    * set-default
    * which
    * discover
    * env
    * feedback
    * standalone
    * generate
    * run-template
    * preview
    * model
    * node
    * nodes
    * extension
    * templates
    * knowledge
    * workflow
    * manager
    * pr-cache
    * code-search
    * code-search-context
    * tracking
    * cloud
    * auth
    * jobs
    * build
    * deploy
    * project
    * assets
    * agent
    * skills
  * Generate (partner nodes) — Beta
    * list
    * schema
    * refresh
    * upload
    * resume
    * consent
    * Model aliases (selected)
  * Nodes
    * save-snapshot
    * restore-snapshot
    * restore-dependencies
    * update-cache
    * show
    * simple-show
    * install
    * reinstall
    * uv-sync
    * uninstall
    * update
    * disable
    * enable
    * fix
    * install-deps
    * deps-in-workflow
    * deps
    * validate
    * publish
    * init
    * pack
    * scaffold
    * bisect
    * start
    * good
    * bad
    * reset
  * Models
    * download
    * download-status
    * downloads
    * download-cancel
    * remove
    * list
    * list-folders
    * list-folder
    * search
    * show
    * upload



Comfy CLI

# Comfy CLI Command Reference

Copy pageCopy page

Full reference for the Comfy CLI: every top-level command, partner-model generation, node management, and model downloads from the terminal.

Copy pageCopy page

# CLI

## Commands

**Usage** :
    
    
    $ comfy [OPTIONS] COMMAND [ARGS]...
    

Top-level commands. `comfy generate`, `comfy node` and `comfy model` have their own sections below. **Options** :

  * `--workspace TEXT`: Path to ComfyUI workspace
  * `--recent` / `--no-recent`: Execute from recent path
  * `--here` / `--no-here`: Execute from current path
  * `--skip-prompt` / `--no-skip-prompt`: Do not prompt user for input, use default options
  * `--version` / `-v`: Print version and exit
  * `--json`: Emit a structured JSON envelope on stdout. Side messages go to stderr.
  * `--json-stream`: Emit one NDJSON event per line; final line is the envelope.
  * `--no-json`: Force pretty output even when auto-detection would pick JSON.
  * `--help-json`: Print machine-readable help for the entire CLI and exit.
  * `--where TEXT`: Routing mode for this invocation: ‘local’ or ‘cloud’. Overrides COMFY_WHERE and the persisted default (`comfy set-default --where`). Subcommands inherit this: no need to repeat it on each one.
  * `--install-completion`: Install completion for the current shell.
  * `--show-completion`: Show completion for the current shell, to copy it or customize the installation.
  * `--help`: Show this message and exit.

**Commands** :

  * `help`: Display help for commands
  * `install`: Download and install ComfyUI and ComfyUI-Manager
  * `update`: Update the ComfyUI environment: `all`, `comfy` or `cli`.
  * `outdated`: Report installed-vs-latest versions for ComfyUI core and custom node packs (read-only).
  * `run`: Run an API workflow.
  * `upload`: Upload files to the ComfyUI server’s input directory.
  * `download`: Download outputs from a completed job.
  * `run-cli`: Walk through the CLI surface in realtime with a tiny no-model workflow.
  * `system-stats`: Show ComfyUI system stats: per-device VRAM + system RAM/version (GET /system_stats).
  * `free`: Ask ComfyUI to unload models / free the executor cache (POST /free).
  * `stop`: Stop background ComfyUI.
  * `launch`: Launch ComfyUI, optionally in the background, with extra arguments passed through.
  * `logs`: Show a captured ComfyUI log (from `comfy launch --background`, or ComfyUI-Manager’s own logfile).
  * `setup`: Interactive setup wizard: routing, auth, and agent skills in one step.
  * `set-default`: Persist defaults: ComfyUI workspace path and/or `--where` mode.
  * `which`: Show which ComfyUI is selected.
  * `discover`: Emit a self-describing surface (commands, schemas, error codes) for agents.
  * `env`: Print out current environment variables.
  * `feedback`: Provide feedback on the Comfy CLI tool.
  * `standalone`: Download a standalone Python interpreter and dependencies based on an existing comfyui workspace.
  * `generate`: Generate images via ComfyUI partner nodes (Flux, Ideogram, DALL·E, Recraft, Reve, …).
  * `run-template`: Fetch a gallery template, fill its parameterized inputs (—param KEY=VALUE), and run it to completion on local ComfyUI.
  * `preview`: Render a previewable PNG from a media file (image → thumb, video → contact sheet, audio → waveform).
  * `model`: Manage models: local files on disk plus backend/cloud discovery.
  * `node`: Manage custom nodes.
  * `nodes`: Introspect ComfyUI node classes (inputs, outputs, categories).
  * `extension`: Turn a custom node pack’s frontend code off or on (no restart; reload the page).
  * `templates`: Browse the Comfy workflow-template gallery.
  * `knowledge`: Inspect the curated model-knowledge bundle: status, resolve an alias, ranked picks per capability.
  * `workflow`: Slot-based editing of frontend-format ComfyUI workflows.
  * `manager`: Enable/disable and configure ComfyUI-Manager (lifecycle, not updates).
  * `pr-cache`: Manage PR cache.
  * `code-search`: Search code across ComfyUI repositories.
  * `code-search-context`: Read a bounded range from a pinned code-search result.
  * `tracking`: Manage analytics tracking settings.
  * `cloud`: Comfy Cloud: sign in, route commands, inspect session.
  * `auth`: Manage API tokens for model hosts (Civitai, Hugging Face).
  * `jobs`: List, inspect, and live-watch ComfyUI prompts.
  * `build`: Package a local ComfyUI environment into a serverless build.
  * `deploy`: Create and manage serverless deployments.
  * `project`: Project conventions: init and status.
  * `assets`: Push project assets to the run target (local or cloud) and track them in the lock.
  * `agent`: The local comfy agent: what it may reach, and how to let it reach more.
  * `skills`: Install the comfy agent skills into Claude Code, Cursor, Aider, and any AGENTS.md-aware tool.



### `help`

Display help for commands **Usage** :
    
    
    $ comfy help [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `install`

Download and install ComfyUI and ComfyUI-Manager **Usage** :
    
    
    $ comfy install [OPTIONS]
    

**Options** :

  * `--url TEXT`: url or local path pointing to the ComfyUI core git repo to be installed. A specific branch can optionally be specified using a setuptools-like syntax, eg <https://foo.git@bar>
  * `--version TEXT`: Specify version of ComfyUI to install. Default is nightly, which is the latest commit on master branch. Other options include latest, the latest stable release, or a specific version number such as 0.2.0.
  * `--restore` / `--no-restore`: Restore dependencies for installed ComfyUI if not installed
  * `--skip-manager` / `--no-skip-manager`: Skip installing the manager component
  * `--skip-torch-or-directml` / `--no-skip-torch-or-directml`: Skip installing PyTorch Or DirectML
  * `--skip-requirement` / `--no-skip-requirement`: Skip installing requirements.txt
  * `--nvidia` / `--no-nvidia`: Install for Nvidia gpu
  * `--cuda-version CHOICE`: One of `13.0`, `12.9`, `12.8`, `12.6`, `12.4`, `12.1`, `11.8`.
  * `--rocm-version CHOICE`: One of `7.2`, `7.1`, `7.0`, `6.3`, `6.2`, `6.1`. [default: 7.2]
  * `--amd` / `--no-amd`: Install for AMD gpu
  * `--m-series` / `--no-m-series`: Install for Mac M-Series gpu
  * `--cpu` / `--no-cpu`: Install for CPU
  * `--commit TEXT`: Specify commit hash for ComfyUI
  * `--fast-deps`: Use uv instead of pip for dependency resolution (comfy-cli built-in resolver)
  * `--pr TEXT`: Install from a specific PR. Supports formats: username:branch, #123, or PR URL
  * `--help`: Show this message and exit.



### `update`

Update ComfyUI Environment [all|comfy|cli]. To update custom nodes, use `comfy node update`. **Usage** :
    
    
    $ comfy update [OPTIONS] [TARGET]
    

**Arguments** :

  * `TARGET`: [all|comfy|cli]

**Options** :

  * `--version TEXT`: Switch the existing ComfyUI workspace to a specific version instead of pulling the current branch. Accepts ‘nightly’ (the default branch), ‘latest’ (newest stable release), or a version number such as 0.3.0. Only valid for target ‘comfy’. Uncommitted changes are stashed first and never popped automatically; a version number checks out a tag, leaving a detached HEAD: roll forward again with —version nightly. Dependencies are reinstalled from requirements.txt; torch is left untouched.
  * `--no-stash`: With —version, refuse to switch when the ComfyUI workspace has uncommitted changes instead of stashing them.
  * `--exit-on-fail`: Exit on failure. Only affects target ‘all’: without it a failing custom-node update is printed but still exits 0. Targets ‘comfy’ and ‘cli’ already exit non-zero on failure.
  * `--help`: Show this message and exit.



### `outdated`

Report installed-vs-latest versions for ComfyUI core and custom node packs (read-only). **Usage** :
    
    
    $ comfy outdated [OPTIONS]
    

**Options** :

  * `--refresh`: Bypass the 1h latest-version cache and re-query the network.
  * `--help`: Show this message and exit.



### `run`

Run an API workflow. Submits and returns immediately by default; pass —wait to block. **Usage** :
    
    
    $ comfy run [OPTIONS]
    

**Options** :

  * `--workflow TEXT`: Path to the workflow JSON file. Both ComfyUI API format and exported UI format are accepted; UI workflows are converted to API format client-side. Optional: omit it and pass —prompt to run the bundled default text2img workflow.
  * `--prompt TEXT`: Positive text prompt for the bundled default text2img workflow (used when —workflow is omitted). Cannot be combined with —workflow. The bundled graph prefers an SD1.5 checkpoint (v1-5-pruned-emaonly-fp16.safetensors); if the target doesn’t have it, an installed checkpoint is substituted and reported. Pin your own with —set checkpoint=`<name>`.
  * `--set TEXT`: Override a field in the bundled default workflow, repeatable. Form: alias=VALUE (checkpoint/negative/seed/steps/cfg/width/height/…) or NODE_ID.field=VALUE (e.g. 4.ckpt_name=model.safetensors). Cannot be combined with —workflow.
  * `--wait`: Block until the workflow completes (old default). Without this, the command submits and exits.
  * `--notify` / `--no-notify`: Fire a desktop notification when a background job completes. Default: on for humans, off for agents.
  * `--verbose` / `--no-verbose`: Enables verbose output of the execution process. [default: no-verbose]
  * `--host TEXT`: The IP/hostname where the ComfyUI instance is running, e.g. 127.0.0.1 or localhost.
  * `--port INTEGER`: The port where the ComfyUI instance is running, e.g. 8188.
  * `--timeout INTEGER`: Per-event timeout in seconds: bails out if the server is silent for this long (measured against the wall clock, so it still fires after the machine wakes from sleep). Also caps HTTP connect, /prompt POST, and websocket handshake. NOT a wall-clock execution deadline: a workflow that streams progress events faster than the timeout can run indefinitely. For long local batches, prevent sleep with `caffeinate` (macOS). [default: 120]
  * `--where TEXT`: Routing target: ‘local’ or ‘cloud’.
  * `--api-key TEXT`: Comfy API key for API Nodes (Partner Nodes). Embedded in the POST /prompt request body as extra_data.api_key_comfy_org. For scripting, prefer the COMFY_API_KEY environment variable so the secret stays out of shell history.
  * `--json`: Stream NDJSON events to stdout instead of human-readable output: one `{"schema": "event/1", "type": ...}` object per line, with a final `type: "envelope"` line carrying ok/error. Same dialect as the global —json-stream flag; see docs/json-output.md for the event reference and stability contract. In this mode, —verbose has no effect and Rich progress is suppressed. Workflow input accepts both API and UI format JSON (UI input triggers a `converted` event before `queued`). The converted workflow graph is always emitted as a `prompt_preview` event before `queued`, so agents have a full audit trail of what the CLI submitted.
  * `--print-prompt`: Print the API-format workflow graph that WOULD be sent to /prompt and exit. Does not POST and does not execute. For UI-format input the workflow is converted first (requires a reachable ComfyUI for /object_info); API input is printed as-is with no server hit. In —json mode emits a `prompt_preview` event; otherwise pretty-prints to stdout.
  * `--workflow-id TEXT`: Cloud workflow entity id to associate this run with (enables draft auto-save on run).
  * `--no-watch`: Suppress the detached background watcher subprocess for non-blocking runs (equivalent to setting COMFY_NO_WATCH=1). Agentic callers with their own job-wait loop don’t need a second process polling in the background; it just holds onto credentials after the parent exits.
  * `--allow-spend`: Consent to running partner-API (paid) nodes that spend Comfy credits. Required for workflows embedding partner nodes when not confirming interactively.
  * `--output-node-ids TEXT`: Comma-separated ids of output nodes to run (e.g. 9,12; repeatable); only they and the nodes they depend on execute, the rest of the graph is skipped. Ids are the API-format graph’s node ids and must be output nodes. Sent to /prompt as partial_execution_targets. Omit to run the whole graph.
  * `--client-id TEXT`: Local-only: submit as this already-connected WebSocket clientId instead of a fresh one. ComfyUI sends a prompt’s execution events only to the socket that submitted it, so passing a browser tab’s clientId is what makes that tab show node highlights, progress and outputs for a run it did not start. This invocation then cannot watch the run itself, so it cannot be combined with —wait.
  * `--help`: Show this message and exit.



### `upload`

Upload files to the ComfyUI server’s input directory. **Usage** :
    
    
    $ comfy upload [OPTIONS] FILES
    

**Arguments** :

  * `FILES`: Local file paths to upload. [required]

**Options** :

  * `--where TEXT`: Routing target: ‘local’ or ‘cloud’.
  * `--overwrite` / `--no-overwrite`: Overwrite existing files on the server. [default: overwrite]
  * `--host TEXT`: Server host (defaults to COMFY_LOCAL_URL or 127.0.0.1). Local targets only.
  * `--port INTEGER`: Server port (defaults to COMFY_LOCAL_URL or 8188). Local targets only.
  * `--help`: Show this message and exit.



### `download`

Download outputs from a completed job. Reads prompt_id from argument or piped stdin. **Usage** :
    
    
    $ comfy download [OPTIONS] [PROMPT_ID]
    

**Arguments** :

  * `PROMPT_ID`: Prompt ID to download outputs for. Omit to read from piped stdin.

**Options** :

  * `--out-dir TEXT` / `-o`: Directory to save outputs to. [default: ./outputs]
  * `--where TEXT`: Routing target: ‘local’ or ‘cloud’.
  * `--url-only`: Emit output URLs without downloading files. Useful for agents that pass URLs to other tools.
  * `--help`: Show this message and exit.



### `run-cli`

Walk through the CLI surface in realtime with a tiny no-model workflow. **Usage** :
    
    
    $ comfy run-cli [OPTIONS]
    

**Options** :

  * `--pause-seconds FLOAT`: Seconds to pause between steps for readability. Use 0 for fast/CI runs. [default: 3.0]
  * `--no-pause`: Equivalent to —pause-seconds 0.
  * `--show-agent` / `--no-show-agent`: Also show the —json envelope an agent would parse for each command. On by default. [default: show-agent]
  * `--no-cleanup`: Keep the temporary demo workflow file after the run.
  * `--help`: Show this message and exit.



### `system-stats`

Show ComfyUI system stats: per-device VRAM + system RAM/version (GET /system_stats). **Usage** :
    
    
    $ comfy system-stats [OPTIONS]
    

**Options** :

  * `--where TEXT`: Routing target: ‘local’ (default) or ‘cloud’.
  * `--help`: Show this message and exit.



### `free`

Ask ComfyUI to unload models / free the executor cache (POST /free). Applies on the worker’s next iteration: never interrupts a running job. **Usage** :
    
    
    $ comfy free [OPTIONS]
    

**Options** :

  * `--unload-models` / `--no-unload-models`: Unload all models from VRAM. [default: unload-models]
  * `--free-memory`: Also reset the executor cache; implies —unload-models on the server side.
  * `--where TEXT`: Routing target: ‘local’ (default) or ‘cloud’.
  * `--help`: Show this message and exit.



### `stop`

Stop background ComfyUI. Use —port to stop an untracked local ComfyUI this CLI didn’t start. **Usage** :
    
    
    $ comfy stop [OPTIONS]
    

**Options** :

  * `--port INT RANGE`: Stop whatever local ComfyUI is listening on this port, even if this CLI didn’t start it. Refuses anything it cannot positively identify as ComfyUI.
  * `--dry-run`: Report the process that would be stopped and exit 0 without stopping it.
  * `--help`: Show this message and exit.



### `launch`

Launch ComfyUI, optionally in the background, with extra arguments passed through to it. **Usage** :
    
    
    $ comfy launch [OPTIONS] [EXTRA]...
    

**Arguments** :

  * `EXTRA`

**Options** :

  * `--background` / `--no-background`: Launch ComfyUI in background [default: no-background]
  * `--frontend-pr TEXT`: Use a specific frontend PR. Supports formats: username:branch, #123, or PR URL
  * `--help`: Show this message and exit.



### `logs`

Show a captured ComfyUI log (from `comfy launch --background`, or ComfyUI-Manager’s own logfile). **Usage** :
    
    
    $ comfy logs [OPTIONS]
    

**Options** :

  * `--tail INTEGER`: Number of trailing log lines to show (capped for JSON payloads). [default: 200]
  * `--where TEXT`: Routing target. Only ‘local’ is supported.
  * `--port INTEGER`: Show the log for this port instead of auto-resolving (falls back to user/comfyui.log, which is where a server started without an explicit —port logs).
  * `--help`: Show this message and exit.



### `setup`

Interactive setup wizard: routing, auth, and agent skills in one step. **Usage** :
    
    
    $ comfy setup [OPTIONS]
    

**Options** :

  * `--where TEXT`: Routing target: ‘local’ or ‘cloud’. Skips the interactive prompt.
  * `--api-key TEXT`: Comfy Cloud API key. Implies —where cloud.
  * `--project-dir TEXT`: Project directory for workflows, inputs, and outputs.
  * `--non-interactive` / `-y`: No prompts: use flags for all choices. For CI, devcontainers, and scripted installs.
  * `--skip-skills`: Skip agent skill installation.
  * `--skip-verify`: Skip connectivity verification.
  * `--help`: Show this message and exit.



### `set-default`

Persist defaults: ComfyUI workspace path and/or `--where` mode. **Usage** :
    
    
    $ comfy set-default [OPTIONS] [WORKSPACE_PATH]
    

**Arguments** :

  * `WORKSPACE_PATH`: Path to ComfyUI workspace (optional: pass to set the default workspace).

**Options** :

  * `--launch-extras TEXT`: Extra options forwarded to `comfy launch`.
  * `--where TEXT`: Persist the default routing mode: ‘local’ or ‘cloud’. Once set, every command honors it without a per-invocation flag.
  * `--clear-where`: Clear the persisted —where so commands fall back to env / local default.
  * `--help`: Show this message and exit.



### `which`

Show which ComfyUI is selected. **Usage** :
    
    
    $ comfy which [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `discover`

Emit a self-describing surface (commands, schemas, error codes) for agents. **Usage** :
    
    
    $ comfy discover [OPTIONS]
    

**Options** :

  * `--schemas-only`: Emit only the schemas bundle, omitting the command tree.
  * `--help`: Show this message and exit.



### `env`

Print out current environment variables. **Usage** :
    
    
    $ comfy env [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `feedback`

Provide feedback on the Comfy CLI tool. Pass it inline to send in one shot. **Usage** :
    
    
    $ comfy feedback [OPTIONS] [MESSAGE]
    

**Arguments** :

  * `MESSAGE`: Your feedback, e.g. comfy feedback “run is great but jobs watch needs an ETA”. Omit (interactive only) to answer a few quick questions.

**Options** :

  * `--help`: Show this message and exit.



### `standalone`

Download a standalone Python interpreter and dependencies based on an existing comfyui workspace. This bundles an interpreter; it does not update ComfyUI or custom nodes. **Usage** :
    
    
    $ comfy standalone [OPTIONS]
    

**Options** :

  * `--cli-spec TEXT`: setuptools-style requirement specificer pointing to an instance of comfy-cli
  * `--pack-wheels` / `--no-pack-wheels`: Pack requirement wheels in archive when creating standalone bundle
  * `--platform CHOICE`: Create standalone Python for specified platform
  * `--proc CHOICE`: Create standalone Python for specified processor
  * `--rehydrate` / `--no-rehydrate`: Create standalone Python for CPU
  * `--help`: Show this message and exit.



### `generate`

Generate images via ComfyUI partner nodes (Flux, Ideogram, DALL·E, Recraft, Reve, …). **Usage** :
    
    
    $ comfy generate [OPTIONS] TARGET
    

**Arguments** :

  * `TARGET`: A model alias (e.g. flux-pro, ideogram-edit, dalle) or one of: list, schema, refresh, upload, resume, consent.

**Options** :

  * `--help`: Show this message and exit.



### `run-template`

Fetch a gallery template, fill its parameterized inputs (—param KEY=VALUE), and run it to completion on local ComfyUI. Paid partner-API templates require —allow-spend. **Usage** :
    
    
    $ comfy run-template [OPTIONS] NAME
    

**Arguments** :

  * `NAME`: Template name (matches `comfy templates ls` rows). [required]

**Options** :

  * `--param TEXT` / `-p`: Fill a parameterized input before running (repeatable). KEY is a slot address (`6.text`) or a unique slot name (`prompt`); VALUE parses as JSON with string fallback. List slots with `comfy templates fetch <name> -o wf.json && comfy workflow slots wf.json`.
  * `--allow-spend`: Consent to running partner-API (paid) nodes that spend Comfy credits. Required for API templates when not confirming interactively.
  * `--async`: Submit and return immediately instead of waiting for completion.
  * `--host TEXT`: ComfyUI host (default 127.0.0.1).
  * `--port INTEGER`: ComfyUI port (default 8188).
  * `--timeout INTEGER`: Per-event timeout in seconds (same semantics as `comfy run --timeout`). [default: 120]
  * `--verbose` / `--no-verbose`: Verbose execution output. [default: no-verbose]
  * `--api-key TEXT`: Comfy API key for partner-API nodes (prefer the COMFY_API_KEY env var).
  * `--gallery TEXT`: Path to a local index.json (skips the cache + fetch).
  * `--refresh`: Re-fetch the gallery index from GitHub before resolving.
  * `--json`: Stream NDJSON run events to stdout (same dialect as `comfy run --json`).
  * `--help`: Show this message and exit.



### `preview`

Render a previewable PNG from a media file (image → thumb, video → contact sheet, audio → waveform). **Usage** :
    
    
    $ comfy preview [OPTIONS] FILE
    

**Arguments** :

  * `FILE`: Image, video, or audio file to preview. [required]

**Options** :

  * `--out PATH` / `-o`: Output PNG. Defaults to `<file>`.preview.png
  * `--grid TEXT`: Contact-sheet grid for video, COLSxROWS. [default: 4x3]
  * `--width INTEGER`: Preview width in pixels. [default: 480]
  * `--help`: Show this message and exit.



### `model`

Manage models: local files on disk plus backend/cloud discovery. **Usage** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

See the Models section below.

### `node`

Manage custom nodes. **Usage** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

See the Nodes section below.

### `nodes`

Introspect ComfyUI node classes (inputs, outputs, categories). **Usage** :
    
    
    $ comfy nodes [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `ls`: List node classes.
  * `show`: Show the full schema for one node class: inputs, outputs, defaults, constraints.
  * `search`: Search node classes by name, display name, category, or description (case-insensitive, word-order-independent; falls back to close-name matches).
  * `upstream`: List nodes whose outputs can feed into `<name>`’s link inputs.
  * `downstream`: List nodes that accept any of `<name>`’s output types.
  * `path`: Routed paths from one type to another (e.g. MODEL -> IMAGE).
  * `types`: List all connection types in the loaded environment, ranked by connectivity.
  * `categories`: Browse the category tree.
  * `widget-catalog`: Emit the widget catalog: per-class widget order (plus autogrow/inputcount families) with a content-hash catalog_version.
  * `refresh`: Re-fetch node annotation data (pack/labels/cloud_disabled) from Comfy-Org/comfy-complete.



### `extension`

Turn a custom node pack’s frontend code off or on (no restart; reload the page). **Usage** :
    
    
    $ comfy extension [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `list`: List custom node folders that serve frontend code, and whether each is on.
  * `disable`: Stop a custom node folder’s frontend code from loading (reload the page to apply).
  * `enable`: Let a custom node folder’s frontend code load again (reload the page to apply).



### `templates`

Browse the Comfy workflow-template gallery. **Usage** :
    
    
    $ comfy templates [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `ls`: List gallery templates.
  * `show`: Show full details for a single template by name.
  * `refresh`: Re-download templates/index.json into the local cache.
  * `fetch`: Fetch a template’s workflow JSON from the curated gallery.
  * `get`: Resolve ONE template by `templates ls` filters and fetch its workflow in the same call.
  * `check`: Report whether a gallery template is runnable on THIS install: which of its models are present vs missing locally, whether it needs partner-API access, and any custom nodes it declares.



### `knowledge`

Inspect the curated model-knowledge bundle: status, resolve an alias, ranked picks per capability. **Usage** :
    
    
    $ comfy knowledge [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `status`: Report which knowledge bundle is loaded, where it came from, and how big it is.
  * `authoring`: Load one bounded custom-node authoring knowledge slice.
  * `resolve`: Resolve a model alias or id (e.g. ‘Kling 3.0’, minimax-h3) to its knowledge row.
  * `pick`: Ranked model picks or unranked discovery routes; omit it to list every capability.



### `workflow`

Slot-based editing of frontend-format ComfyUI workflows. **Usage** :
    
    
    $ comfy workflow [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `slots`: List the agent-tweakable slots a workflow exposes.
  * `set-slot`: Apply one or more slot overrides to a workflow in place (or —stdout).
  * `vary`: Produce N workflow variants from a per-slot value list.
  * `notes`: List the documentation notes (Note/MarkdownNote nodes) a workflow carries.
  * `print`: Render a workflow as one line of Python-like source per node, with a binding -> node id map.
  * `list`: List saved workflows (cloud store, or local ComfyUI /userdata with —where local).
  * `get`: Fetch a saved workflow’s content (cloud, or local with —where local); writes JSON to —out or stdout.
  * `save`: Save a workflow JSON to the saved-workflow store (cloud, or local ComfyUI /userdata with —where local).
  * `delete`: Delete a saved workflow (cloud, or local ComfyUI /userdata with —where local).
  * `validate`: Validate an API-format workflow without submitting.
  * `compose`: Compose a YAML blueprint of fragments into a single API-format workflow.
  * `decompose`: Project a workflow (template or API JSON) into a reusable fragment: the inverse of compose.
  * `insert-workflow`: Insert a complete workflow; emits one insert_workflow op.
  * `add-node`: Add a node to the graph; emits an add_node op.
  * `connect`: Wire an output slot to an input slot; emits a connect op.
  * `disconnect`: Remove the link from an input slot; emits a disconnect op.
  * `set-widget`: Set a widget by name (`<id>.<widget>`); emits a set_widget op.
  * `set-node-field`: Set or clear a durable node field (title/mode/flags.collapsed/flags.pinned); emits a set_node_field op (PROPOSED, op-vocabulary-v1 §1.8).
  * `delete-node`: Delete a node and its links; emits a delete_node op.
  * `delete-nodes`: Delete N nodes in one atomic write; emits one delete_node op per id (all-or-nothing).
  * `clear`: Remove every node, link, and group; emits one clear op.
  * `reset-doc`: Reset the document to the empty baseline: nodes, ids AND replay history.
  * `ls-nodes`: List nodes (id/type/title) in a workflow file.
  * `apply`: Apply a recipe / batch of edits in one pass; supports node aliases + —param.
  * `capture`: Project a workflow into a reusable recipe (the op-batch that rebuilds it).
  * `foreach`: Instantiate a recipe over N param-sets → N workflows (bulk generation).
  * `check`: Check whether Comfy Cloud runs a workflow as it is, with model remaps, or only with a build.
  * `fragment`: Inspect and validate workflow fragments.



### `manager`

Enable/disable and configure ComfyUI-Manager (lifecycle, not updates). **Usage** :
    
    
    $ comfy manager [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `disable`: Disable ComfyUI-Manager completely
  * `enable-gui`: Enable ComfyUI-Manager with new GUI
  * `disable-gui`: Disable the ComfyUI-Manager GUI (Manager stays enabled, headless)
  * `enable-legacy-gui`: Enable ComfyUI-Manager with legacy GUI
  * `migrate-legacy`: Migrate legacy git-cloned ComfyUI-Manager to .disabled
  * `uv-compile-default`: Set whether —uv-compile is used by default for custom node operations
  * `clear`: Clear reserved startup action in ComfyUI-Manager



### `pr-cache`

Manage PR cache. **Usage** :
    
    
    $ comfy pr-cache [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `list`: List cached PR builds
  * `clean`: Clean PR cache



### `code-search`

Search code across ComfyUI repositories. **Usage** :
    
    
    $ comfy code-search [OPTIONS] QUERY
    

**Arguments** :

  * `QUERY`: Search query (supports Sourcegraph syntax). Defaults to file matches; pass your own `type:` filter (e.g. `type:commit`) to override. Whitespace is not a reliable AND: whether `seedWidget serializeValue` matches both terms or one literal phrase depends on the service’s pattern-type default, which this command does not pin. Join multiple concepts with explicit `AND` instead (`seedWidget AND serializeValue`) to get the same result regardless of that default. [required]

**Options** :

  * `--repo TEXT` / `-r`: Filter by repository (e.g. ComfyUI, Comfy-Org/ComfyUI)
  * `--count INT RANGE` / `-n`: Maximum number of results [default: 20]
  * `--json` / `-j`: Output results as JSON
  * `--agent`: Mark an agent-authored query with a best-effort service hint for exclusion from query tracking and trending
  * `--help`: Show this message and exit.



### `code-search-context`

Read a bounded range from a pinned code-search result. **Usage** :
    
    
    $ comfy code-search-context [OPTIONS]
    

**Options** :

  * `--repo TEXT`: Pinned GitHub owner/name repository [required]
  * `--commit TEXT`: Full 40-character commit SHA [required]
  * `--file TEXT`: Repository-relative file path [required]
  * `--start-line INT RANGE` [required]
  * `--end-line INT RANGE` [required]
  * `--json` / `-j`
  * `--help`: Show this message and exit.



### `tracking`

Manage analytics tracking settings. **Usage** :
    
    
    $ comfy tracking [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `enable`: Opt in to anonymous usage analytics.
  * `disable`: Opt out of anonymous usage analytics.



### `cloud`

Comfy Cloud: sign in, route commands, inspect session. **Usage** :
    
    
    $ comfy cloud [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `login`: Sign in to Comfy Cloud via your browser (OAuth + PKCE).
  * `logout`: Sign out of Comfy Cloud: clears the local OAuth session and revokes every partner-node session of the sign-in, which also ends token renewal for Cloud jobs submitted with it.
  * `whoami`: Show the current Comfy Cloud sign-in status.
  * `status`: Show the current Comfy Cloud workspace, credit balance, subscription tier, concurrency limit and upgrade suggestion.
  * `set-base-url`: Persist a custom Comfy Cloud base URL (e.g. a PR-preview env).
  * `set-key`: Persist a Comfy Cloud API key (testing path; canonical sign-in is `comfy cloud login`).



### `auth`

Manage API tokens for model hosts (Civitai, Hugging Face). **Usage** :
    
    
    $ comfy auth [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `list`: List third-party API-key providers (civitai, huggingface).
  * `set`: Set or replace the API token for a third-party model host.
  * `remove`: Remove a stored third-party API token.



### `jobs`

List, inspect, and live-watch ComfyUI prompts. **Usage** :
    
    
    $ comfy jobs [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `ls`: List jobs: locally-tracked async submits + server queue/history, scoped to the resolved —where target (use —all for every target).
  * `status`: Show the status of a single prompt_id (local or —where cloud).
  * `wait`: Block until ALL given prompt_ids reach a terminal state; emit a summary.
  * `cancel`: Cancel a job.
  * `watch`: Tail live execution events for a prompt_id (WS local / polling cloud).



### `build`

Package a local ComfyUI environment into a serverless build. **Usage** :
    
    
    $ comfy build [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `init`: Scan a local ComfyUI install and write a comfy-build spec.
  * `update`: Rescan the local install and rewrite the build spec’s definition.
  * `push`: Push the local comfy-build spec to the builder.
  * `pull`: Replace the local spec with a fetched Build while retaining local asset identities.
  * `status`: Report how far the local spec is from the remote Build and from the install.
  * `ls`: List the builds you can see: your own, or every member’s on enterprise.
  * `quota`: Show the releases and active deployments the workspace holds, against its limits.
  * `show`: Show a build and its full definition.
  * `validate`: Validate the local comfy-build spec without contacting the builder.
  * `delete`: Delete a build (soft-delete).
  * `release`: Inspect and cut Build releases.
  * `refs`: Inspect the Builder’s reference catalogs.



### `deploy`

Create and manage serverless deployments. **Usage** :
    
    
    $ comfy deploy [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `run`: Submit an API-format workflow to a ready deployment.
  * `scale`: Edit a deployment’s worker bounds or stopped compute configuration.
  * `stop`: Pause a deployment while retaining its endpoint and staged models.
  * `start`: Resume a stopped or failed deployment.
  * `delete`: Enqueue teardown and soft-delete a deployment record.
  * `ls`: List deployments for this Build, or the whole workspace.
  * `show`: Show one deployment’s raw control-plane record.
  * `logs`: Show one deployment’s captured ComfyUI log snapshot.
  * `events`: Show one deployment’s status events in server order.
  * `status`: Report deployment health, release freshness, and serving activity for this Build.
  * `up`: Create or reconcile a deployment for the selected Build release.
  * `promote`: Move TARGET onto the release SOURCE serves, keeping TARGET’s id and URL.
  * `rollback`: Move a deployment back to an earlier release, keeping its id and URL.
  * `cancel`: End the update a deployment waits on; it keeps serving the release it serves.
  * `rename`: Give a deployment a new name, keeping its id and URL.
  * `history`: List the releases a deployment ran, newest first, with what moved it.
  * `refs`: Inspect deployment reference catalogs.
  * `models`: Add model files straight to a deployment, list them, remove them.



### `project`

Project conventions: init and status. **Usage** :
    
    
    $ comfy project [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `init`: Initialize the project/1 convention here: comfy.yaml marker + conventional dirs.
  * `status`: Show the governing project: defaults, blueprints, assets vs lock, recent runs.



### `assets`

Push project assets to the run target (local or cloud) and track them in the lock. **Usage** :
    
    
    $ comfy assets [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `push`: Upload changed files under assets/ to the run target; record them in the lock.
  * `library`: Browse your Comfy Cloud asset library (list, borrow, upload).



### `agent`

The local comfy agent: what it may reach, and how to let it reach more. **Usage** :
    
    
    $ comfy agent [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `permissions`: Show the agent’s requests waiting for approval, the approved folders and hosts, and a running agent’s sandbox.
  * `allow`: Approve one of the agent’s pending requests (—approve `<id>`), or let it reach a folder (—path) or host (—host).
  * `deny`: Refuse one of the agent’s pending requests; nothing is approved and the request is dropped.



### `skills`

Install the comfy agent skills into Claude Code, Cursor, Aider, and any AGENTS.md-aware tool. **Usage** :
    
    
    $ comfy skills [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `install`: Write the comfy skills into Claude Code, Cursor, and AGENTS.md.
  * `uninstall`: Remove the comfy skills from Claude Code, Cursor, and AGENTS.md.
  * `list`: List the skills `comfy skills install` writes (comfy, comfy-debug, comfy-relay, comfy-director, comfy-build, comfy-deploy, comfy-custom-nodes, comfy-run-on-cloud), plus the reference skills `comfy skills show` reads on demand.
  * `show`: Print a bundled or reference SKILL.md to stdout (default: comfy).
  * `status`: Show which skills are installed across Claude Code / Cursor / AGENTS.md.
  * `validate`: Validate a skill directory or SKILL.md against the format contract.



## Generate (partner nodes) — Beta

**`comfy generate` is in beta.** Flag names, model aliases, and output formats may change. The underlying partner endpoints are stable; the CLI surface is still evolving. File feedback on the [comfy-cli GitHub repo](https://github.com/Comfy-Org/comfy-cli/issues).

**Usage** :
    
    
    $ comfy generate [OPTIONS] <MODEL_OR_ACTION> [--<param> value]...
    

`<MODEL_OR_ACTION>` is either:

  * A **model alias** (e.g. `flux-pro`, `ideogram-edit`, `kling`, `dalle`): calls that partner model directly.
  * A **reserved action** : `list`, `schema`, `refresh`, `upload`, `resume`, `consent`.

Anything not in the reserved set is treated as a model alias and the request is dispatched to that partner endpoint. **Auth** : Run `comfy cloud login`, set the `COMFY_API_KEY` environment variable (it outranks the session), or pass `--api-key <KEY>` on each call. Get a key at [platform.comfy.org](https://platform.comfy.org). **Run-level flags** (work with any model):

  * `--download PATH`: Save the result image/video to `PATH`.
  * `--async`: Submit and return a job id immediately instead of polling to completion. Resume later with `comfy generate resume <model> <job_id>`.
  * `--json`: Emit the raw API response as JSON (useful for scripting).
  * `--timeout SECONDS`: Override the default 300s polling timeout.
  * `--api-key KEY`: Inline API key (overrides `COMFY_API_KEY`).
  * `--yes`: Skip the credit-spend confirmation. `--json` and non-TTY runs need it unless consent was already persisted with `comfy generate consent always`.
  * `--emit-workflow PATH`: Write a runnable frontend-format workflow to `PATH` instead of calling the partner proxy. Only models whose `emit_supported` is true support it, and `comfy --json generate list` reports that per model.
  * `--emit-ops`: With `--emit-workflow`, also stamp an op batch into the JSON envelope. Use `--actor ID` and `--base-version N` to label the batch.

**Examples** :
    
    
    comfy generate flux-pro --prompt "a cat on the moon" --width 1024 --height 1024 --download cat.png
    comfy generate ideogram-edit --image cat.png --mask m.png --prompt "add sunglasses" --rendering_speed TURBO
    comfy generate kling --prompt "a paper boat drifting at dusk" --duration 5 --download boat.mp4
    

### `list`

List available partner models with their short aliases. **Usage** :
    
    
    $ comfy generate list [OPTIONS]
    

**Options** :

  * `--partner TEXT` / `-p TEXT`: Filter by partner (e.g. `bfl`, `kling`, `ideogram`, `openai`).
  * `--category TEXT` / `--style TEXT` / `-c TEXT`: Filter by category (e.g. `text-to-image`, `image-edit`, `inpaint`, `upscale`, `text-to-video`, `image-to-video`).
  * `--query TEXT` / `-q TEXT`: Substring match against model id/summary.



### `schema`

Show the parameters for a specific model, including required/optional flags, types, defaults, and an example invocation. **Usage** :
    
    
    $ comfy generate schema <MODEL>
    

**Example** :
    
    
    comfy generate schema flux-pro
    comfy generate schema kling-i2v
    

### `refresh`

Refresh the local cached model catalog from the cloud OpenAPI spec. Useful when new partner models are added. **Usage** :
    
    
    $ comfy generate refresh
    

### `upload`

Upload a local file (or rehost a remote URL) to Comfy’s storage and print the signed URL. Most models accept local file paths directly — this is for cases where you want the URL explicitly (e.g. to reuse the same asset across multiple calls). **Usage** :
    
    
    $ comfy generate upload <FILE_OR_URL> [--json]
    

**Example** :
    
    
    comfy generate upload ./photo.jpg
    comfy generate upload ./photo.jpg --json
    

**Reference assets are auto-deleted after 24 hours.** Uploaded files (whether via `comfy generate upload` or implicitly when you pass a local file path to a model) are stored in a Comfy-managed GCS bucket (`api-nodes-prod`) and reachable only via a signed URL. Objects are automatically deleted **1 day after upload** by a bucket lifecycle rule. If you need an asset to persist across long-running async jobs, re-upload it before each job, or host it yourself and pass the URL directly.

### `resume`

Resume a previously submitted async job (typically a video job submitted with `--async`). Polls until the result is ready and optionally downloads it. **Usage** :
    
    
    $ comfy generate resume <MODEL> <JOB_ID> [--download PATH] [--json]
    

**Example** :
    
    
    comfy generate resume luma 7c3f9e2a --download out.mp4
    

### `consent`

Inspect or persist the credit-spend confirmation. With no argument it shows the current setting. `comfy generate consent always` persists auto-confirm for credit-spending calls, and `comfy generate consent ask` restores the prompt. **Usage** :
    
    
    $ comfy generate consent [show|always|ask]
    

### Model aliases (selected)

The following short aliases are accepted as `<MODEL>`. Run `comfy generate list` for the full, up-to-date catalog. **Popular** :

Alias| Partner| Category  
---|---|---  
`nano-banana`| Google (Gemini Flash Image)| text-to-image / image-edit  
`seedance`| ByteDance| text-to-video / image-to-video (async)  
`grok`, `grok-edit`| xAI| text-to-image / image-edit  
`grok-video`| xAI| text-to-video (async)  
  
**Everything else** :

Alias| Partner| Category  
---|---|---  
`flux-pro`, `flux-ultra`, `flux-2`| BFL| text-to-image (async)  
`flux-kontext`, `flux-kontext-max`| BFL| image-edit (async)  
`flux-fill`, `flux-expand`| BFL| inpaint / outpaint  
`ideogram`, `ideogram-edit`, `ideogram-remix`, `ideogram-reframe`, `ideogram-bg`| Ideogram| text-to-image / image-edit  
`dalle`, `dalle-edit`| OpenAI| text-to-image / image-edit  
`recraft`, `recraft-vectorize`, `recraft-rmbg`, `recraft-replace-bg`, `recraft-i2i`, `recraft-inpaint`, `recraft-upscale`, `recraft-upscale-creative`| Recraft| text-to-image / image-edit  
`reve`, `reve-edit`| Reve| text-to-image / image-edit  
`runway`| Runway| text-to-image  
`kling`, `kling-i2v`, `kling-extend`, `kling-lipsync`| Kling| text-to-video / image-to-video / video-extend / lipsync (async)  
`luma`, `luma-i2v`| Luma| text-to-video / image-to-video (async)  
`hailuo`| MiniMax| text-to-video (async)  
`runway-i2v`| Runway| image-to-video (async)  
`moonvalley-t2v`, `moonvalley-i2v`| Moonvalley| text-to-video / image-to-video (async)  
`pika`, `pika-i2v`| Pika| text-to-video / image-to-video (async)  
`vidu`, `vidu-i2v`, `vidu-extend`| Vidu| text-to-video / image-to-video / video-extend (async)  
  
## Nodes

**Usage** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

Manage custom nodes. **Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `save-snapshot`: Save a snapshot of the current ComfyUI environment.
  * `restore-snapshot`: Restore a snapshot from a snapshot file.
  * `restore-dependencies`: Restore dependencies from the installed custom nodes.
  * `update-cache`: Force-fetch remote data and populate the local Manager cache (blocking).
  * `show`: Show the node list.
  * `simple-show`: Show the node list in simple mode.
  * `install`: Install custom nodes.
  * `reinstall`: Reinstall custom nodes.
  * `uv-sync`: Batch-resolve and install all custom node dependencies via uv (requires ComfyUI-Manager v4.1+).
  * `uninstall`: Uninstall custom nodes.
  * `update`: Update custom nodes.
  * `disable`: Disable custom nodes.
  * `enable`: Enable custom nodes.
  * `fix`: Fix the dependencies of custom nodes.
  * `install-deps`: Install dependencies from a dependencies file (`.json`) or a workflow (`.png` / `.json`).
  * `deps-in-workflow`: Generate a dependencies file from a workflow (`.json` / `.png`).
  * `deps`: Report each pack’s declared Python requirements against the versions installed in the workspace venv (read-only).
  * `validate`: Validate this custom node for registry publishing.
  * `publish`: Publish the node to the registry.
  * `init`: Init the scaffolding for a custom node.
  * `pack`: Pack the current node into a zip file using git-tracked files and honoring `.comfyignore` patterns.
  * `scaffold`: Create a new ComfyUI custom node project using cookiecutter.
  * `bisect`: Bisect custom nodes for the culprit node.



### `save-snapshot`

Save a snapshot of the current ComfyUI environment. **Usage** :
    
    
    $ comfy node save-snapshot [OPTIONS]
    

**Options** :

  * `--output TEXT`: Specify the output file path. (.json/.yaml)
  * `--help`: Show this message and exit.



### `restore-snapshot`

Restore a snapshot from a snapshot file. **Usage** :
    
    
    $ comfy node restore-snapshot [OPTIONS] PATH
    

**Arguments** :

  * `PATH`: Snapshot file to restore. [required]

**Options** :

  * `--pip-non-url` / `--no-pip-non-url`: Restore pip packages registered on PyPI.
  * `--pip-non-local-url` / `--no-pip-non-local-url`: Restore pip packages registered at web URLs.
  * `--pip-local-url` / `--no-pip-local-url`: Restore pip packages specified by local paths.
  * `--fast-deps`: Use the fast (uv) dependency installer, matching `comfy install --fast-deps`. For snapshot restore this runs the uv-compile fast path (requires ComfyUI-Manager v4.1+).
  * `--uv-compile` / `--no-uv-compile`: After restoring, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--help`: Show this message and exit.



### `restore-dependencies`

Restore dependencies from the installed custom nodes. **Usage** :
    
    
    $ comfy node restore-dependencies [OPTIONS]
    

**Options** :

  * `--uv-compile` / `--no-uv-compile`: After restoring, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--help`: Show this message and exit.



### `update-cache`

Force-fetch remote data and populate the local Manager cache (blocking). **Usage** :
    
    
    $ comfy node update-cache [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `show`

Show the node list. **Usage** :
    
    
    $ comfy node show [OPTIONS] TARGET
    

**Arguments** :

  * `TARGET`: Target to display: `installed`, `enabled`, `not-installed`, `disabled`, `all`, `snapshot`, `snapshot-list` or `agent-created`. [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `simple-show`

Show the node list in simple mode. **Usage** :
    
    
    $ comfy node simple-show [OPTIONS] TARGET
    

**Arguments** :

  * `TARGET`: Target to display: `installed`, `enabled`, `not-installed`, `disabled`, `all`, `snapshot`, `snapshot-list` or `agent-created`. [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `install`

Install custom nodes. **Usage** :
    
    
    $ comfy node install [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: List of custom nodes to install [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--fast-deps`: Use the new fast dependency installer
  * `--no-deps`: Skip dependency installation
  * `--uv-compile` / `--no-uv-compile`: After installing, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--exit-on-fail`: Exit on failure
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `reinstall`

Reinstall custom nodes. **Usage** :
    
    
    $ comfy node reinstall [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: List of custom nodes to reinstall [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--fast-deps`: Use the new fast dependency installer
  * `--uv-compile` / `--no-uv-compile`: After reinstalling, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `uv-sync`

Batch-resolve and install all custom node dependencies via uv (requires ComfyUI-Manager v4.1+). **Usage** :
    
    
    $ comfy node uv-sync [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `uninstall`

Uninstall custom nodes. **Usage** :
    
    
    $ comfy node uninstall [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: List of custom nodes to uninstall [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `update`

Update custom nodes. To update ComfyUI itself or the CLI, use `comfy update`. **Usage** :
    
    
    $ comfy node update [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: `all`, or the list of custom nodes to update. `all` also updates ComfyUI itself first. [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--uv-compile` / `--no-uv-compile`: After updating, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `disable`

Disable custom nodes. **Usage** :
    
    
    $ comfy node disable [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: `all`, or the list of custom nodes to disable [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `enable`

Enable custom nodes. **Usage** :
    
    
    $ comfy node enable [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: `all`, or the list of custom nodes to enable [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `fix`

Fix the dependencies of custom nodes. **Usage** :
    
    
    $ comfy node fix [OPTIONS] NODES...
    

**Arguments** :

  * `NODES...`: `all`, or the list of custom nodes to fix [required]

**Options** :

  * `--channel TEXT`: Specify the operation mode
  * `--uv-compile` / `--no-uv-compile`: After fixing, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `install-deps`

Install dependencies from a dependencies file (`.json`) or a workflow (`.png` / `.json`). **Usage** :
    
    
    $ comfy node install-deps [OPTIONS]
    

**Options** :

  * `--deps TEXT`: Dependency spec file (.json)
  * `--workflow TEXT`: Workflow file (.json/.png)
  * `--channel TEXT`: Specify the operation mode
  * `--uv-compile` / `--no-uv-compile`: After installing, batch-resolve all dependencies via uv pip compile (requires ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `deps-in-workflow`

Generate a dependencies file from a workflow (`.json` / `.png`). **Usage** :
    
    
    $ comfy node deps-in-workflow [OPTIONS]
    

**Options** :

  * `--workflow TEXT`: Workflow file (.json/.png) [required]
  * `--output TEXT`: Output file (.json) [required]
  * `--channel TEXT`: Specify the operation mode
  * `--mode TEXT`: `remote`, `local` or `cache`.
  * `--help`: Show this message and exit.



### `deps`

Report each pack’s declared Python requirements against the versions installed in the workspace venv (read-only). **Usage** :
    
    
    $ comfy node deps [OPTIONS] [PACK_NAMES]...
    

**Arguments** :

  * `PACK_NAMES...`: Pack directory names to report on (case-insensitive). Omit to report every installed pack.

**Options** :

  * `--registry TEXT`: Registry node id of a not-yet-installed pack to include, so its declared dependencies can be checked for conflicts before installing. Repeatable, and additive with the pack names above. Always reports the pack’s latest published version: the registry exposes no read-only endpoint for a pinned version’s dependencies. Installs nothing.
  * `--refresh`: Bypass the 1h cache of registry lookups (only affects `--registry`).
  * `--help`: Show this message and exit.



### `validate`

Validate this custom node for registry publishing. **Usage** :
    
    
    $ comfy node validate [OPTIONS]
    

**Options** :

  * `--agent-pack`: Also run the advisory agent-pack hygiene check. It runs on its own when the pack carries the local agent’s install record or an `agent.` extension name.
  * `--help`: Show this message and exit.



### `publish`

Publish the node to the registry. **Usage** :
    
    
    $ comfy node publish [OPTIONS]
    

**Options** :

  * `--token TEXT`: Personal Access Token for publishing
  * `--changelog TEXT`: Changelog text for this version, shown in the registry’s Updates section (env var: `COMFY_NODE_CHANGELOG`).
  * `--changelog-file TEXT`: Read the changelog for this version from a file; use `-` to read stdin. Mutually exclusive with `--changelog`.
  * `--help`: Show this message and exit.



### `init`

Init the scaffolding for a custom node. **Usage** :
    
    
    $ comfy node init [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `pack`

Pack the current node into a zip file using git-tracked files and honoring `.comfyignore` patterns. **Usage** :
    
    
    $ comfy node pack [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `scaffold`

Create a new ComfyUI custom node project using cookiecutter. **Usage** :
    
    
    $ comfy node scaffold [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `bisect`

Bisect custom nodes to find the culprit node. **Usage** :
    
    
    $ comfy node bisect [OPTIONS] COMMAND [ARGS]...
    

**Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `start`: Start a new bisect session with optionally pinned nodes to always enable, and optional ComfyUI launch args.
  * `good`: Mark the current active set as good, indicating the problem is outside the test set.
  * `bad`: Mark the current active set as bad, indicating the problem is within the test set.
  * `reset`: Reset the current bisect session.



#### `start`

Start a new bisect session with optionally pinned nodes to always enable, and optional ComfyUI launch args. **Usage** :
    
    
    $ comfy node bisect start [OPTIONS] [EXTRA_ARGS]...
    

**Arguments** :

  * `EXTRA_ARGS...`: Extra arguments passed through to the ComfyUI launch.

**Options** :

  * `--pinned-nodes TEXT`: Pinned nodes always enable during the bisect
  * `--help`: Show this message and exit.



#### `good`

Mark the current active set as good, indicating the problem is outside the test set. **Usage** :
    
    
    $ comfy node bisect good [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



#### `bad`

Mark the current active set as bad, indicating the problem is within the test set. **Usage** :
    
    
    $ comfy node bisect bad [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



#### `reset`

Reset the current bisect session. **Usage** :
    
    
    $ comfy node bisect reset [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



## Models

**Usage** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

Manage models: local files on disk plus backend/cloud discovery. **Options** :

  * `--help`: Show this message and exit.

**Commands** :

  * `download`: Download model file from url
  * `download-status`: Report the progress of one download, background or foreground.
  * `downloads`: List every download this workspace knows about, newest first.
  * `download-cancel`: Kill a background download’s worker and remove its partial file.
  * `remove`: Remove one or more downloaded models by name or via interactive selection.
  * `list`: List local models on disk.
  * `list-folders`: List model folders on the backend/cloud.
  * `list-folder`: List model files in a specific folder on the backend/cloud.
  * `search`: Search models on the cloud or a local target.
  * `show`: Show one model by exact name.
  * `upload`: Upload one model file to your Comfy Cloud model library.



### `download`

Download a model file from a URL. When `--relative-path` is omitted, a CivitAI or Hugging Face link is filed under `models/<type>/<base model>`, or in the folder a running local ComfyUI reports for that model type. The CLI asks for whichever of the two it cannot work out itself, which for a Hugging Face link means both. Any other URL is saved to `models`. **Usage** :
    
    
    $ comfy model download [OPTIONS]
    

**Options** :

  * `--url TEXT`: The URL from which to download the model. [required]
  * `--relative-path TEXT`: The relative path from the current workspace to install the model.
  * `--filename TEXT`: The filename to save the model.
  * `--set-civitai-api-token TEXT`: Set the CivitAI API token to use for model downloading.
  * `--set-hf-api-token TEXT`: Set the Hugging Face API token to use for model downloading.
  * `--downloader TEXT`: Download backend: `httpx` (default) or `aria2` (requires an aria2 RPC server).
  * `--background`: Detach the byte transfer to a background worker and return immediately with a download id. Poll it with `comfy model download-status <id>`.
  * `--help`: Show this message and exit.



### `download-status`

Report the progress of one download, background or foreground. **Usage** :
    
    
    $ comfy model download-status [OPTIONS] DOWNLOAD_ID
    

**Arguments** :

  * `DOWNLOAD_ID`: The download id. `download --background` prints it when it starts, and `comfy model downloads` lists it for either kind. [required]

**Options** :

  * `--help`: Show this message and exit.



### `downloads`

List every download this workspace knows about, newest first. Both kinds appear here: a plain `comfy model download` claims its destination the same way a `--background` one does, which is what makes a second run refuse instead of racing into the same file. The rendered table shows ID, status, percent, bytes, elapsed and destination, so add `--json` (`comfy --json model downloads`) when you need the `kind` field, which is the only thing that tells the two apart. The first column is the `ID` that `download-status` and `download-cancel` take, so a foreground download, which never prints one, is still findable here. **Usage** :
    
    
    $ comfy model downloads [OPTIONS]
    

**Options** :

  * `--help`: Show this message and exit.



### `download-cancel`

Kill a background download’s worker and remove its partial file. Background only: a live foreground download is refused with `model_download_foreground_cancel` and the instruction to press Ctrl-C in its own terminal. A dead foreground record is still cleaned up here. **Usage** :
    
    
    $ comfy model download-cancel [OPTIONS] DOWNLOAD_ID
    

**Arguments** :

  * `DOWNLOAD_ID`: The download id. `download --background` prints it when it starts, and `comfy model downloads` lists it for either kind. [required]

**Options** :

  * `--help`: Show this message and exit.



### `remove`

Remove one or more downloaded models by name or via interactive selection. **Usage** :
    
    
    $ comfy model remove [OPTIONS]
    

**Options** :

  * `--relative-path TEXT`: The relative path from the current workspace where the models are stored. [default: models]
  * `--model-names TEXT`: List of model filenames to delete, separated by spaces
  * `--confirm` / `--no-confirm`: Confirm for deletion and skip the prompt
  * `--help`: Show this message and exit.



### `list`

List local models on disk (files already downloaded into the current workspace). For backend/cloud discovery use `comfy model list-folders` or `list-folder`. **Usage** :
    
    
    $ comfy model list [OPTIONS]
    

**Options** :

  * `--relative-path TEXT`: The relative path from the current workspace where the models are stored. [default: models]
  * `--help`: Show this message and exit.



### `list-folders`

List model folders on the backend/cloud, on the resolved server (cloud: `/api/experiment/models`, local server: `/models`). For files already on disk in your workspace, use `comfy model list`. **Usage** :
    
    
    $ comfy model list-folders [OPTIONS]
    

**Options** :

  * `--where TEXT`: Override the resolved routing mode.
  * `--host TEXT`: Server host (defaults to `COMFY_LOCAL_URL` or `127.0.0.1`). Local targets only.
  * `--port INTEGER`: Server port (defaults to `COMFY_LOCAL_URL` or `8188`). Local targets only.
  * `--help`: Show this message and exit.



### `list-folder`

List model files in a specific folder on the backend/cloud, on the resolved server. Returns name and pathIndex per entry, without enrichment. For files already on disk in your workspace, use `comfy model list`. **Usage** :
    
    
    $ comfy model list-folder [OPTIONS] FOLDER
    

**Arguments** :

  * `FOLDER`: Folder name (e.g. `loras`, `checkpoints`). [required]

**Options** :

  * `--where TEXT`: Override the resolved routing mode.
  * `--limit INTEGER`: Cap output to N rows.
  * `--host TEXT`: Server host (defaults to `COMFY_LOCAL_URL` or `127.0.0.1`). Local targets only.
  * `--port INTEGER`: Server port (defaults to `COMFY_LOCAL_URL` or `8188`). Local targets only.
  * `--help`: Show this message and exit.



### `search`

Search models. Cloud: enriched via `/api/assets`. Local: filename match across every `/models` folder, with `--type` scoping it to one. **Usage** :
    
    
    $ comfy model search [OPTIONS]
    

**Options** :

  * `--text TEXT` / `-t`: Match the model name (case-insensitive). Every word must appear, in any order, ignoring `-`, `_` and `.` separators, so `wan 2.2` also finds `wan2.2_t2v_model.safetensors`. Cloud narrows with the longest query fragment first and only falls back to that separator-insensitive scan when the first pass finds nothing, so a file that matches only after separators are ignored can be missed when another file matches directly.
  * `--type TEXT`: Model type: `lora`, `checkpoint`, `vae`, `controlnet`, and so on.
  * `--limit INTEGER`: Cap results. [default: 20]
  * `--include-public` / `--mine-only`: Cloud only: include public/shared assets. On a local target this flag is ignored. [default: include-public]
  * `--where TEXT`: Override the resolved routing mode.
  * `--host TEXT`: Server host (defaults to `COMFY_LOCAL_URL` or `127.0.0.1`). Local targets only.
  * `--port INTEGER`: Server port (defaults to `COMFY_LOCAL_URL` or `8188`). Local targets only.
  * `--help`: Show this message and exit.



### `show`

Show one model by exact name. Surfaces both metadata bags verbatim alongside the projected row. **Usage** :
    
    
    $ comfy model show [OPTIONS] NAME
    

**Arguments** :

  * `NAME`: Exact model filename (e.g. `wan2.2_vae.safetensors`). [required]

**Options** :

  * `--where TEXT`: Override the resolved routing mode.
  * `--host TEXT`: Server host, for parity with the other `models` verbs. `show` needs the cloud asset catalog, so a local target (including one named here) is reported as unsupported.
  * `--port INTEGER`: Server port, for parity with the other `models` verbs. `show` needs the cloud asset catalog, so a local target (including one named here) is reported as unsupported.
  * `--help`: Show this message and exit.



### `upload`

Upload one named `.safetensors` model file (up to 25 GB) to your Comfy Cloud model library, so a workflow run on Comfy Cloud can load it. Only the named file is uploaded, and the upload succeeds only once Comfy Cloud’s hash of the stored file matches this file’s. A dropped upload resumes on a rerun only when the server offers resumable uploads and the saved session still matches this account and workspace; otherwise the transfer starts over. Run with `--dry-run` first to see its sha256 and whether Comfy Cloud already has it. The 25 GB ceiling needs resumable uploads; when the server cannot resume, the transfer falls back to a single PUT, which accepts up to 2 GiB. **Usage** :
    
    
    $ comfy model upload [OPTIONS] FILE
    

**Arguments** :

  * `FILE`: The `.safetensors` file to upload. [required]

**Options** :

  * `--type TEXT`: Model folder to file it under (e.g. `loras`, `checkpoints`, `vae`). `comfy model list-folders --where cloud` lists them. [required]
  * `--workspace TEXT`: The Comfy Cloud workspace id the upload was approved for (`comfy cloud status`). If this sign-in uploads into another, nothing is uploaded.
  * `--expected-sha256 TEXT`: The sha256 a `--dry-run` reported. If the file’s bytes no longer have it, nothing is uploaded.
  * `--dry-run`: Check the file, the folder, the workspace and the library, and report the file’s sha256 and whether Comfy Cloud already has it; upload nothing.
  * `--yes` / `-y`: Upload without asking.
  * `--where TEXT`: Override the resolved routing mode.
  * `--help`: Show this message and exit.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/comfy-cli/reference.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/comfy-cli/reference)

[Get started](https://docs.comfy.org/comfy-cli/getting-started)[Troubleshooting](https://docs.comfy.org/comfy-cli/troubleshooting)
