---
url: https://docs.copilotkit.ai/llamaindex/generative-ui/a2ui/fixed-schema/
title: Fixed Schema A2UI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:04.301278+00:00
---

# Fixed Schema A2UI

> Source: https://docs.copilotkit.ai/llamaindex/generative-ui/a2ui/fixed-schema/

Declarative/[A2UI](https://docs.copilotkit.ai/llamaindex/generative-ui/a2ui)

# Fixed Schema A2UI

Pre-defined A2UI schema with dynamic data. The fastest approach, with no LLM schema generation needed.

Copy MarkdownOpen

Declarative Generative UI (A2UI — Fixed Schema)

DemoCode

[](https://showcase-llamaindex-production.up.railway.app/demos/a2ui-fixed-schema "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/llamaindex/src/app/demos/a2ui-fixed-schema "View the code on GitHub")

Waking up the demo

Use a fixed schema when your agent always shows the same kind of card, such as a flight or an order. You design the layout once (by hand, or with the [A2UI Composer](https://a2ui-composer.ag-ui.com/)) and keep it on the agent side. The agent tool supplies only the _data_ , so the card appears as soon as the tool returns.

How the schema is _delivered_ to the runtime is the only thing that varies between integrations:

  * **Schema-loading** (including Strands TypeScript), the schema is saved as a `.json` file next to the agent and loaded once at startup.
  * **Schema-inline** (spring-ai, ms-agent-dotnet), the schema is declared inline as a typed literal in source. The host language doesn't ship a `load_schema` JSON loader, so the structure is compiled in directly.
  * **LLM-driven** (Mastra and Strands Python), the agent runs a secondary LLM call to produce the operations container per-request. The catalog is still fixed; the schema is generated on demand.



The examples on this page use a flight card. Use your own components and tool.

## How it worksCopy Anchor Link

  1. The schema is made available to the agent, either loaded from a JSON file at startup, declared inline, or generated per-request, depending on the integration.
  2. The agent's `display_flight` tool receives data from the primary LLM (origin / destination / airline / price).
  3. The tool returns an operations container with `createSurface` \+ `updateComponents` \+ `updateDataModel` operations.
  4. The A2UI middleware intercepts the tool result and the frontend renders the surface using the matching 5-component client catalog (Title, Airport, Arrow, AirlineBadge, PriceTag, plus the built-ins).



## Compositional schemasCopy Anchor Link

The example below ships a flight card assembled compositionally from small sub-components rather than one monolithic `FlightCard`:

Copy Text
    
    
    Card
     └─ Column
         ├─ Title        ("Flight Details")
         ├─ Row          (Airport → Arrow → Airport)
         ├─ Row          (AirlineBadge · PriceTag)
         └─ Button       (Book)

That tree lives backend-side, as a JSON file, an inline literal, or a per-request LLM output, depending on the integration. Components without data bindings (like `Title` or `Arrow`) carry their value inline; components bound to the LLM's data (like `Airport`) reference fields via JSON Pointer paths such as `{ "path": "/origin" }`. The binder resolves each path before your renderer runs. Your renderer gets the value, not the path. To declare a bound prop, see Declare the component definitions.

## The 5-component custom catalogCopy Anchor Link

The frontend catalog declares just the domain-specific primitives (Title, Airport, Arrow, AirlineBadge, PriceTag) and merges in CopilotKit's basic catalog (Card, Column, Row, Text, Button, …) via `includeBasicCatalog: true`.

### Install the renderer packageCopy Anchor Link

The catalog, definitions and renderers below all import from `@copilotkit/a2ui-renderer`. It ships separately from `@copilotkit/react-core`, and the definitions use `zod` for prop schemas:

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install @copilotkit/a2ui-renderer zod

### Declare the component definitionsCopy Anchor Link

Declare every prop that the schema binds to data as `DynString` (a string or a `{ path }` object). With a plain `z.string()`, the binder does not resolve the prop, and the raw `{ path }` object reaches your renderer.

Plain `z.string()` on a bound prop crashes the render

Because the unresolved object reaches the renderer, the first thing that renders it as text throws React's [error #31](https://react.dev/errors/31): `Objects are not valid as a React child (found: object with keys {path})`. Nothing in that message points at the schema, so it reads as a renderer bug rather than a missing union. If you hit it, check the prop's declared type first.

Props that are never bound (`Arrow`, or a `variant` enum) are fine as plain types. This applies only to props the schema binds.

`@copilotkit/a2ui-renderer` also exports `DynamicStringSchema`, `DynamicNumberSchema`, and `DynamicBooleanSchema`. Use them in place of a hand-written union:

Copy Text
    
    
    import { DynamicStringSchema } from "@copilotkit/a2ui-renderer";

definitions.ts

Copy Text
    
    
    import { z } from "zod";
    import type { CatalogDefinitions } from "@copilotkit/a2ui-renderer";
    
    /**
     * Dynamic string: literal OR a data-model path binding. The GenericBinder
     * resolves path bindings to the actual value at render time.
     */
    const DynString = z.union([z.string(), z.object({ path: z.string() })]);
    
    export const definitions = {
      /**
       * Card override: gives the outer flight-card container a ShadCN look
       * (rounded-xl, neutral-200 border, soft shadow). The basic catalog's
       * Card uses inline styles; overriding here lets the demo's renderer
       * adopt the demo's Tailwind aesthetic without touching the schema JSON.
       */
      Card: {
        description: "A container card with a single child.",
        props: z.object({
          child: z.string(),
        }),
      },
      Title: {
        description: "A prominent heading for the flight card.",
        props: z.object({
          text: DynString,
        }),
      },
      Airport: {
        description: "A 3-letter airport code, displayed large.",
        props: z.object({
          code: DynString,
        }),
      },
      Arrow: {
        description: "A right-pointing arrow used between airports.",
        props: z.object({}),
      },
      AirlineBadge: {
        description: "A pill-styled airline name tag.",
        props: z.object({
          name: DynString,
        }),
      },
      PriceTag: {
        description: "A stylized price display (e.g. '$289').",
        props: z.object({
          amount: DynString,
        }),
      },
      /**
       * Button override: swaps in an ActionButton renderer that tracks
       * its own `done` state so clicking "Book flight" visually updates to
       * a "Booked ✓" confirmation. The basic catalog's Button is stateless,
       * so without this override the click fires the action but the button
       * looks unchanged. Mirrors the pattern in beautiful-chat
       * (src/app/demos/beautiful-chat/declarative-generative-ui/renderers.tsx).
       */
      Button: {
        description:
          "An interactive button with an action event. Use 'child' with a Text component ID for the label. After click, the button shows a confirmation state.",
        props: z.object({
          child: z
            .string()
            .describe(
              "The ID of the child component (e.g. a Text component for the label).",
            ),
          variant: z.enum(["primary", "secondary", "ghost"]).optional(),
          // Union with { event } so GenericBinder resolves this as ACTION → callable () => void.
          action: z
            .union([
              z.object({
                event: z.object({
                  name: z.string(),
                  context: z.record(z.any()).optional(),
                }),
              }),
              z.null(),
            ])
            .optional(),
        }),
      },
    } satisfies CatalogDefinitions;

### Implement the React renderersCopy Anchor Link

TypeScript enforces that the renderer map's keys and prop shapes match the definitions exactly, so refactors stay safe. The demo renderers use the demo's own `Card`, `Badge`, `Button`, and `Separator` components. They also call an `s()` helper, `(v) => (typeof v === "string" ? v : "")`, that narrows a value to a string. Use your own components in their place:

renderers.tsx

Copy Text
    
    
    export const renderers: CatalogRenderers<Definitions> = {
      /**
       * Card override: ShadCN-style outer container. The basic catalog's Card
       * uses inline styles; overriding here keeps the demo's tailwind aesthetic.
       * The flight schema renders Card > Column > [Title, Row, …]; the inner
       * Column adds the vertical spacing.
       */
      Card: ({ props, children }) => (
        <Card className="w-full max-w-md p-5" data-testid="a2ui-fixed-card">
          {props.child ? children(props.child) : null}
        </Card>
      ),
      Title: ({ props }) => (
        <div className="flex items-center justify-between">
          <div className="space-y-1">
            <p className="text-[11px] font-medium uppercase tracking-[0.14em] text-neutral-500 dark:text-muted-foreground">
              Itinerary
            </p>
            <h3 className="text-base font-semibold leading-none tracking-tight text-neutral-900 dark:text-foreground">
              {s(props.text)}
            </h3>
          </div>
          <Badge variant="outline" className="font-mono">
            1-stop · economy
          </Badge>
        </div>
      ),
      Airport: ({ props }) => (
        <div className="flex flex-col items-center">
          <span className="font-mono text-2xl font-semibold tracking-wider text-neutral-900 dark:text-foreground">
            {s(props.code)}
          </span>
        </div>
      ),
      Arrow: () => (
        <div className="flex flex-1 items-center px-3">
          <Separator className="flex-1 bg-neutral-200 dark:bg-border" />
          <svg
            width="16"
            height="16"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            strokeWidth="2"
            strokeLinecap="round"
            strokeLinejoin="round"
            className="mx-1 text-neutral-400 dark:text-muted-foreground"
            aria-hidden
          >
            <line x1="5" y1="12" x2="19" y2="12" />
            <polyline points="12 5 19 12 12 19" />
          </svg>
          <Separator className="flex-1 bg-neutral-200 dark:bg-border" />
        </div>
      ),
      AirlineBadge: ({ props }) => (
        <Badge variant="secondary" className="uppercase tracking-[0.08em]">
          {s(props.name)}
        </Badge>
      ),
      PriceTag: ({ props }) => (
        <div className="flex items-baseline gap-1">
          <span className="text-[11px] font-medium uppercase tracking-[0.14em] text-neutral-500 dark:text-muted-foreground">
            Total
          </span>
          <span className="font-mono text-base font-semibold text-neutral-900 dark:text-foreground">
            {s(props.amount)}
          </span>
        </div>
      ),
      /**
       * Button override: this is a pure-presentation demo, so the button just
       * renders its label. The schema declares an `action` for visual fidelity,
       * but the click handler is inert until the Python SDK exposes
       * `action_handlers=` on `a2ui.render` (see `src/agents/a2ui_fixed.py`).
       */
      Button: ({ props, children }) => (
        <UIButton className="w-full">
          {props.child ? children(props.child) : null}
        </UIButton>
      ),
    };

### Wire the catalogCopy Anchor Link

`createCatalog(..., { includeBasicCatalog: true })` merges the custom renderers with CopilotKit's built-ins so the schema can reference `Card`, `Column`, `Row`, `Button` alongside the domain primitives:

catalog.ts

Copy Text
    
    
    import { createCatalog } from "@copilotkit/a2ui-renderer";
    
    import { definitions } from "./definitions";
    import { renderers } from "./renderers";
    
    export const CATALOG_ID = "copilotkit://flight-fixed-catalog";
    
    export const catalog = createCatalog(definitions, renderers, {
      catalogId: CATALOG_ID,
      includeBasicCatalog: true,
    });

### Load the schema JSON at startupCopy Anchor Link

Save the component tree as `a2ui_schemas/flight_schema.json` next to the agent. Each `{ "path": ... }` value binds a prop to the data model:

a2ui_schemas/flight_schema.json

Copy Text
    
    
    [
      { "id": "root", "component": "Card", "child": "content" },
      {
        "id": "content",
        "component": "Column",
        "children": ["title", "route", "meta", "bookButton"]
      },
      { "id": "title", "component": "Title", "text": "Flight Details" },
      {
        "id": "route",
        "component": "Row",
        "justify": "spaceBetween",
        "align": "center",
        "children": ["from", "arrow", "to"]
      },
      { "id": "from", "component": "Airport", "code": { "path": "/origin" } },
      { "id": "arrow", "component": "Arrow" },
      { "id": "to", "component": "Airport", "code": { "path": "/destination" } },
      {
        "id": "meta",
        "component": "Row",
        "justify": "spaceBetween",
        "align": "center",
        "children": ["airline", "price"]
      },
      { "id": "airline", "component": "AirlineBadge", "name": { "path": "/airline" } },
      { "id": "price", "component": "PriceTag", "amount": { "path": "/price" } },
      {
        "id": "bookButton",
        "component": "Button",
        "variant": "primary",
        "child": "bookButtonLabel",
        "action": {
          "event": {
            "name": "book_flight",
            "context": {
              "origin": { "path": "/origin" },
              "destination": { "path": "/destination" },
              "airline": { "path": "/airline" },
              "price": { "path": "/price" }
            }
          }
        }
      },
      { "id": "bookButtonLabel", "component": "Text", "text": "Book flight" }
    ]

The integration parses the pre-authored JSON schema once at startup. The agent then reuses that component tree for every tool call:

a2ui_fixed.py

Copy Text
    
    
    import json
    import os
    import uuid
    from pathlib import Path
    from typing import Annotated, Awaitable, Callable, List, Optional, Union
    
    from ag_ui.core import RunAgentInput
    from fastapi import APIRouter
    from fastapi.responses import StreamingResponse
    from llama_index.core.llms import ChatMessage
    from llama_index.core.workflow import Context, Workflow, step
    from llama_index.core.workflow.events import StopEvent
    from agents._openai_models import OpenAI
    from llama_index.protocols.ag_ui.agent import (
        AGUIChatWorkflow,
        LoopEvent,
        ToolCallResultEvent,
    )
    from llama_index.protocols.ag_ui.events import (
        RunErrorWorkflowEvent,
        RunFinishedWorkflowEvent,
        RunStartedWorkflowEvent,
        ToolCallArgsWorkflowEvent,
        ToolCallEndWorkflowEvent,
        ToolCallStartWorkflowEvent,
    )
    from llama_index.protocols.ag_ui.router import AG_UI_EVENTS
    from llama_index.protocols.ag_ui.utils import timestamp, workflow_event_to_sse
    
    
    CATALOG_ID = "copilotkit://flight-fixed-catalog"
    SURFACE_ID = "flight-fixed-schema"
    
    # The render-tool name `@ag-ui/a2ui-middleware` watches (when
    # `injectA2UITool: true`) and mounts the surface from. We synthesise a STREAMED
    # tool-CALL by this name on the outbound stream.
    RENDER_A2UI_TOOL_NAME = "render_a2ui"
    
    # Allow-list the router streams against. The streamed `render_a2ui` tool-CALL
    # events (TOOL_CALL_START / TOOL_CALL_ARGS / TOOL_CALL_END) are already part of
    # the upstream `AG_UI_EVENTS` tuple, so no extension is required.
    _A2UI_AG_UI_EVENTS = AG_UI_EVENTS
    
    _SCHEMAS_DIR = Path(__file__).parent / "a2ui_schemas"
    
    
    # Schemas are JSON so they can be authored and reviewed independently of the
    # Python code. `_load_schema` is just a thin `json.load` wrapper.
    def _load_schema(path: Path) -> list[dict]:
        with path.open("r", encoding="utf-8") as fh:
            return json.load(fh)
    
    
    FLIGHT_SCHEMA = _load_schema(_SCHEMAS_DIR / "flight_schema.json")

### Return render operations from the toolCopy Anchor Link

The agent tool returns an A2UI operations container. The A2UI middleware detects it in the tool result and forwards it to the frontend renderer. The LLM only supplies the four data fields (`origin`, `destination`, `airline`, `price`); the pre-authored schema defines the component tree:

a2ui_fixed.py

Copy Text
    
    
    import json
    import os
    import uuid
    from pathlib import Path
    from typing import Annotated, Awaitable, Callable, List, Optional, Union
    
    from ag_ui.core import RunAgentInput
    from fastapi import APIRouter
    from fastapi.responses import StreamingResponse
    from llama_index.core.llms import ChatMessage
    from llama_index.core.workflow import Context, Workflow, step
    from llama_index.core.workflow.events import StopEvent
    from agents._openai_models import OpenAI
    from llama_index.protocols.ag_ui.agent import (
        AGUIChatWorkflow,
        LoopEvent,
        ToolCallResultEvent,
    )
    from llama_index.protocols.ag_ui.events import (
        RunErrorWorkflowEvent,
        RunFinishedWorkflowEvent,
        RunStartedWorkflowEvent,
        ToolCallArgsWorkflowEvent,
        ToolCallEndWorkflowEvent,
        ToolCallStartWorkflowEvent,
    )
    from llama_index.protocols.ag_ui.router import AG_UI_EVENTS
    from llama_index.protocols.ag_ui.utils import timestamp, workflow_event_to_sse
    
    
    CATALOG_ID = "copilotkit://flight-fixed-catalog"
    SURFACE_ID = "flight-fixed-schema"
    
    # The render-tool name `@ag-ui/a2ui-middleware` watches (when
    # `injectA2UITool: true`) and mounts the surface from. We synthesise a STREAMED
    # tool-CALL by this name on the outbound stream.
    RENDER_A2UI_TOOL_NAME = "render_a2ui"
    
    # Allow-list the router streams against. The streamed `render_a2ui` tool-CALL
    # events (TOOL_CALL_START / TOOL_CALL_ARGS / TOOL_CALL_END) are already part of
    # the upstream `AG_UI_EVENTS` tuple, so no extension is required.
    _A2UI_AG_UI_EVENTS = AG_UI_EVENTS
    
    _SCHEMAS_DIR = Path(__file__).parent / "a2ui_schemas"
    
    
    # Schemas are JSON so they can be authored and reviewed independently of the
    # Python code. `_load_schema` is just a thin `json.load` wrapper.
    def _load_schema(path: Path) -> list[dict]:
        with path.open("r", encoding="utf-8") as fh:
            return json.load(fh)
    
    
    FLIGHT_SCHEMA = _load_schema(_SCHEMAS_DIR / "flight_schema.json")
    
    
    def _emit_render_a2ui_tool_call(ctx: Context, args: dict) -> None:
        """Write a STREAMED ``render_a2ui`` tool-CALL to the AG-UI stream.
    
        Emits ``TOOL_CALL_START`` (toolCallName=``render_a2ui``), the args JSON as
        one or more ``TOOL_CALL_ARGS`` deltas (the middleware parses ``components``
        and ``data`` out of the accumulated args), then ``TOOL_CALL_END``. This is
        the exact event sequence ``@ag-ui/a2ui-middleware`` watches to mount the
        surface.
        """
        tool_call_id = f"render_a2ui-{uuid.uuid4().hex}"
        payload = json.dumps(args)
    
        ctx.write_event_to_stream(
            ToolCallStartWorkflowEvent(
                tool_call_id=tool_call_id,
                tool_call_name=RENDER_A2UI_TOOL_NAME,
            )
        )
        # Chunk the args so the middleware exercises its streaming-args accumulator
        # (it parses `components` / `data` from the concatenated deltas).
        chunk_size = 256
        for start in range(0, len(payload), chunk_size):
            ctx.write_event_to_stream(
                ToolCallArgsWorkflowEvent(
                    tool_call_id=tool_call_id,
                    delta=payload[start : start + chunk_size],
                )
            )
        ctx.write_event_to_stream(ToolCallEndWorkflowEvent(tool_call_id=tool_call_id))
    
    
    class _A2UIRenderToolCallWorkflow(AGUIChatWorkflow):
        """Upstream workflow that RE-EMITS each backend `display_flight` result as a
        STREAMED ``render_a2ui`` tool-CALL so ``@ag-ui/a2ui-middleware`` mounts the
        surface.
    
        Only ``aggregate_tool_calls`` is overridden. The override re-applies
        ``@step`` (a plain override drops the method from llama-index's step
        registry) and reproduces the upstream body byte-for-byte — preserving the
        ``MESSAGES_SNAPSHOT`` history update and the loop/stop control flow — with a
        single addition: it parses each backend tool result (the fixed-schema
        ``render_a2ui`` args carrying ``components``) and streams a discrete
        ``render_a2ui`` tool-CALL. This mirrors how google-adk drives the middleware
        without altering any other adapter behaviour.
        """
    
        @step
        async def aggregate_tool_calls(
            self, ctx: Context, ev: ToolCallResultEvent
        ) -> Optional[Union[StopEvent, LoopEvent]]:
            num_tool_calls = await ctx.store.get("num_tool_calls")
            tool_call_results: Optional[List[ToolCallResultEvent]] = ctx.collect_events(
                ev, [ToolCallResultEvent] * num_tool_calls
            )
            if tool_call_results is None:
                # Not all sibling tool results have arrived yet.
                return None
    
            frontend_tool_calls = [
                r for r in tool_call_results if r.tool_name in self.frontend_tools
            ]
            backend_tool_calls = [
                r for r in tool_call_results if r.tool_name in self.backend_tools
            ]
    
            # ADDITION: for every backend `display_flight` result, RE-EMIT the
            # fixed-schema component args as a STREAMED `render_a2ui` tool-CALL. The
            # middleware mounts the surface from this streamed call (it does NOT
            # inspect tool results or MESSAGES_SNAPSHOT). Frontend-tool results are
            # resolved on the client and must NOT be re-emitted here.
            for result in backend_tool_calls:
                try:
                    render_args = json.loads(result.tool_output.content)
                except (TypeError, ValueError):
                    render_args = None
                if isinstance(render_args, dict) and render_args.get("components"):
                    _emit_render_a2ui_tool_call(ctx, render_args)
    
            # --- upstream aggregate_tool_calls body (unchanged) ---
            new_tool_messages = [
                ChatMessage(
                    role="tool",
                    content=r.tool_output.content,
                    additional_kwargs={"tool_call_id": r.tool_call_id},
                )
                for r in backend_tool_calls
            ]
    
            chat_history = await ctx.store.get("chat_history")
            if new_tool_messages:
                chat_history.extend(new_tool_messages)
                self._snapshot_messages(ctx, [*chat_history])
                await ctx.store.set("chat_history", chat_history)
    
            if len(frontend_tool_calls) > 0:
                return StopEvent()
    
            return LoopEvent(messages=chat_history)
    
    
    def _make_a2ui_router(
        workflow_factory: Callable[[], Awaitable[Workflow]],
    ) -> APIRouter:
        """SSE router mirroring upstream ``AGUIWorkflowRouter``.
    
        Upstream ``AGUIWorkflowRouter.run`` filters ``handler.stream_events()``
        against a fixed ``AG_UI_EVENTS`` tuple; this shim is functionally identical
        (it filters against ``_A2UI_AG_UI_EVENTS``, which equals ``AG_UI_EVENTS``).
        The streamed ``render_a2ui`` tool-CALL events the workflow emits
        (TOOL_CALL_START / TOOL_CALL_ARGS / TOOL_CALL_END) are already in that
        allow-list, so they pass through unmodified.
        """
        router = APIRouter()
    
        async def run(input: RunAgentInput):
            workflow = await workflow_factory()
            handler = workflow.run(input_data=input)
    
            async def stream_response():
                try:
                    yield workflow_event_to_sse(
                        RunStartedWorkflowEvent(
                            timestamp=timestamp(),
                            thread_id=input.thread_id,
                            run_id=input.run_id,
                        )
                    )
                    async for stream_ev in handler.stream_events():
                        if isinstance(stream_ev, _A2UI_AG_UI_EVENTS):
                            yield workflow_event_to_sse(stream_ev)
                    _ = await handler
                    yield workflow_event_to_sse(
                        RunFinishedWorkflowEvent(
                            timestamp=timestamp(),
                            thread_id=input.thread_id,
                            run_id=input.run_id,
                        )
                    )
                except Exception as exc:  # noqa: BLE001 — mirror upstream error path
                    yield workflow_event_to_sse(
                        RunErrorWorkflowEvent(
                            timestamp=timestamp(),
                            message=str(exc),
                            code=str(type(exc)),
                        )
                    )
                    await handler.cancel_run()
                    raise
    
            return StreamingResponse(stream_response(), media_type="text/event-stream")
    
        router.add_api_route("/run", run, methods=["POST"])
        return router
    
    
    async def display_flight(
        origin: Annotated[str, "Origin airport code (e.g. 'SFO')."],
        destination: Annotated[str, "Destination airport code (e.g. 'JFK')."],
        airline: Annotated[str, "Airline name."],
        price: Annotated[str, "Price string (e.g. '$289')."],
    ) -> str:
        """Show a flight card for the given trip.
    
        Returns the fixed-schema ``render_a2ui`` args (surfaceId, catalogId, the
        pre-authored flight ``components``, and the runtime trip ``data``) as JSON.
        The workflow override (`_A2UIRenderToolCallWorkflow.aggregate_tool_calls`)
        parses this result and RE-EMITS it as a streamed ``render_a2ui`` tool-CALL
        that the A2UI middleware watches and mounts the surface from. The frontend
        catalog resolves the component names to the local React components.
        """
        args = {
            "surfaceId": SURFACE_ID,
            "catalogId": CATALOG_ID,
            "components": FLIGHT_SCHEMA,
            "data": {
                "origin": origin,
                "destination": destination,
                "airline": airline,
                "price": price,
            },
        }
        return json.dumps(args)

Nothing about A2UI depends on how the agent itself is built. The operations container is just the tool's return value, so the tool drops into whatever agent you already have.

### Pass the catalog to the providerCopy Anchor Link

Passing a catalog on the provider is enough to enable A2UI:

app/page.tsx

Copy Text
    
    
    import { catalog } from "./a2ui/catalog";
    
    <CopilotKit runtimeUrl="/api/copilotkit" a2ui={{ catalog }}>
      {children}
    </CopilotKit>

### Turn off tool injection on the runtimeCopy Anchor Link

Your agent owns the tool in the fixed-schema approach. A catalog auto-injects the A2UI tool by default, so set `injectA2UITool: false` on the runtime. Then your agent's own tool is the only one in play. The middleware still finds the operations that the tool returns and renders the surface, with no subagent involved:

app/api/copilotkit/route.ts

Copy Text
    
    
    const runtime = new CopilotRuntime({
      agents: { "a2ui-fixed-schema": agent },
      a2ui: { injectA2UITool: false, agents: ["a2ui-fixed-schema"] },
    });

### Ask about a flightCopy Anchor Link

Send `Find me a flight from SFO to JFK on United for $289` in the chat. The flight card renders in the chat with the two airports, the airline, and the price.

## Why compositional beats monolithicCopy Anchor Link

A single big `FlightCard` component would be faster to write but would lock the design in place. Assembling the card from Card / Column / Row / Title / Airport / Arrow / AirlineBadge / PriceTag gives you:

  * **Reusable primitives** the same `Airport` renderer works in search results, booking confirmations, and future seat maps.
  * **Schema-level design iteration** re-arranging rows or swapping a badge requires only a JSON edit; the renderer code is untouched.
  * **A2UI Composer compatibility** hand-written and Composer-built schemas share the same primitive vocabulary.



## Action handlers (reference)Copy Anchor Link

The flight card's **Book flight** button declares its action in the schema:

Copy Text
    
    
    {
      "id": "bookButton",
      "component": "Button",
      "variant": "primary",
      "child": "bookButtonLabel",
      "action": {
        "event": {
          "name": "book_flight",
          "context": {
            "origin": { "path": "/origin" },
            "destination": { "path": "/destination" },
            "airline": { "path": "/airline" },
            "price": { "path": "/price" }
          }
        }
      }
    }

When the user clicks the button, CopilotKit sends the action to the agent in a new run. To handle the click in the browser instead, pass `onAction` to `createA2UIMessageRenderer`. See [Action Handlers](https://docs.copilotkit.ai/llamaindex/generative-ui/a2ui/advanced#action-handlers).

## When should I use fixed schemas?Copy Anchor Link

  * The surface is well-known: flight cards, product tiles, order summaries, dashboards.
  * You want deterministic, designer-controlled UI. No LLM schema drift.
  * You want the fastest possible first paint; no secondary LLM call.



If the UI must adapt per prompt, reach for **[dynamic schemas](https://docs.copilotkit.ai/dynamic-schema)** instead.

How is this guide?

GoodBad

[Previous PageDynamic Schema A2UI](https://docs.copilotkit.ai/llamaindex/generative-ui/a2ui/dynamic-schema)[Next PageJSON Render](https://docs.copilotkit.ai/llamaindex/generative-ui/json-render)
