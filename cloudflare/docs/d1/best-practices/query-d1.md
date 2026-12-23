---
url: https://developers.cloudflare.com/d1/best-practices/query-d1/
title: Query a database \u00b7 Cloudflare D1 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:51.722315+00:00
---

# Query a database · Cloudflare D1 docs

> Source: https://developers.cloudflare.com/d1/best-practices/query-d1/

  1. [Home](https://developers.cloudflare.com/)
  2. /[D1](https://developers.cloudflare.com/d1/)
  3. /Best practices
  4. /Query a database



# Query a database

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUse SQL to query D1 Use foreign key relationships Query JSONQuery D1 with Workers Binding APIQuery D1 with REST APIQuery D1 with CLI commandsConditional atomic updates (UPDATE ... WHERE ... RETURNING)

D1 is compatible with most SQLite's SQL convention since it leverages SQLite's query engine. You can use SQL commands to query D1.

There are a number of ways you can interact with a D1 database:

  1. Using [D1 Workers Binding API](https://developers.cloudflare.com/d1/worker-api/) in your code.
  2. Using [D1 REST API ↗︎](https://developers.cloudflare.com/api/d1/methods/create).
  3. Using [D1 CLI commands](https://developers.cloudflare.com/d1/cli-commands/) (`cf` or Wrangler).



## Use SQL to query D1

D1 understands SQLite semantics, which allows you to query a database using SQL statements via the Workers Binding API, REST API, or CLI commands (`cf` or Wrangler). For more information on supported SQL statements, refer to [D1 SQL API](https://developers.cloudflare.com/d1/sql-api/sql-statements/).

### Use foreign key relationships

When using SQL with D1, you may wish to define and enforce foreign key constraints across tables in a database. Foreign key constraints allow you to enforce relationships across tables, or prevent you from deleting rows that reference rows in other tables. An example of a foreign key relationship is shown below.
    
    
    CREATE TABLE users (
        user_id INTEGER PRIMARY KEY,
        email_address TEXT,
        name TEXT,
        metadata TEXT
    )
    
    CREATE TABLE orders (
        order_id INTEGER PRIMARY KEY,
        status INTEGER,
        item_desc TEXT,
        shipped_date INTEGER,
        user_who_ordered INTEGER,
        FOREIGN KEY(user_who_ordered) REFERENCES users(user_id)
    )

Refer to [Define foreign keys](https://developers.cloudflare.com/d1/sql-api/foreign-keys/) for more information.

### Query JSON

D1 allows you to query and parse JSON data stored within a database. For example, you can extract a value inside a JSON object.

Given the following JSON object (`type:blob`) in a column named `sensor_reading`, you can extract values from it directly.
    
    
    {
        "measurement": {
            "temp_f": "77.4",
            "aqi": [21, 42, 58],
            "o3": [18, 500],
            "wind_mph": "13",
            "location": "US-NY"
        }
    }
    
    
    -- Extract the temperature value
    SELECT json_extract(sensor_reading, '$.measurement.temp_f')-- returns "77.4" as TEXT

Refer to [Query JSON](https://developers.cloudflare.com/d1/sql-api/query-json/) to learn more about querying JSON objects.

## Query D1 with Workers Binding API

Workers Binding API primarily interacts with the data plane, and allows you to query your D1 database from your Worker.

This requires you to:

  1. Bind your D1 database to your Worker.
  2. Prepare a statement.
  3. Run the statement.

index.jsjs
    
    
    export default {
        async fetch(request, env) {
            const {pathname} = new URL(request.url);
            const companyName1 = `Bs Beverages`;
            const companyName2 = `Around the Horn`;
            const stmt = env.DB.prepare(`SELECT * FROM Customers WHERE CompanyName = ?`);
    
            if (pathname === `/RUN`) {
                const returnValue = await stmt.bind(companyName1).run();
                return Response.json(returnValue);
            }
    
            return new Response(
                `Welcome to the D1 API Playground!
    						\nChange the URL to test the various methods inside your index.js file.`,
            );
        },
    };

Refer to [Workers Binding API](https://developers.cloudflare.com/d1/worker-api/) for more information.

## Query D1 with REST API

REST API primarily interacts with the control plane, and allows you to create/manage your D1 database.
    
    
    curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID/query \
        -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
        -H 'Content-Type: application/json' \
        -d '{"sql":"SELECT * FROM myTable WHERE field = ? OR field = ?;"}'

200 response
    
    
    {
      "errors": [],
      "messages": [],
      "success": true,
      "result": [
        {
          "meta": {
            "changed_db": true,
            "changes": 0,
            "duration": 0,
            "last_row_id": 0,
            "rows_read": 0,
            "rows_written": 0,
            "served_by_colo": "LHR",
            "served_by_primary": true,
            "served_by_region": "EEUR",
            "size_after": 0,
            "timings": {
              "sql_duration_ms": 0
            }
          },
          "results": [
            {}
          ],
          "success": true
        }
      ]
    }

Show all 28 linesShow less

Refer to [D1 REST API ↗︎](https://developers.cloudflare.com/api/d1/methods/query) for D1 REST API documentation.

## Query D1 with CLI commands

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

You can use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) to query a D1 database by its UUID (returned by `cf d1 list`):
    
    
    cf d1 query <DATABASE_ID> --sql "SELECT * FROM Customers"

`cf d1 query` targets your remote Cloudflare database by default. To query a local development database instead, use `cf d1 raw` with `--local`:
    
    
    cf d1 raw <DATABASE_ID> --sql "SELECT * FROM Customers" --local

Wrangler

You can use Wrangler commands to query a D1 database. Note that Wrangler commands use REST APIs to perform their operations.
    
    
    npx wrangler d1 execute prod-d1-tutorial --command="SELECT * FROM Customers"
    
    
    🌀 Mapping SQL input into an array of statements
    🌀 Executing on local database production-db-backend (<DATABASE_ID>) from .wrangler/state/v3/d1:
    ┌────────────┬─────────────────────┬───────────────────┐
    │ CustomerId │ CompanyName         │ ContactName       │
    ├────────────┼─────────────────────┼───────────────────┤
    │ 1          │ Alfreds Futterkiste │ Maria Anders      │
    ├────────────┼─────────────────────┼───────────────────┤
    │ 4          │ Around the Horn     │ Thomas Hardy      │
    ├────────────┼─────────────────────┼───────────────────┤
    │ 11         │ Bs Beverages        │ Victoria Ashworth │
    ├────────────┼─────────────────────┼───────────────────┤
    │ 13         │ Bs Beverages        │ Random Name       │
    └────────────┴─────────────────────┴───────────────────┘

## Conditional atomic updates (`UPDATE ... WHERE ... RETURNING`)

Because D1 does not support interactive `BEGIN`/`COMMIT` transactions, running a `SELECT` to check a precondition followed by a separate `UPDATE` creates a race condition: two concurrent requests can both pass the check before either write commits.

To debit credits, consume a single-use token, or claim a job, check the condition and write in the same `UPDATE ... WHERE ... RETURNING ...` statement. D1 applies the check and the write together. If the `UPDATE` matches no rows, [`first()`](https://developers.cloudflare.com/d1/worker-api/prepared-statements/#first) returns `null`.

This example assumes `accounts.id` is unique and balances use whole credits.
    
    
    async function debitAccount(env, accountId, amount) {
    	if (!Number.isSafeInteger(amount) || amount <= 0) {
    		return Response.json(
    			{ error: "Amount must be a positive safe integer" },
    			{ status: 400 },
    		);
    	}
    
    	const result = await env.DB.prepare(
    		"UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ? RETURNING id, balance",
    	)
    		.bind(amount, accountId, amount)
    		.first();
    
    	if (result === null) {
    		return Response.json(
    			{ error: "Insufficient balance or account not found" },
    			{ status: 409 },
    		);
    	}
    
    	return Response.json({ id: result.id, balance: result.balance });
    }
    
    
    export interface Env {
    	DB: D1Database;
    }
    
    interface AccountRow {
    	id: string;
    	balance: number;
    }
    
    async function debitAccount(
    	env: Env,
    	accountId: string,
    	amount: number,
    ): Promise<Response> {
    	if (!Number.isSafeInteger(amount) || amount <= 0) {
    		return Response.json(
    			{ error: "Amount must be a positive safe integer" },
    			{ status: 400 },
    		);
    	}
    
    	const result = await env.DB.prepare(
    		"UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ? RETURNING id, balance",
    	)
    		.bind(amount, accountId, amount)
    		.first<AccountRow>();
    
    	if (result === null) {
    		return Response.json(
    			{ error: "Insufficient balance or account not found" },
    			{ status: 409 },
    		);
    	}
    
    	return Response.json({ id: result.id, balance: result.balance });
    }

To commit multiple writes together, use [`env.DB.batch([...])`](https://developers.cloudflare.com/d1/worker-api/d1-database/#batch). If your code needs to branch on the result of a read within the same transaction, consider a SQLite-backed Durable Object. You can read and write the object's own SQLite storage in a synchronous [`transactionSync()`](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/#transactionsync) callback. That transaction cannot include D1 binding calls or other asynchronous operations.

[PreviousImport and export data](https://developers.cloudflare.com/d1/best-practices/import-export-data/)[NextRetry queries](https://developers.cloudflare.com/d1/best-practices/retry-queries/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/d1/best-practices/query-d1.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
