# MySQL Client (dsh-mysql-client)

Manage MySQL right inside DSH: connect to databases, write SQL, inspect tables, and administer databases and accounts. No `mysql` CLI needed — everyday tasks are a few clicks away, and AI can query data for you too.

## Installation

### Option 1: Search & install in dsh-market (recommended)

If you already have the **dsh-market** plugin installed and configured, this is the easiest way:

1. Open DSH's **Plugins** page and go to **dsh-market** (the **Discover** tab).
2. Type the plugin name **MySQL Client** (or `dsh-mysql-client`) in the search box.
3. Find the matching card, click **Install**, and confirm the source shown in the dialog.
4. Once installed, open its entry from the left sidebar.

> If the Discover tab has no plugin index yet, add one first: **Plugins** page → **Experimental plugins** → turn on **Custom plugin index** → **Discover** tab (next to **Installed**) → **Add index source**, then enter:
> ```
> https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
> ```
> An index source belongs to the current profile. Only use URLs you trust; the confirmation dialog shows the version's source (npm package and registry).

### Option 2: Command line (CLI / source environment)

If you run DSH from the command line, install it as a bundle into a profile (pnpm does the work under the hood):

```sh
dsh plugin --profile desktop add @oakzhong/dsh-mysql-client
```

- Replace `desktop` with your profile name.
- For a specific version: `dsh plugin --profile desktop add @oakzhong/dsh-mysql-client@1.3.2`.
- Then start with `dsh --profile desktop`; uninstall with `dsh plugin --profile desktop remove @oakzhong/dsh-mysql-client`.

> Requires Node.js 24.22.3+ and DSH 0.2.x. The package declares `dsh.bundle`, so installation adds it to the profile's bundle list automatically.

## What you can do

- **Connect to databases**: create connections with host, port, user and password; organized into groups with one-click connectivity tests.
- **Server health**: one click shows version, uptime, connections, slow queries and more.
- **Write SQL**: multiple query tabs each keep their own SQL and results; pick a database, write SQL, press ⌘/Ctrl+Enter to run; results show in a table, exportable to CSV or INSERT statements.
- **EXPLAIN**: one click prefixes your SQL with EXPLAIN to show the execution plan.
- **Tables & indexes**: inspect columns and indexes, add/edit/drop columns and indexes via generated ALTER statements.
- **Database management**: create/delete databases (system databases protected), with search and confirmation.
- **User management**: view accounts, create/delete users, change passwords, grant privileges.
- **Let AI help**: ask in plain language to query databases, tables or status — all read-only, so AI can't accidentally change data.

## Getting started

1. Open **MySQL Client** from the DSH left sidebar.
2. Click **New connection** and fill in host (e.g. `127.0.0.1`), port (default `3306`), user and password, then save.
3. Click **Test connection** — green means it works.
4. Pick a database, click **New query**, write SQL and press **⌘/Ctrl+Enter** to run.

> All you need is a reachable MySQL server — nothing extra to install locally.

## Connection tips

- **Groups**: give connections a group name to keep related ones together; groups can be collapsed.
- **Password safety**: passwords live only in DSH's credential store — never in the browser or shown in the UI; deleting a connection removes its password too.
- **Export / import**: export connections as JSON (passwords excluded, safe to share); on import you can fill in passwords.
- **Close connection**: each connection has a Close button that releases it and reconnects on next query — handy after a password change or server restart.

## SQL & results

- Query tabs can be renamed (double-click or ✎) and searched by name; each keeps its own SQL, database and results.
- Browsing tables, click a table name to insert a `SELECT * FROM ... LIMIT 100;` template.
- Results show up to 500 rows with a truncation hint; export to CSV or INSERT statements.

## Tables & indexes

- Click the gear next to a table and switch between **Columns** and **Indexes** tabs.
- Generated `ALTER TABLE` statements add/edit/drop columns (name, type, length, nullable, default, comment, primary key, auto-increment).
- Create (optionally UNIQUE) and drop indexes.

## Let AI do it

Just describe what you want in chat. All AI capabilities are **read-only** — AI can't delete or modify your data:

| Say this | Under the hood |
| --- | --- |
| "Run SELECT DATABASE()" | `mysql_query` (read-only SQL) |
| "List all databases" | `mysql_databases` |
| "List tables in database xxx" | `mysql_tables` |
| "Show MySQL server status" | `mysql_info` |
| "Test the connection" | `mysql_test` |
| "Show columns of the users table" | `mysql_describe` |
| "Show indexes of the users table" | `mysql_indexes` |
| "EXPLAIN this query" | `mysql_explain` |
| "List all users" | `mysql_users` |
| "Close the current connection" | `mysql_close` |

Or type a slash command:

| Command | Purpose |
| --- | --- |
| `/mysql databases` | List databases |
| `/mysql tables <db>` | List tables |
| `/mysql info` | Server status |
| `/mysql test` | Test connection |
| `/mysql query <read-only SQL>` | Read-only query (active connection) |
| `/mysql describe <db> <table>` | Show table columns |
| `/mysql indexes <db> <table>` | Show table indexes |
| `/mysql explain <SQL>` | EXPLAIN analysis (active connection) |
| `/mysql users` | List users |
| `/mysql close` | Close the current connection |

> Read-only constraint: AI queries accept only SELECT / SHOW / EXPLAIN / DESCRIBE; write statements are rejected. Database/user management and password changes are done in the panel with confirmation. If AI doesn't see these tools right after installation, start a new chat.
