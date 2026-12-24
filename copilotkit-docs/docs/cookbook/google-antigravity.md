---
url: https://docs.copilotkit.ai/cookbook/google-antigravity/
title: Google Antigravity
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:37.941047+00:00
---

# Google Antigravity

> Source: https://docs.copilotkit.ai/cookbook/google-antigravity/

# Google Antigravity

Build an agent on Google Antigravity that fixes a repository's failing CI and proves the fix, while CopilotKit's chat shows the diff, the live test results and each approval.

Copy MarkdownOpen

[Google Antigravity](https://github.com/google-antigravity/antigravity-sdk-python) is Google's agent SDK. Its harness calls Gemini and gives the agent real tools: it reads and edits files and runs shell commands in a folder you choose. The [Antigravity AG-UI SDK (`ag-ui-antigravity`)](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/antigravity/python) serves that agent over [AG-UI](https://docs.ag-ui.com/), so a [CopilotKit](https://www.copilotkit.ai/) app can chat with it. This page calls `google-antigravity` the Antigravity SDK and `ag-ui-antigravity` the adapter.

Antigravity in OpenBot

[OpenBot](https://open.bot) ships Google Antigravity as one of its Bots, built on the same Antigravity AG-UI SDK. If you want Antigravity as an always-on coworker you can self-host, start at [open.bot](https://open.bot).

This recipe walks through **Repo Doctor** , an app that fixes broken CI on GitHub repos. It reads the CI results, runs the tests, reproduces the failure, then fixes the code, shows the change as a diff and proves the fix before pushing it. You approve or deny each risky step, or let auto-approve handle it, then download a report of the whole run.

![Repo Doctor after fixing google-gemini/genai-processors: the conversation list on the left, a green test results card in the chat reading 'All 554 tests pass' followed by the pushed fix branch and the agent's summary, and a side panel showing the passing check, 554 of 554 tests passing across five test runs, and 22 approvals.](https://docs.copilotkit.ai/images/cookbook/antigravity-hero.webp)

Part| Responsibility  
---|---  
**Antigravity**|  The harness. Calls Gemini and runs the built-in file and shell tools inside the conversation's folder.  
**Antigravity AG-UI SDK**|  Serves the agent over AG-UI, pauses risky tools as interrupts, and syncs shared state.  
**Repo Doctor tools**|  Clone the repository, read CI, install, test, run a check, show the diff, and push.  
**CopilotKit + AG-UI**|  The chat, the approval cards, the diff card, the A2UI test results card, and the side panel.  
**CopilotKit Intelligence**|  Saves each person's conversations and records Product Analytics.  
  
This recipe renders tool calls and A2UI surfaces, and pauses the agent for approvals. For the background, see [Generative UI](https://docs.copilotkit.ai/generative-ui/tool-based) and [Human-in-the-loop](https://docs.copilotkit.ai/human-in-the-loop).

## What you'll buildCopy Anchor Link

A chat that takes a repository from failing CI to a pushed fix:

  * You name a public GitHub repository, or click one of the cards on the start screen.
  * The agent reads CI and tells you what is failing. Each risky step (an install, a check, a file edit, a push) shows up as a card with **Approve** and **Deny**.
  * You watch the test results go from red to green in the chat, with the change shown as a diff.
  * At the end you get a pushed fix branch and a report you can download.



The side panel keeps track of the repository, the check, every test run and every decision you made.

![Repo Doctor architecture: in the browser, the CopilotKit chat, approval card, diff card, test results and side panel talk to the CopilotKit runtime on Cloud Run; the runtime streams AG-UI events to the Python agent, whose Antigravity harness calls Gemini, edits the per-conversation workspace and runs the CI tools against GitHub; the runtime sends threads and analytics to CopilotKit Intelligence; workspaces are snapshotted to Cloud Storage and keys come from Secret Manager.](https://docs.copilotkit.ai/images/cookbook/antigravity-repo-doctor-architecture.webp)

## Before you startCopy Anchor Link

You'll need Node.js 22 or newer, [pnpm](https://pnpm.io/), Python 3.13, [uv](https://docs.astral.sh/uv/), `git`, and a C compiler for projects with native extensions (the Xcode command line tools on macOS). Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

The agent installs and runs the cloned repository's code on your machine, so try it on repositories you trust.

## Quick startCopy Anchor Link

The finished example lives in the CopilotKit repo:

Copy Text
    
    
    git clone --depth 1 https://github.com/CopilotKit/CopilotKit.git
    cd CopilotKit/examples/showcases/antigravity-repo-doctor
    pnpm install && pnpm dev

The first `pnpm dev` creates `.env`, installs the Python agent with uv and stops until you add your Gemini key. Add it and run `pnpm dev` again. Open <http://localhost:3000>, type your name in the navbar, and click the **google-gemini/genai-processors** card.

The steps below build the same app one piece at a time. Every snippet comes from the example, and each title is the file it lives in, so you can open the full file next to the page. A `# ...` or `// ...` line marks code left out.

## Build it step by stepCopy Anchor Link

### Create the web appCopy Anchor Link

Repo Doctor is two processes: a Next.js app with the chat and the CopilotKit runtime, and a Python agent next to it in `agent/`. Start with the Next.js app and the CopilotKit packages, at the versions the example uses:

Copy Text
    
    
    pnpm create next-app@16.4.1 repo-doctor --yes
    cd repo-doctor
    pnpm add @copilotkit/react-core@1.79.0 @copilotkit/runtime@1.79.0 @copilotkit/a2ui-renderer@1.79.0 @ag-ui/client@1.0.2 zod@3.25.76

`@copilotkit/a2ui-renderer` draws the test results card, and `@ag-ui/client` connects the runtime to the Python agent. The A2UI catalog needs zod 3, so `zod` stays on 3.25.76.

The provider wraps the app. It points at the runtime route, registers the A2UI catalog for the test results card (you'll build it in a later step), and turns on the CopilotKit Inspector in development:

src/components/shell/app-shell.tsx

Copy Text
    
    
    "use client";
    
    import {
      CopilotChatConfigurationProvider,
      CopilotKit,
    } from "@copilotkit/react-core/v2";
    import { catalog } from "@/a2ui/catalog";
    // ...
    
    const A2UI = { catalog };
    
    // ...
    
    export function AppShell(props: ShellProps) {
      return (
        <CopilotKit
          runtimeUrl="/api/copilotkit"
          useSingleEndpoint={false}
          a2ui={A2UI}
          enableInspector={process.env.NODE_ENV === "development"}
        >
          <CopilotChatConfigurationProvider agentId={AGENT_ID}>
            {/* ... */}
          </CopilotChatConfigurationProvider>
        </CopilotKit>
      );
    }

`AGENT_ID` is the agent name that the runtime route and every hook share. The example defines it in `src/lib/agent-id.ts`:

src/lib/agent-id.ts

Copy Text
    
    
    export const AGENT_ID = "repo-doctor";

`src/app/page.tsx` renders `AppShell`, which lays out the chat in the middle and the side panel on the right. The chat is `CopilotChat`, pointed at the agent:

src/components/chat/chat-panel.tsx

Copy Text
    
    
    <CopilotChat
      // ...
      agentId={AGENT_ID}
      className="h-full"
      welcomeScreen={Welcome}
      // ...
    />

`welcomeScreen` replaces the empty chat with the start screen and its repository cards. The full layout is in [`app-shell.tsx`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/src/components/shell/app-shell.tsx) and [`chat-panel.tsx`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/src/components/chat/chat-panel.tsx).

### Create the agentCopy Anchor Link

The agent is a uv project in `agent/`. Create it and add the Antigravity SDK and the adapter in one go:

Copy Text
    
    
    uv init --package --name repo-doctor agent
    cd agent
    uv add ag-ui-antigravity==0.2.1 google-antigravity==0.1.22 ag-ui-protocol==1.0.0 fastapi==0.143.2 "uvicorn[standard]==0.54.0" pydantic==2.14.1 pydantic-settings==2.16.0

`google-antigravity` is the Antigravity SDK with the harness, and the adapter ([`ag-ui-antigravity`](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/antigravity/python)) serves it over AG-UI.

Copy the whole [example's agent folder](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor) into `agent/src/repo_doctor`. The steps below explain `agent.py`, `server.py`, `tools.py` and `a2ui.py`. The other files are helpers that those four import:

  * [`config.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/config.py) reads `.env` and sets the folders the agent works in.
  * `shell.py` runs commands, `workspace.py` manages the conversation's folder, and `project.py` works out the install and test commands.
  * `approvals.py`, `ci.py`, `guards.py`, `harness_steps.py`, `safety.py`, `snapshot.py`, `test_report.py`, `uvcache.py` and `venvs.py` are the rest of the helpers.



The agent is an `AntigravityAgent` from the adapter, here through a small subclass. The config picks the model and the prompt, lists the built-in tools the agent may use, points the harness at a workspace folder, and turns on approvals:

agent/src/repo_doctor/agent.py

Copy Text
    
    
    # ...
    def create_agent(settings: Settings) -> ThreadScopedAntigravityAgent:
        # ...
        return ThreadScopedAntigravityAgent(
            settings=settings,
            # ...
            model=settings.gemini_model,
            api_key=settings.gemini_api_key.get_secret_value(),
            # ...
            system_instructions=SYSTEM_INSTRUCTIONS,
            capabilities=CapabilitiesConfig(enabled_tools=ENABLED_BUILTINS, enable_subagents=False),
            # Replaced per thread by ThreadScopedAntigravityAgent._build_agent.
            workspaces=[str(settings.workspace_root)],
            # ...
            tool_approval=True,
            auto_approve_tools=list(AUTO_APPROVED),
            # ...
        )

`tool_approval=True` pauses every tool call that is not in `auto_approve_tools`:

  * **Runs on its own:** the read-only built-ins (list, search, find and view files), plus `clone_repo`, `ci_status`, `run_tests` and `show_diff`.
  * **Waits for you:** installs, checks, file edits, shell commands and pushes.



`ENABLED_BUILTINS` turns on the file and shell tools plus `finish`, which the harness needs to end a turn.

The prompt in [`prompts.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/prompts.py) tells the model which tool to use when, and that a fix only counts as verified when a check goes from failed to passed.

One call turns the agent into an AG-UI endpoint. `create_antigravity_app` returns a FastAPI app that serves the agent at `POST /`:

agent/src/repo_doctor/server.py

Copy Text
    
    
    from ag_ui_antigravity import create_antigravity_app
    
    # ...
    
    def create_app() -> FastAPI:
        settings = get_settings()
        # ...
        agent = create_agent(settings)
        app: FastAPI = create_antigravity_app(agent, path="/")
        # ...
        return app
    
    
    def main() -> None:
        settings = get_settings()
        # ...
        uvicorn.run(create_app(), host=settings.agent_host, port=settings.agent_port)

Both processes read the same `.env` at the project root. Put your Gemini key in it, and a GitHub token if you have one (a read-only token raises the CI lookups from 60 to 5,000 an hour). `AGENT_URL` tells the web app where the agent listens:

.env

Copy Text
    
    
    GEMINI_API_KEY=
    GITHUB_TOKEN=
    AGENT_URL=http://127.0.0.1:8000/

Start the agent from `agent/` with `uv run python -m repo_doctor.server`. It listens on 127.0.0.1:8000.

### Connect the runtimeCopy Anchor Link

The runtime route connects the chat to the Python agent over AG-UI. `HttpAgent` sends each run to the agent's URL, and the `a2ui` option turns on the A2UI middleware, which passes the agent's test results cards to the chat:

src/app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { HttpAgent } from "@ag-ui/client";
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    // ...
    
    const agent = new HttpAgent({ url: env.AGENT_URL });
    
    const runtime = new CopilotRuntime({
      agents: { [AGENT_ID]: agent },
      a2ui: { injectA2UITool: false },
      // ...
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;
    export const PATCH = handler;
    export const DELETE = handler;

The harness calls Gemini, so the runtime never calls a model itself. `injectA2UITool: false` tells the runtime that the agent writes its own A2UI surfaces, so the model gets no extra render tool. The left-out lines connect CopilotKit Intelligence when you add a key, which the CopilotKit Intelligence section covers.

Run `pnpm dev` in one terminal and the agent in another. Open <http://localhost:3000> and say hello. The agent answers in the chat.

### Give the agent its CI toolsCopy Anchor Link

The agent's own tools live in [`tools.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/tools.py):

  * `clone_repo` makes a shallow clone.
  * `ci_status` reads the latest GitHub Actions results and names the failed jobs and steps.
  * `install_dependencies` installs the project.
  * `run_tests` runs the test suite.
  * `run_check` runs one command that reproduces the failure.
  * `show_diff` returns the real `git diff`.
  * `git_push` commits the fix on a new branch and pushes it to a local repository, never to GitHub.



Each one is a plain async function with a docstring. Antigravity reads the signature and the docstring and offers the function to the model next to its built-in file tools.

![The chat after asking 'Why is CI failing on google-gemini/genai-processors?': tool rows for the clone of main, a CI check showing Python package failing on build \(3.11\), build \(3.12\) and build \(3.13\), a read of .github/workflows/python-tests.yml, and the installed dependencies listed as package chips.](https://docs.copilotkit.ai/images/cookbook/antigravity-ci-tools.webp)

Tools keep a record of what happened in shared state, which the side panel reads later. `experimental_set_state` replaces that state and streams it to the browser right away, so this helper merges each change into the current state:

agent/src/repo_doctor/tools.py

Copy Text
    
    
    from ag_ui_antigravity import experimental_get_state, experimental_set_state
    
    # ...
    
    def _update_state(**changes: Any) -> None:
        experimental_set_state({**_state(), **changes})

`clone_repo` is the first tool the agent calls. It clones the repository, then stores what it learned under `repo` in shared state:

agent/src/repo_doctor/tools.py

Copy Text
    
    
    async def clone_repo(repo_ref: str) -> dict[str, Any]:
        """Clones a public GitHub repository into this conversation's workspace."""
        try:
            slug = parse_repo_ref(repo_ref)
        except ValueError as exc:
            return _error(str(exc))
        # ...
        cloned = await shell.run(
            [
                "git",
                "clone",
                "--depth",
                "1",
                "--no-tags",
                f"https://github.com/{slug}.git",
                ".",
            ],
            cwd=repo,
            timeout=timeout,
        )
        if not cloned.ok:
            return _error(f"git clone failed: {cloned.output.strip()[-800:]}")
        await ensure_local_push_remote()
        # ...
        info: dict[str, Any] = {
            "slug": slug,
            "path": str(repo),
            "url": f"https://github.com/{slug}",
            "branch": branch,
            # ...
        }
        # ...
        _update_state(repo=info)
        # ...

A few things to notice:

  * Errors come back as `{"ok": False, "error": ...}` instead of being raised, so the model reads them and decides what to do next.

  * Pushes stay local:

    * `ensure_local_push_remote` renames the GitHub remote to `upstream` and turns off its push URL.
    * It adds a local bare repository as `origin`.
    * `git_push` pushes to that bare repository by its path, with git hooks off. It does not push to `origin`.
    * `git_push` refuses when the repository's config rewrites URLs.

A push can never reach GitHub, even if a shell command changes `origin`.

  * `ci_status` runs next. It lists the failed steps of each workflow, which is usually enough for the model to find the matching command in the workflow file ([`ci.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/ci.py)).




`build_tools(workspace, settings)` returns the seven tools bound to one folder. `ThreadScopedAntigravityAgent` calls it for each conversation in `_build_agent` ([`agent.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/agent.py)), so two conversations never share a checkout.

### Prove the fixCopy Anchor Link

Passing tests alone do not prove that the fix addressed the failure CI saw. That is the job of `run_check`. The agent turns the failing CI step into one short command and runs it twice: before the fix, when it must fail, and after the fix, when it must pass:

agent/src/repo_doctor/tools.py

Copy Text
    
    
    async def run_check(command: str, label: str) -> dict[str, Any]:
        """Runs one shell command that reproduces a failing CI step, and records it."""
        # ...
        result = await shell.run(
            [shell_bin, "-c", command], cwd=repo, timeout=CHECK_TIMEOUT_SECONDS, env=_check_env()
        )
        # ...
        exit_code = result.exit_code
        status = "passed" if exit_code == 0 else "failed"
        # ...
        checks: list[dict[str, Any]] = list(_state().get("checks", []))
        number = len(checks) + 1
        record = {
            "run": number,
            "label": label,
            "command": command,
            "status": status,
            # ...
        }
        checks.append(record)
        _update_state(checks=checks)
        return {
            "ok": True,
            **record,
            "output_tail": _ANSI.sub("", result.output)[-_CHECK_TAIL_CHARS:],
        }

  * The exit code decides passed or failed. A check that runs past two minutes counts as failed.
  * Every check is added to `checks` in shared state, so the side panel lists the failed run and the passed run together.

![Two run_check cards for 'pytest genai_processors/tests/sql_cache_test.py': Check 1 failed with exit 2 before the fix, and Check 2 passed with exit 0 after it, its output ending in '7 passed in 1.19s'.](https://docs.copilotkit.ai/images/cookbook/antigravity-prove-fix.webp)

### Approve or deny each risky stepCopy Anchor Link

When the model calls a tool that needs approval, the adapter keeps the call waiting and ends the run with an interrupt. Its reason is `tool_approval`, and its metadata carries the tool's name and arguments. [`useInterrupt`](https://docs.copilotkit.ai/reference/hooks/useInterrupt) renders a card for it, and `resolve` sends your answer back with the interrupt's id, which continues the waiting call:

src/components/chat/tool-renderers.tsx

Copy Text
    
    
    useInterrupt({
      agentId: AGENT_ID,
      enabled: (event) =>
        (event.value as { reason?: string } | undefined)?.reason ===
        "tool_approval",
      render: ({ interrupt, resolve }) => {
        const { tool_name, args, ...meta } = (interrupt?.metadata ?? {}) as {
          tool_name?: string;
          args?: Record<string, unknown>;
        } & Record<string, unknown>;
        const tool = tool_name ?? "tool";
        return (
          <ApprovalCard
            key={interrupt?.id}
            request={{ tool, args: args ?? {}, meta }}
            repoPath={repoPath}
            autoApprove={autoApprove && !ALWAYS_ASK.has(tool)}
            onAnswer={(answer: ApprovalAnswer) => resolve(answer, interrupt?.id)}
          />
        );
      },
    });

The card sends `{ approved: true }` or `{ approved: false, message }`, the shape the adapter reads. A denied call is blocked, and your message goes back to the model so it knows why you said no.

![An approval card in the chat titled 'Install dependencies', showing the exact uv install command, the note 'The agent is paused until you answer.' and the Add a note, Deny and Approve buttons.](https://docs.copilotkit.ai/images/cookbook/antigravity-approval-card.webp)

  * The card shows exactly what will run: the install command, the check, the lines a file edit changes, or the branch it pushes.
  * With the navbar's **Auto-approve** switch on, the card answers by itself. Pushes are on an always-ask list, so the switch never answers them.
  * The agent logs every decision under `approvals` in shared state.



### Show the fix as a diffCopy Anchor Link

`show_diff` returns the workspace's real `git diff` and a one-sentence summary from the model. [`useRenderTool`](https://docs.copilotkit.ai/reference/hooks/useRenderTool) matches a tool call by name and draws it in the chat:

src/components/chat/tool-renderers.tsx

Copy Text
    
    
    const Any = z.record(z.unknown());
    
    // ...
    
    useRenderTool({
      name: "show_diff",
      agentId: AGENT_ID,
      parameters: Any,
      render: (p) => <DiffBlock status={p.status} result={p.result} />,
    });

  * `p.status` moves from `inProgress` to `executing` to `complete`.
  * `p.result` holds the tool's JSON result once it finishes.
  * `DiffBlock` waits for `complete`, then hands the summary and the patch to `DiffCard`, which draws each file with its added and removed lines.



The other tools get a row or a card the same way in [`tool-renderers.tsx`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/src/components/chat/tool-renderers.tsx).

![The Proposed fix diff card for genai-processors: two files changed, genai_processors/mcp.py and pyproject.toml, with the old lines in red and the new lines in green, under a one-sentence summary of the fix.](https://docs.copilotkit.ai/images/cookbook/antigravity-diff-card.webp)

### Draw the test results with A2UICopy Anchor Link

The test results card is an [A2UI](https://docs.copilotkit.ai/generative-ui/a2ui) surface: the agent describes the card as components and data, and CopilotKit draws it with the app's own component. `run_tests` runs the suite, turns the output into a `TestReport`, and returns `a2ui_operations` next to the results the model reads:

agent/src/repo_doctor/tools.py

Copy Text
    
    
    async def run_tests(target: str = "") -> dict[str, Any]:
        """Runs the test suite and shows a live report card to the user."""
        # ...
        return {
            # Painted by CopilotKit's A2UI middleware; the model can ignore it.
            "a2ui_operations": report_surface_operations(report, run=number),
            "status": report.status,
            "summary": report.headline(),
            # ...
        }

`a2ui.py` builds the three operations: create the surface, set its one `TestReport` component, and fill its data:

agent/src/repo_doctor/a2ui.py

Copy Text
    
    
    # Must match CATALOG_ID in src/a2ui/catalog.tsx (the Next.js app).
    CATALOG_ID = "https://repo-doctor.dev/a2ui/catalog/v1"
    
    # ...
    
    COMPONENTS: list[dict[str, Any]] = [
        {
            "id": "root",
            "component": "TestReport",
            **{name: {"path": f"/{name}"} for name in _BINDINGS},
        }
    ]
    
    # ...
    
    def report_surface_operations(report: TestReport, *, run: int) -> list[dict[str, Any]]:
        sid = surface_id(run)
        return [
            {"version": "v0.9", "createSurface": {"surfaceId": sid, "catalogId": CATALOG_ID}},
            {"version": "v0.9", "updateComponents": {"surfaceId": sid, "components": COMPONENTS}},
            {
                "version": "v0.9",
                "updateDataModel": {
                    "surfaceId": sid,
                    "path": "/",
                    "value": report_data(report, run=run),
                },
            },
        ]

The component tree never changes. Every prop is a `{ path }` binding into the data model, and each run only fills the data. Each run also gets its own surface id, `test-run-1`, `test-run-2` and so on, so a new run adds a new card instead of replacing the last one.

On the web side, the definitions are the contract between the agent and the card: the components the agent may name, with a zod schema for each one's props. Each prop can be a value or a `{ path }` binding:

src/a2ui/definitions.ts

Copy Text
    
    
    const binding = z.object({ path: z.string() });
    const dyn = <T extends z.ZodTypeAny>(schema: T) => z.union([schema, binding]);
    
    // ...
    
    export const definitions = {
      TestReport: {
        description:
          "The result of one test run: status, counts, per-file results and failures.",
        props: z.object({
          run: dyn(z.number()),
          status: dyn(z.enum(["passed", "failed", "error"])),
          headline: dyn(z.string()),
          // ...
          files: dyn(z.array(FileResult)),
          failures: dyn(z.array(FailedTest)),
          // ...
        }),
      },
    } satisfies CatalogDefinitions;

`createCatalog` joins the definitions and a renderer that maps the props onto the app's own `TestReport` React component, under the same catalog id the agent uses. This is the `catalog` the provider registered in the first step:

src/a2ui/catalog.tsx

Copy Text
    
    
    "use client";
    
    import { createCatalog } from "@copilotkit/a2ui-renderer";
    import type { CatalogRenderers } from "@copilotkit/a2ui-renderer";
    import { definitions } from "./definitions";
    // ...
    import { TestReport, list, num, str } from "./test-report";
    
    /** Must match CATALOG_ID in agent/src/repo_doctor/a2ui.py. */
    export const CATALOG_ID = "https://repo-doctor.dev/a2ui/catalog/v1";
    
    const renderers: CatalogRenderers<Definitions> = {
      TestReport: ({ props }) => {
        const status = str(props.status);
        return (
          <TestReport
            run={num(props.run)}
            status={status === "passed" || status === "error" ? status : "failed"}
            headline={str(props.headline)}
            // ...
            files={list<FileResultData>(props.files)}
            failures={list<FailedTestData>(props.failures)}
            summary={str(props.summary)}
          />
        );
      },
    };
    
    export const catalog = createCatalog(definitions, renderers, {
      catalogId: CATALOG_ID,
      includeBasicCatalog: false,
    });

`includeBasicCatalog: false` leaves out A2UI's basic components, so `TestReport` is the only component this catalog can draw. Each test run has its own surface, so every run stays in the chat, from the first red one to the final green one:

![Two test results cards in the chat: Test run 1 is red, marked Failing, with 3 of 3 tests failing on collection errors listed by file; Test run 5 is green, marked Passing, reading 'All 554 tests pass' with a full green bar and the per-file results.](https://docs.copilotkit.ai/images/cookbook/antigravity-test-results.webp)

### Build the side panelCopy Anchor Link

Every tool wrote its part of the story into shared state. This is its shape on the web side:

src/lib/agent-state.ts

Copy Text
    
    
    const AgentState = z.object({
      repo: Repo.optional().catch(undefined),
      install: Install.optional().catch(undefined),
      testRuns: z.array(TestRun).catch([]),
      // ...
      checks: z.array(Check).catch([]),
      approvals: z.array(Approval).catch([]),
      push: Push.optional().catch(undefined),
    });

Each field comes from one place:

  * `clone_repo` writes `repo`, and `install_dependencies` writes `install`.
  * `testRuns` gets a row from each `run_tests`, and `checks` one from each `run_check`
  * `approvals` gets each of your decisions
  * `git_push` writes `push`.



[`useAgent`](https://docs.copilotkit.ai/reference/hooks/useAgent) gives the browser that state. One provider reads it once and shares it with the cards and the panel:

src/lib/use-workspace.tsx

Copy Text
    
    
    export function WorkspaceProvider({ children }: { children: ReactNode }) {
      const { agent } = useAgent({ agentId: AGENT_ID });
      const state = useMemo(() => parseAgentState(agent.state), [agent.state]);
      // ...
    }

The state comes over the network, so `parseAgentState` checks it with zod first. The panel in [`workspace-panel.tsx`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/src/components/shell/workspace-panel.tsx) then reads plain fields like `state.checks` and `state.approvals`.

Because the approvals live in shared state, they come back when you reopen a conversation. **Download report** at the bottom builds a Markdown report in the browser from the same state and messages.

### Try it on genai-processorsCopy Anchor Link

Start both servers: `pnpm dev` for the web app, and `uv run python -m repo_doctor.server` in `agent/`. (In the finished example, `pnpm dev` starts both.) Open <http://localhost:3000>, type your name in the navbar, and ask:

Copy Text
    
    
    Why is CI failing on google-gemini/genai-processors?

Here is what happens, step by step:

  1. The agent clones the repository and reads its CI. The workflow "Python package" fails at test collection.
  2. It asks to install the project with the same extras CI installs. Approve it.
  3. The first test results card is red.
  4. It asks to run a short check that reproduces the failure. Approve it, and the check fails.
  5. It asks to edit `pyproject.toml` and `genai_processors/mcp.py`. Approve it, and the diff card shows both changes.
  6. It reinstalls and runs the same check, which now passes. The final test results card is green: all 554 tests pass.
  7. It asks to push the fix branch. Approve it, and the chat ends with a short summary. **Download report** in the side panel saves the whole story.



The model decides the order, so a run can take a slightly different path. Deny any step to see the agent stop and ask how you want to continue.

### Watch the conversation in the CopilotKit InspectorCopy Anchor Link

Click the CopilotKit logo in the corner of your app to open the [CopilotKit Inspector](https://docs.copilotkit.ai/inspector). The `enableInspector` prop on the provider turns it on in development, so you can watch everything that passes between your app and the agent.

Go to **AG-UI Events**. One run looks like this:

  * `RUN_STARTED` opens the run.
  * Each tool call streams in as `TOOL_CALL_START`, `TOOL_CALL_ARGS` and `TOOL_CALL_END`, and its result comes back as `TOOL_CALL_RESULT`.
  * When `run_tests` returns, an `ACTIVITY_SNAPSHOT` of type `a2ui-surface` carries the test results card.
  * The agent's reply streams as `TEXT_MESSAGE_START`, `TEXT_MESSAGE_CONTENT` and `TEXT_MESSAGE_END`.
  * A `STATE_SNAPSHOT` carries the shared state the side panel reads.
  * `RUN_FINISHED` closes the run.

![The CopilotKit Inspector's AG-UI Events pane for the repo-doctor agent, listing RUN_STARTED, TOOL_CALL_START, TOOL_CALL_ARGS, TOOL_CALL_END and TOOL_CALL_RESULT for a git_push call, the TEXT_MESSAGE events of the agent's reply, a STATE_SNAPSHOT and RUN_FINISHED.](https://docs.copilotkit.ai/images/cookbook/antigravity-inspector.webp)

The **Agent** tab shows the current shared state, including every approval, and the messages so far with each tool call and its arguments.

![The CopilotKit Inspector's Agent view for repo-doctor: 200 events, 127 messages, 43 tool calls and 0 errors, the current shared state with its approvals list, and the conversation's messages starting with the clone_repo tool call.](https://docs.copilotkit.ai/images/cookbook/antigravity-inspector-agent.webp)

If a card never shows up, start here. You'll see whether the agent called the tool at all, and what came back.

## What the full example addsCopy Anchor Link

The steps above cover the core of the app. The example also has these, each in its own file:

  * **A folder per conversation.** `ThreadScopedAntigravityAgent` gives each conversation its own workspace and tools, and cleans everything up when you delete the conversation ([`agent.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/agent.py)).
  * **Saved conversations.** After a clone, a push and every run, the repository, the pushed branches and the harness's conversation are saved to Cloud Storage, and restored after a restart ([`snapshot.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/snapshot.py)).
  * **An install guard.** Package installs through `run_command` are rejected before they run, so every install goes through `install_dependencies`, and PyTorch always installs as CPU wheels ([`guards.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/guards.py)).
  * **Disk limits.** A conversation's Python venv is deleted when its session closes ([`venvs.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/venvs.py)). The agent's own uv cache is pruned at startup and cleared when it grows past a limit ([`uvcache.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/uvcache.py)).
  * **More than Python.** The install and test commands are worked out from the repository's own files for Python, Node, Go and Rust projects. A project whose toolchain is not installed is reported as unsupported instead of failing halfway; the Cloud Run image includes Python and Node (npm, pnpm and Yarn) ([`project.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/project.py)).
  * **Local-only pushes and a clean environment.** API keys and GitHub tokens are removed from the environment that shell commands and the cloned code inherit, and any push to a GitHub URL is sent to a host that does not exist ([`safety.py`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/agent/src/repo_doctor/safety.py)).
  * **The downloadable report.** A Markdown summary of the conversation, built in the browser from the messages and shared state, with no model call ([`report.ts`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor/src/lib/report.ts)).



## CopilotKit Intelligence: save conversations and see Product AnalyticsCopy Anchor Link

[CopilotKit Intelligence](https://docs.copilotkit.ai/intelligence/quickstart) saves every conversation under the person who started it, and turns the runs into Product Analytics.

Let your coding agent handle setup

You can ask your coding agent to use the [CopilotKit CLI](https://docs.copilotkit.ai/cli) to connect a CopilotKit Intelligence project to this app. It runs `npx copilotkit@latest login` and `npx copilotkit@latest project select --create repo-doctor --env-name .env`, which writes `CPK_INTELLIGENCE_API_KEY` to `.env`. Restart `pnpm dev` and a conversation list appears on the left.

These are the runtime lines left out earlier. With a key, the runtime connects CopilotKit Intelligence. Without one, runs stay in memory:

src/app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    const runtime = new CopilotRuntime({
      // ...
      ...(env.CPK_INTELLIGENCE_API_KEY
        ? {
            // Threads (AG-UI Streams) and Product Analytics.
            intelligence: new CopilotKitIntelligence({
              apiKey: env.CPK_INTELLIGENCE_API_KEY,
              ...(env.INTELLIGENCE_API_URL
                ? { apiUrl: env.INTELLIGENCE_API_URL }
                : {}),
              ...(env.INTELLIGENCE_GATEWAY_WS_URL
                ? { wsUrl: env.INTELLIGENCE_GATEWAY_WS_URL }
                : {}),
            }),
            // Off: the runtime would name each new thread by running this agent a
            // second time (a new thread id, so a second Antigravity session,
            // workspace and Gemini turn). The thread list names threads from their
            // first message instead (src/components/shell/thread-list.tsx).
            generateThreadNames: false,
            // The person who typed their name in the navbar (a cookie), so threads
            // and Product Analytics are per person. Not authentication: replace it
            // with your own server-verified session before going public.
            identifyUser: (request: Request) =>
              userFromCookieHeader(request.headers.get("cookie")) ?? {
                id: env.DEMO_USER_ID,
                name: "Demo user",
              },
          }
        : { runner: new InMemoryAgentRunner() }),
    });

### ThreadsCopy Anchor Link

Every conversation is saved as a thread under the person who started it:

  * The name you type in the navbar becomes the user id, and `identifyUser` passes it with every run.
  * The conversation list on the left comes from [`useThreads`](https://docs.copilotkit.ai/reference/hooks/useThreads). You can archive or delete a conversation from it.
  * Use the same name on another device to pick up where you left off, with the cards, test results and approvals.



See [AG-UI Streams](https://docs.copilotkit.ai/AG-UI-Streams) for how they work.

In the CopilotKit Intelligence dashboard, open **Threads** to see every event of every run. A run that stopped for an approval ends with an `interrupt` outcome that holds the exact command waiting for an answer.

![The Threads page in the CopilotKit Intelligence dashboard for the repo-doctor project, showing the conversation 'Why is CI failing on google-gemini/genai-processors?' as a list of run events. The expanded Run finished event has an interrupt outcome with the reason tool_approval and the install_dependencies command waiting for approval.](https://docs.copilotkit.ai/images/cookbook/antigravity-threads.webp)

The name is not a login: anyone who types it sees those conversations. Before real users get the link, replace `identifyUser` with the user from your own session.

### Product AnalyticsCopy Anchor Link

[Product Analytics](https://docs.copilotkit.ai/intelligence/analytics) reads the same runs, with nothing extra to set up:

  * **Activity** shows how many people used the agent and which tools it calls most.
  * **Reliability** shows the error rate over time and the share of runs that finished without an error.

![The Product Analytics Activity tab: tiles for runtime events and active users, an event volume chart, active users per day, and the tool usage share across 900 tool calls.](https://docs.copilotkit.ai/images/cookbook/antigravity-analytics-activity.webp)![The Product Analytics Reliability tab for the repo-doctor project: the error rate over time, error events, tool calls, and the share of clean runs.](https://docs.copilotkit.ai/images/cookbook/antigravity-analytics-reliability.webp)

Active users are counted by the user id your app passes, so give each person a stable id.

## Deploy to Google CloudCopy Anchor Link

To run the app as a private Cloud Run service, follow [Deploy to Google Cloud](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor#deploy-to-google-cloud) in the example README.

## Where to go nextCopy Anchor Link

  * **Add a tool.** Write another function in `tools.py` and a matching `useRenderTool` component. The AG-UI wiring stays the same.
  * **Push to your own fork.** The example keeps pushes local on purpose, so pushing to a real repository needs a small code change.
  * **Use your own repositories.** Swap the start-screen cards in `src/lib/example-repos.ts`.
  * **Read more.** [Human-in-the-loop](https://docs.copilotkit.ai/human-in-the-loop) covers approvals and interrupts, and [A2UI](https://docs.copilotkit.ai/generative-ui/a2ui) covers agent-described UI.
  * **Use a ready-made app.** [OpenBot](https://github.com/CopilotKit/OpenBot/tree/main/agent-antigravity) ships an Antigravity Bot on the same adapter.



## Get the codeCopy Anchor Link

The finished example is in the CopilotKit repo at [`examples/showcases/antigravity-repo-doctor`](https://github.com/CopilotKit/CopilotKit/tree/main/examples/showcases/antigravity-repo-doctor). It includes the Python agent, the Next.js app, a Dockerfile for Cloud Run, and an end-to-end test with a scripted model.

How is this guide?

GoodBad

[Previous PageManufact](https://docs.copilotkit.ai/cookbook/manufact)
