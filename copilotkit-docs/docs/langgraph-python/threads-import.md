---
url: https://docs.copilotkit.ai/langgraph-python/threads-import/
title: Add AG-UI Streams to LangGraph Threads
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:31.271046+00:00
---

# Add AG-UI Streams to LangGraph Threads

> Source: https://docs.copilotkit.ai/langgraph-python/threads-import/

LangChain (Python)/AG-UI Streams

# Add AG-UI Streams to LangGraph Threads

Add Intelligence’s AG-UI streams to your existing agent conversations, with optional historical import for supported stores.

Copy MarkdownOpen

## Add Intelligence to your existing appCopy Anchor Link

Give users reconnection, catch-up, and delivery across devices around your LangChain agent. Follow the [Intelligence quickstart](https://docs.copilotkit.ai/langgraph-python/intelligence/quickstart) to connect your existing CopilotKit app and Runtime, then verify that a new conversation is saved. This enables AG-UI streams for runs through CopilotKit; no historical import is required.

Keep your LangChain agent and its durable storage connected so you can continue the same conversations after importing them. See [how streams work with framework storage](https://docs.copilotkit.ai/langgraph-python/intelligence/threads-explained#how-threads-work-with-framework-storage).

## Include earlier conversations (optional)Copy Anchor Link

To let users reopen conversations recorded before Intelligence was connected, use the importer below to copy supported historical content. Importing does not enable live delivery or establish ongoing database replication, and it cannot recover history the source no longer exposes.

The LangGraph importer reads saved conversations from LangGraph Server / LangSmith deployments (Python or TypeScript) and Python FastAPI apps with durable persistence. It brings over saved messages, rich tool results, attachments, and agent state where available. Some interactive content, such as MCP app views, may not have been saved in the original history.

The following prerequisites and commands apply only to that historical import. Use Threads Drawer or [Headless Threads](https://docs.copilotkit.ai/langgraph-python/headless-threads) to open imported and new conversations through the same UI.

## PrerequisitesCopy Anchor Link

  * An existing CopilotKit app with Intelligence connected.
  * Saved LangGraph conversations in a persistent store. In-memory conversations cannot be imported after the process exits.
  * For **LangSmith** , your LangGraph Server / LangSmith deployment URL and API key.
  * For **FastAPI** , access to your Python app's compiled graph and its durable checkpointer (the storage that saves conversation state).



## Confirm the target projectCopy Anchor Link

Choose the Intelligence project that will receive the history. Its app-api URL and project-scoped runtime key select the destination. You will export those values before importing.

For a CLI-created app, you can select a cloud-hosted project:

Terminal

Copy Text
    
    
    npx copilotkit@latest project select

The command updates the project selected for the current directory and writes its project-scoped runtime key to the app's generated `.env`.

## Configure the sourceCopy Anchor Link

Choose the same setup you use in the [LangChain quickstart](https://docs.copilotkit.ai/langgraph-python/quickstart): **LangSmith** for Python or TypeScript agents using LangGraph Server, or **FastAPI** for a Python agent running in your own FastAPI app.

LangSmithFastAPI

Set the LangGraph deployment URL and API key in your shell. The importer reads source credentials from framework-native environment variables, not raw CLI flags.

Terminal

Copy Text
    
    
    export LANGGRAPH_API_URL="https://your-langgraph-deployment"
    export LANGGRAPH_API_KEY="..."

`LANGSMITH_API_KEY` or `LANGCHAIN_API_KEY` can be used instead when that is how your deployment authenticates. If your LangSmith Deployment (formerly LangGraph Platform) workspace requires a tenant header, set `LANGGRAPH_TENANT_ID` or `LANGSMITH_TENANT_ID`.

The examples below assume each thread has a top-level `user_id` field in its LangGraph metadata. Its value must match the application user ID returned by your runtime's `identifyUser`. Use `--user-source metadata.user_id` to read that field. If every source thread belongs to one user, use `--user-source literal:user-123` with that user's actual ID.

Each selected thread should belong to one graph. Threads spanning multiple graph IDs are skipped.

## Run a dry runCopy Anchor Link

Start with a preview. This reads the source, discovers graph IDs, counts conversations, reports skips, and estimates upload size without writing to CopilotKit Intelligence. It does not need a CopilotKit Intelligence URL or API key.

LangSmithFastAPI

Terminal

Copy Text
    
    
    npx copilotkit@latest import --source langgraph --user-source metadata.user_id --dry-run

## Map graph IDs to CopilotKit agent IDsCopy Anchor Link

Map each source graph ID to the `agentId` your live CopilotKit runtime uses. For LangSmith, use the discovered `graph_id`. For FastAPI, use the `graph_id` you supplied when exporting.

agent-map.json

Copy Text
    
    
    {
      "support": "support"
    }

This example maps the LangGraph graph `support` to the runtime agent `support`. Replace both values with your app's IDs. Use the same runtime agent ID for import and later runs.

## Prepare the CopilotKit Intelligence destinationCopy Anchor Link

A real import needs the destination app-api URL and project-scoped runtime key. A CLI-created starter writes them to `.env`, but the importer reads the current process environment and does not load `.env` or `.copilotkit/project.json` automatically.

Copy the generated values into your shell before importing:

Terminal

Copy Text
    
    
    export INTELLIGENCE_API_URL="https://..."
    export CPK_INTELLIGENCE_API_KEY="cpk-..."

You can also pass the destination directly with `--api-url` and `--api-key` instead.

## Import the conversationsCopy Anchor Link

Run the import after the dry run and agent mapping look right. Import earlier history before the first connected run for those threads. If live recording or another import already reserved the native thread ID, the importer reports `IMPORT_NATIVE_ID_CONFLICT`. It does not overwrite that record.

LangSmithFastAPI

Terminal

Copy Text
    
    
    npx copilotkit@latest import \
      --source langgraph \
      --agent-map ./agent-map.json \
      --user-source metadata.user_id

Use `--user-source` to tell the importer where to find the end-user ID for each thread. If all selected threads belong to one user, you can instead use `--user-source literal:user-123`.

For self-hosted CopilotKit Intelligence, add `--api-url "$INTELLIGENCE_API_URL"` and `--api-key "$CPK_INTELLIGENCE_API_KEY"` to the command. Add `--yes` to skip the confirmation prompt.

## Verify the imported conversationsCopy Anchor Link

Sign in as the application user whose ID you imported. Open the conversation from the Threads Drawer and make sure that its earlier messages appear. Send a message and make sure that LangGraph updates the same native thread. Intelligence records this new interaction alongside the imported history.

## Re-run or replaceCopy Anchor Link

Already-imported conversations are skipped by default.

Use `--replace` to refresh them; running or continued conversations are left unchanged. Add the flag to the same import command above, keeping its source, agent map, and user selection.

## Continue using LangGraph persistenceCopy Anchor Link

Importing copies supported history; it does not establish ongoing database replication. Intelligence rename, archive, and delete operations affect only Intelligence records, leaving the native LangGraph thread records unchanged.

Your app sends future conversations through CopilotKit to CopilotKit Intelligence. Keep the original LangChain agent and its durable storage connected. To continue a conversation, open it from the Threads Drawer. Supported pending approvals and requests for input continue too.

  * **Threads Drawer:** already included in CLI-created starters. Use the [Threads Drawer guide](https://docs.copilotkit.ai/langgraph-python/prebuilt-components/copilot-threads-drawer) to customize its ready-made thread UI.
  * **Headless Threads:** use the [Headless Threads guide](https://docs.copilotkit.ai/langgraph-python/headless-threads) only when you need a custom UI. Select a thread with `useThreads`, store its `thread.id`, and pass that value to your chat component as `threadId`.



If your backend maps CopilotKit thread IDs to LangGraph thread IDs, keep that mapping stable so a resumed CopilotKit thread reaches the expected LangGraph thread. LangSmith Deployment thread IDs must be UUIDs, so persist a mapping rather than reusing the CopilotKit `threadId` when necessary.

Open an imported conversation and send a follow-up to continue it.

For automatic recording without historical import, follow the [existing LangGraph conversation example](https://docs.copilotkit.ai/langgraph-python/threads-lifecycle#example-keep-an-existing-langgraph-conversation).

How is this guide?

GoodBad

[Previous PageWebMCP](https://docs.copilotkit.ai/langgraph-python/webmcp)[Next PageReadables](https://docs.copilotkit.ai/langgraph-python/agent-app-context)
