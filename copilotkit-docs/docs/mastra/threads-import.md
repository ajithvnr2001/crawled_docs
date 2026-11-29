---
url: https://docs.copilotkit.ai/mastra/threads-import/
title: Add AG-UI Streams to Mastra Conversations
method: scrapling+scrapegraph
fetched_at: 2026-11-29T11:46:08.764406+00:00
---

# Add AG-UI Streams to Mastra Conversations

> Source: https://docs.copilotkit.ai/mastra/threads-import/

Mastra/AG-UI Streams

# Add AG-UI Streams to Mastra Conversations

Add Intelligence’s AG-UI streams to your existing agent conversations, with optional historical import for supported stores.

Copy MarkdownOpen

## Add Intelligence to your existing appCopy Anchor Link

Give users reconnection, catch-up, and delivery across devices around your Mastra agent. Follow the [Intelligence quickstart](https://docs.copilotkit.ai/mastra/intelligence/quickstart) to connect your existing CopilotKit app and Runtime, then verify that a new conversation is saved. This enables AG-UI streams for runs through CopilotKit; no historical import is required.

Keep your Mastra agent and its durable storage connected so you can continue the same conversations after importing them. See [how streams work with framework storage](https://docs.copilotkit.ai/mastra/intelligence/threads-explained#how-threads-work-with-framework-storage).

## Include earlier conversations (optional)Copy Anchor Link

To let users reopen conversations recorded before Intelligence was connected, use the importer below to copy supported historical content. Importing does not enable live delivery or establish ongoing database replication, and it cannot recover history the source no longer exposes.

The Mastra importer reads saved conversations from a local LibSQL database or a Mastra server. It brings over saved messages, rich tool results, attachments, and agent state where available. Some interactive content, such as MCP app views, may not have been saved in the original history.

The following prerequisites and commands apply only to that historical import. Use Threads Drawer or [Headless Threads](https://docs.copilotkit.ai/mastra/headless-threads) to open imported and new conversations through the same UI.

## PrerequisitesCopy Anchor Link

  * A CopilotKit app with CopilotKit Intelligence enabled.
  * Saved Mastra conversations in a persistent store. In-memory conversations cannot be imported.
  * Access to the Mastra database file or server and the agent and resource IDs for the conversations you want to import.



## Confirm the target projectCopy Anchor Link

Choose the Intelligence project that will receive the history. Its app-api URL and project-scoped runtime key select the destination. You will export those values before importing.

For a CLI-created app, you can select a cloud-hosted project:

Terminal

Copy Text
    
    
    npx copilotkit@latest project select

The command updates the project selected for the current directory and writes its project-scoped runtime key to the app's generated `.env`.

## Configure the sourceCopy Anchor Link

Set the agent and resource whose conversations you want to import:

Terminal

Copy Text
    
    
    export MASTRA_IMPORT_SOURCE_ID="my-mastra-app"
    export MASTRA_IMPORT_AGENT_ID="support"
    export MASTRA_IMPORT_RESOURCE_ID="customer-123"
    export MASTRA_IMPORT_END_USER_ID="user-123"

Use your native Mastra agent ID and the resource ID that owns those conversations. Set `MASTRA_IMPORT_END_USER_ID` to the same application user ID your Runtime returns from `identifyUser`, so that user can find the imported conversations. Repeat the import with the appropriate values for each resource and user.

`MASTRA_IMPORT_SOURCE_ID` is a name you choose for this Mastra store. Keep it the same when you import again, including when switching between database and server access.

Choose how to read the saved conversations:

DatabaseServer

Terminal

Copy Text
    
    
    export MASTRA_IMPORT_BACKEND="database"
    export MASTRA_IMPORT_MEMORY_URL="file:/absolute/path/mastra.db"

Local database import supports file-backed LibSQL and requires Node.js 22.13 or later. If your workflow snapshots use a separate database file, also set `MASTRA_IMPORT_WORKFLOW_URL` to that file's URL.

Working memory defaults to resource scope. If your agent uses thread-scoped working memory, set `MASTRA_IMPORT_WORKING_MEMORY_SCOPE="thread"`.

Run the import while these conversations are idle.

## Run a dry runCopy Anchor Link

Preview the import before writing anything.

Terminal

Copy Text
    
    
    npx copilotkit@latest import --source mastra --dry-run

The dry run counts conversations, reports conversations that cannot be imported, and estimates upload size. It does not need a CopilotKit Intelligence URL or API key.

## Map Mastra agents to CopilotKit agent IDsCopy Anchor Link

Map the Mastra agent ID you set in `MASTRA_IMPORT_AGENT_ID` to the `agentId` your live CopilotKit runtime uses.

agent-map.json

Copy Text
    
    
    {
      "support": "support-agent"
    }

Using the same `agentId` as live traffic keeps imported history and future conversations grouped together.

## Prepare the CopilotKit Intelligence destinationCopy Anchor Link

A real import needs the destination app-api URL and project-scoped runtime key. A CLI-created starter writes them to `.env`, but the importer reads the current process environment and does not load `.env` or `.copilotkit/project.json` automatically.

Copy the generated values into your shell before importing:

Terminal

Copy Text
    
    
    export INTELLIGENCE_API_URL="https://..."
    export CPK_INTELLIGENCE_API_KEY="cpk-..."

You can also pass the destination directly with `--api-url` and `--api-key` instead.

## Import the conversationsCopy Anchor Link

Run the import after the dry run and agent map look right.

Terminal

Copy Text
    
    
    npx copilotkit@latest import \
      --source mastra \
      --agent-map ./agent-map.json

For self-hosted CopilotKit Intelligence, pass the target connection explicitly:

Terminal

Copy Text
    
    
    npx copilotkit@latest import \
      --source mastra \
      --api-url "$INTELLIGENCE_API_URL" \
      --api-key "$CPK_INTELLIGENCE_API_KEY" \
      --agent-map ./agent-map.json \
      --yes

Conversations without an end-user ID are omitted by default. Set `MASTRA_IMPORT_END_USER_ID` before importing.

## Verify the imported conversationsCopy Anchor Link

Open the Threads Drawer, select an imported Mastra conversation, and confirm that its history appears in the chat.

## Re-run or replaceCopy Anchor Link

Already-imported conversations are skipped by default.

Use `--replace` to refresh them; running or continued conversations are left unchanged:

Terminal

Copy Text
    
    
    npx copilotkit@latest import \
      --source mastra \
      --agent-map ./agent-map.json \
      --replace

## Continue using Mastra persistenceCopy Anchor Link

Importing copies supported history; it does not establish ongoing database replication. Intelligence rename, archive, and delete operations affect only Intelligence records, leaving the native Mastra records unchanged.

Your app sends future conversations through CopilotKit to CopilotKit Intelligence. Keep the original Mastra agent and its durable storage connected. To continue a conversation, open it from the Threads Drawer. Supported pending approvals and requests for input continue too.

  * **Threads Drawer:** already included in CLI-created starters. Use the [Threads Drawer guide](https://docs.copilotkit.ai/mastra/prebuilt-components/copilot-threads-drawer) to customize its ready-made thread UI.
  * **Headless Threads:** use the [Headless Threads guide](https://docs.copilotkit.ai/mastra/headless-threads) only when you need a custom UI. Select a thread with `useThreads`, store its `thread.id`, and pass that value to your chat component as `threadId`.



Open an imported conversation and send a follow-up to continue it.

How is this guide?

GoodBad

[Previous PageWebMCP](https://docs.copilotkit.ai/mastra/webmcp)[Next PageBackground Tasks](https://docs.copilotkit.ai/mastra/background-tasks)
