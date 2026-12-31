---
url: https://developers.cloudflare.com/agents/agent-class/queue-tasks/
title: Queue tasks \u00b7 Cloudflare Agents docs
method: scrapling+scrapegraph
fetched_at: 2026-12-31T09:04:43.983695+00:00
---

# Queue tasks · Cloudflare Agents docs

> Source: https://developers.cloudflare.com/agents/agent-class/queue-tasks/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Agents](https://developers.cloudflare.com/agents/)
  3. /[Agent class](https://developers.cloudflare.com/agents/agent-class/)
  4. /Queue tasks



# Queue tasks

Last updated Dec 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewOverviewQueueItem typeCore methods queue() dequeue() dequeueAll() dequeueAllByCallback() getQueue() getQueues()How queue processing worksQueue callback methodsUse cases Background processing Batch operationsError handlingBest practicesIntegration with other featuresLimitationsQueue vs ScheduleNext steps

The Agents SDK provides a built-in queue system that allows you to schedule tasks for asynchronous execution. This is useful for background processing, delayed operations, and managing workloads that do not need immediate execution.

## Overview

The queue system is built into the base `Agent` class. Tasks are stored in the [Lifecycle job queue](https://developers.cloudflare.com/agents/runtime/lifecycle/job-queue/) in SQLite and processed automatically in FIFO (First In, First Out) order.

## `QueueItem` type
    
    
    type QueueItem<T> = {
    	id: string; // Unique identifier for the queued task
    	payload: T; // Data to pass to the callback function
    	callback: keyof Agent; // Name of the method to call
    	created_at: number; // Timestamp when the task was created
    	retry?: RetryOptions; // Retry options for this task
    };

## Core methods

### `queue()`

Adds a task to the queue for future execution.
    
    
    async queue<T>(
      callback: keyof this,
      payload: T,
      options?: { retry?: RetryOptions }
    ): Promise<string>

**Parameters:**

  * `callback` \- The name of the method to call when processing the task
  * `payload` \- Data to pass to the callback method
  * `options` \- Optional configuration: 
    * `retry` \- Retry options for the callback execution. If the callback throws, it is retried with exponential backoff. Refer to [Retries](https://developers.cloudflare.com/agents/agent-class/retries/) for details on `RetryOptions`



**Returns:** The unique ID of the queued task

**Example:**
    
    
    class MyAgent extends Agent {
    	async processEmail(data) {
    		// Process the email
    		console.log(`Processing email: ${data.subject}`);
    	}
    
    	async onMessage(message) {
    		// Queue an email processing task
    		const taskId = await this.queue("processEmail", {
    			email: "user@example.com",
    			subject: "Welcome!",
    		});
    
    		console.log(`Queued task with ID: ${taskId}`);
    	}
    }
    
    
    class MyAgent extends Agent {
    	async processEmail(data: { email: string; subject: string }) {
    		// Process the email
    		console.log(`Processing email: ${data.subject}`);
    	}
    
    	async onMessage(message: string) {
    		// Queue an email processing task
    		const taskId = await this.queue("processEmail", {
    			email: "user@example.com",
    			subject: "Welcome!",
    		});
    
    		console.log(`Queued task with ID: ${taskId}`);
    	}
    }

### `dequeue()`

Removes a specific task from the queue by ID. This method is asynchronous and waits for Lifecycle readiness before cancelling the job. `await` the call when subsequent code depends on removal completing.
    
    
    async dequeue(id: string): Promise<boolean>

**Parameters:**

  * `id` \- The ID of the task to remove



**Returns:** A `Promise` that resolves to `true` if a pending task was removed, or `false` if no task matched `id`

**Example:**
    
    
    // Remove a specific task
    const removed = await agent.dequeue("abc123def");
    if (!removed) {
    	console.log("Task was not found in the queue");
    }
    
    
    // Remove a specific task
    const removed = await agent.dequeue("abc123def");
    if (!removed) {
    	console.log("Task was not found in the queue");
    }

### `dequeueAll()`

Removes all pending tasks from the queue. This method is asynchronous; `await` the call when subsequent code depends on the queue being cleared.
    
    
    async dequeueAll(): Promise<number>

**Returns:** A `Promise` that resolves to the number of pending tasks removed (`0` if the queue was empty)

**Example:**
    
    
    // Clear the entire queue
    const removedCount = await agent.dequeueAll();
    console.log(`Removed ${removedCount} queued tasks`);
    
    
    // Clear the entire queue
    const removedCount = await agent.dequeueAll();
    console.log(`Removed ${removedCount} queued tasks`);

### `dequeueAllByCallback()`

Removes all pending tasks that match a specific callback method. This method is asynchronous; `await` the call when subsequent code depends on removal completing.
    
    
    async dequeueAllByCallback(callback: string): Promise<number>

**Parameters:**

  * `callback` \- Name of the callback method



**Returns:** A `Promise` that resolves to the number of matching pending tasks removed (`0` if no pending tasks matched)

**Example:**
    
    
    // Remove all email processing tasks
    const removedCount = await agent.dequeueAllByCallback("processEmail");
    console.log(`Removed ${removedCount} email tasks`);
    
    
    // Remove all email processing tasks
    const removedCount = await agent.dequeueAllByCallback("processEmail");
    console.log(`Removed ${removedCount} email tasks`);

### `getQueue()`

Retrieves a specific queued task by ID. This method is asynchronous.
    
    
    async getQueue<T>(id: string): Promise<QueueItem<T> | undefined>

**Parameters:**

  * `id` \- The ID of the task to retrieve



**Returns:** A `Promise` that resolves to the `QueueItem` with parsed payload, or `undefined` if not found

The payload is automatically parsed from JSON before being returned. Always `await` the call before checking for absence — testing an unawaited `Promise` in `if (task)` always evaluates to truthy, even when no task exists.

**Example:**
    
    
    const task = await agent.getQueue("abc123def");
    if (task) {
    	console.log(`Task callback: ${task.callback}`);
    	console.log(`Task payload:`, task.payload);
    }
    
    
    const task = await agent.getQueue("abc123def");
    if (task) {
    	console.log(`Task callback: ${task.callback}`);
    	console.log(`Task payload:`, task.payload);
    }

### `getQueues()`

Retrieves all queued tasks that match a specific key-value pair in their payload. This method is asynchronous.
    
    
    async getQueues<T>(key: string, value: string): Promise<QueueItem<T>[]>

**Parameters:**

  * `key` \- The key to filter by in the payload
  * `value` \- The value to match



**Returns:** A `Promise` that resolves to an array of matching `QueueItem` objects

This method fetches all queue items and filters them in memory by parsing each payload and checking if the specified key matches the value.

**Example:**
    
    
    // Find all tasks for a specific user
    const userTasks = await agent.getQueues("userId", "12345");
    
    
    // Find all tasks for a specific user
    const userTasks = await agent.getQueues("userId", "12345");

## How queue processing works

  1. **Validation** : When calling `queue()`, the method validates that the callback exists as a function on the agent.
  2. **Automatic processing** : After queuing, the system automatically attempts to flush the queue.
  3. **FIFO order** : Tasks are processed in the order they were created (`created_at` timestamp).
  4. **Agent instance context** : Each queued callback runs in the Agent instance's context (`this` and [`getCurrentAgent()`](https://developers.cloudflare.com/agents/runtime/lifecycle/get-current-agent/) expose the `agent` instance), but it does not retain the originating `request`, `connection`, or `email` (those fields are `undefined`). Pass any serializable identifiers or job inputs you need in the task `payload` or store them in durable state.
  5. **Automatic dequeue** : Successfully executed tasks are automatically removed from the queue.
  6. **Error handling** : If a callback method does not exist at execution time, an error is logged and the task is skipped.
  7. **Persistence** : Tasks are stored in the [Lifecycle job queue](https://developers.cloudflare.com/agents/runtime/lifecycle/job-queue/) in SQLite and survive agent restarts. Use the SDK queue methods to inspect or clean up tasks rather than querying internal tables directly.



## Queue callback methods

When defining callback methods for queued tasks, they must follow this signature:
    
    
    async callbackMethod(payload: unknown, queueItem: QueueItem): Promise<void>

**Example:**
    
    
    class MyAgent extends Agent {
    	async sendNotification(payload, queueItem) {
    		console.log(`Processing task ${queueItem.id}`);
    		console.log(
    			`Sending notification to user ${payload.userId}: ${payload.message}`,
    		);
    
    		// Your notification logic here
    		await this.notificationService.send(payload.userId, payload.message);
    	}
    
    	async onUserSignup(userData) {
    		// Queue a welcome notification
    		await this.queue("sendNotification", {
    			userId: userData.id,
    			message: "Welcome to our platform!",
    		});
    	}
    }
    
    
    class MyAgent extends Agent {
    	async sendNotification(
    		payload: { userId: string; message: string },
    		queueItem: QueueItem<{ userId: string; message: string }>,
    	) {
    		console.log(`Processing task ${queueItem.id}`);
    		console.log(
    			`Sending notification to user ${payload.userId}: ${payload.message}`,
    		);
    
    		// Your notification logic here
    		await this.notificationService.send(payload.userId, payload.message);
    	}
    
    	async onUserSignup(userData: any) {
    		// Queue a welcome notification
    		await this.queue("sendNotification", {
    			userId: userData.id,
    			message: "Welcome to our platform!",
    		});
    	}
    }

## Use cases

### Background processing
    
    
    class DataProcessor extends Agent {
    	async processLargeDataset(data) {
    		const results = await this.heavyComputation(data.datasetId);
    		await this.notifyUser(data.userId, results);
    	}
    
    	async onDataUpload(uploadData) {
    		// Queue the processing instead of doing it synchronously
    		await this.queue("processLargeDataset", {
    			datasetId: uploadData.id,
    			userId: uploadData.userId,
    		});
    
    		return { message: "Data upload received, processing started" };
    	}
    }
    
    
    class DataProcessor extends Agent {
    	async processLargeDataset(data: { datasetId: string; userId: string }) {
    		const results = await this.heavyComputation(data.datasetId);
    		await this.notifyUser(data.userId, results);
    	}
    
    	async onDataUpload(uploadData: any) {
    		// Queue the processing instead of doing it synchronously
    		await this.queue("processLargeDataset", {
    			datasetId: uploadData.id,
    			userId: uploadData.userId,
    		});
    
    		return { message: "Data upload received, processing started" };
    	}
    }

### Batch operations
    
    
    class BatchProcessor extends Agent {
    	async processBatch(data) {
    		for (const item of data.items) {
    			await this.processItem(item);
    		}
    		console.log(`Completed batch ${data.batchId}`);
    	}
    
    	async onLargeRequest(items) {
    		// Split large requests into smaller batches
    		const batchSize = 10;
    		for (let i = 0; i < items.length; i += batchSize) {
    			const batch = items.slice(i, i + batchSize);
    			await this.queue("processBatch", {
    				items: batch,
    				batchId: `batch-${i / batchSize + 1}`,
    			});
    		}
    	}
    }
    
    
    class BatchProcessor extends Agent {
    	async processBatch(data: { items: any[]; batchId: string }) {
    		for (const item of data.items) {
    			await this.processItem(item);
    		}
    		console.log(`Completed batch ${data.batchId}`);
    	}
    
    	async onLargeRequest(items: any[]) {
    		// Split large requests into smaller batches
    		const batchSize = 10;
    		for (let i = 0; i < items.length; i += batchSize) {
    			const batch = items.slice(i, i + batchSize);
    			await this.queue("processBatch", {
    				items: batch,
    				batchId: `batch-${i / batchSize + 1}`,
    			});
    		}
    	}
    }

## Error handling

Use the built-in `retry` option instead of manual re-queue logic. When a callback throws, the task is automatically retried with exponential backoff:
    
    
    class RobustAgent extends Agent {
    	async reliableTask(payload, queueItem) {
    		console.log(`Processing task ${queueItem.id}`);
    		const response = await fetch(payload.url);
    		if (!response.ok) {
    			throw new Error(`Request failed: ${response.status}`);
    		}
    	}
    
    	async onMessage(connection, message) {
    		await this.queue(
    			"reliableTask",
    			{ url: "https://api.example.com/data" },
    			{
    				retry: {
    					maxAttempts: 5,
    					baseDelayMs: 500,
    					maxDelayMs: 10_000,
    				},
    			},
    		);
    	}
    }
    
    
    class RobustAgent extends Agent {
    	async reliableTask(payload: { url: string }, queueItem: QueueItem) {
    		console.log(`Processing task ${queueItem.id}`);
    		const response = await fetch(payload.url);
    		if (!response.ok) {
    			throw new Error(`Request failed: ${response.status}`);
    		}
    	}
    
    	async onMessage(connection: Connection, message: WSMessage) {
    		await this.queue(
    			"reliableTask",
    			{ url: "https://api.example.com/data" },
    			{
    				retry: {
    					maxAttempts: 5,
    					baseDelayMs: 500,
    					maxDelayMs: 10_000,
    				},
    			},
    		);
    	}
    }

If no `retry` option is provided, the class-level defaults from `static options.retry` are used (3 attempts, 100ms base delay, 3s max delay). Refer to [Retries](https://developers.cloudflare.com/agents/agent-class/retries/) for full details.

## Best practices

  1. **Keep payloads small** : Payloads are JSON-serialized and stored in the database.
  2. **Idempotent operations** : Design callback methods to be safe to retry.
  3. **Error handling** : Include proper error handling in callback methods.
  4. **Monitoring** : Use logging to track queue processing.
  5. **Cleanup** : Regularly clean up completed or failed tasks if needed.



## Integration with other features

The queue system works with other Agent SDK features:

  * **State management** : Access agent state within queued callbacks.
  * **Scheduling** : Combine with [`schedule()`](https://developers.cloudflare.com/agents/agent-class/schedule-tasks/) for time-based queue processing.
  * **Context** : Queued callbacks run with access to the Agent instance (`this` and `getCurrentAgent().agent`), not the originating `request`, `connection`, or `email`. Include needed serializable identifiers or inputs in the task `payload` or store them in durable state.
  * **Database** : Uses the same database as other agent data.



## Limitations

  * Tasks are processed sequentially, not in parallel.
  * No priority system (FIFO only).
  * Queue processing happens during agent execution, not as separate background jobs.



## Queue vs Schedule

Use **queue** when you want tasks to execute as soon as possible in order. Use [**schedule**](https://developers.cloudflare.com/agents/agent-class/schedule-tasks/) when you need tasks to run at specific times or on a recurring basis. Both are backed by the shared [Lifecycle job queue](https://developers.cloudflare.com/agents/runtime/lifecycle/job-queue/) in SQLite (legacy `cf_agents_queues` and `cf_agents_schedules` tables are migrated automatically). Use the SDK queue and schedule APIs for inspection and cleanup instead of querying private internal tables.

Feature | Queue | Schedule  
---|---|---  
Execution timing | Immediate (FIFO) | Specific time, delay, interval, or cron  
Use case | Background processing | Delayed or recurring tasks  
Storage | Shared [Lifecycle job queue](https://developers.cloudflare.com/agents/runtime/lifecycle/job-queue/) | Shared [Lifecycle job queue](https://developers.cloudflare.com/agents/runtime/lifecycle/job-queue/)  
  
## Next steps

### [Agents API](https://developers.cloudflare.com/agents/agent-class/)

Complete API reference for the Agents SDK.

### [Schedule tasks](https://developers.cloudflare.com/agents/agent-class/schedule-tasks/)

Time-based execution with cron and delays.

### [Run Workflows](https://developers.cloudflare.com/agents/agent-class/run-workflows/)

Durable multi-step background processing.

[PreviousSchedule tasks](https://developers.cloudflare.com/agents/agent-class/schedule-tasks/)[NextDurable execution with fibers](https://developers.cloudflare.com/agents/agent-class/durable-execution/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agents/agent-class/queue-tasks.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
