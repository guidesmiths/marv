# Marv

Marv is a programmatic database migration tool with plugable drivers for MySQL, PostgreSQL, SQLite, Microsoft SQL Server and Oracle DB.

[![NPM version](https://img.shields.io/npm/v/marv.svg?style=flat-square)](https://www.npmjs.com/package/marv)
[![NPM downloads](https://img.shields.io/npm/dm/marv.svg?style=flat-square)](https://www.npmjs.com/package/marv)
[![Node.js version](https://img.shields.io/node/v/marv.svg?style=flat-square)](https://www.npmjs.com/package/marv)
[![Node.js CI](https://github.com/guidesmiths/marv/actions/workflows/node-js-ci.yml/badge.svg)](https://github.com/guidesmiths/marv/actions/workflows/node-js-ci.yml)
[![codecov](https://codecov.io/gh/guidesmiths/marv/graph/badge.svg)](https://codecov.io/gh/guidesmiths/marv)

## TL;DR

Create a directory of migrations

```
migrations/
  |- 001.create-table.sql
  |- 002.create-another-table.sql
```

## Usage

### Promises

```js
const marv = require('marv/api/promise'); // <-- Promise API
const driver = require('marv-pg-driver');
const directory = path.resolve('migrations');
const connection = {
  // Properties are passed straight pg.Client
  host: 'postgres.example.com',
};

const migrations = await marv.scan(directory);
await marv.migrate(migrations, driver({ connection }));
// Profit :)
```

### Callbacks

```js
const marv = require('marv/api/callback'); // <-- Callback API
const driver = require('marv-pg-driver');
const directory = path.resolve('migrations');
const connection = {
  // Properties are passed straight pg.Client
  host: 'postgres.example.com',
};

marv.scan(directory, (err, migrations) => {
  if (err) throw err;
  marv.migrate(migrations, driver({ connection }), (err) => {
    if (err) throw err;
    // Profit :)
  });
});
```

## Migration Files

Migration files are just SQL scripts. Filenames must be in the form `<level><separator><comment>.<extension>` where:

- level must be numeric and greater or equal to 0
- separator can be any non numeric
- comment can contain any characters except '.'
- extension is any file extension. See [here](https://github.com/guidesmiths/marv/#filtering-migration-files) for how to filter migration files.

Marv runs migrations in order. If you have two migration files in the same namespace with the same level it will report an error. Gaps in the sequence are tolerated, but marv will report an error if it detects that a migration has been run out of sequence. This has implications for your branching strategy. For example, if you work on two isolated feature branches that both require a database migrations, you should should start both sets of migrations from the current level, then resolve the ordering when merging back to trunk.

## Drivers

The following drivers exist for marv.

- [marv-pg-driver](https://www.npmjs.com/package/marv-pg-driver)
- [marv-mysql-driver](https://www.npmjs.com/package/marv-mysql-driver)
- [marv-better-sqlite3-driver](https://www.npmjs.com/package/@open-fidias/marv-better-sqlite3-driver)
- [marv-mssql-driver](https://www.npmjs.com/package/@infinitaslearning/marv-mssql-driver)
- [marv-oracledb-driver](https://www.npmjs.com/package/marv-oracledb-driver)
- [marv-foxpro-driver](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

If you want to add a new driver please use the [compliance tests](https://www.npmjs.com/package/marv-compliance-tests) and include at least one end-to-end test.
See [marv-pg-driver](https://www.npmjs.com/package/marv-pg-driver) for an example.

### Writing Drivers

A driver is an object with the following methods. Each method may either return a promise (preferred) or accept a callback as its final argument. Marv awaits whichever the driver provides, so existing callback drivers continue to work.

| Method                    | Purpose                                                                          |
| ------------------------- | -------------------------------------------------------------------------------- |
| `connect()`               | Open a connection to the database                                                |
| `ensureMigrations()`      | Create the migrations table if it does not already exist                         |
| `lockMigrations()`        | Acquire a lock so that only one process runs migrations at a time                |
| `getMigrations()`         | Resolve the list of previously applied migrations                                |
| `runMigration(migration)` | Apply a migration and, unless `migration.directives.audit` is `false`, record it |
| `unlockMigrations()`      | Release the lock                                                                 |
| `dropMigrations()`        | Drop the migrations table (used by `marv.drop`)                                  |
| `disconnect()`            | Close the connection                                                             |

```js
module.exports = (options) => ({
  async connect() {
    /* ... */
  },
  async ensureMigrations() {
    /* ... */
  },
  async lockMigrations() {
    /* ... */
  },
  async getMigrations() {
    /* ... */
    return migrations;
  },
  async runMigration(migration) {
    /* ... */
  },
  async unlockMigrations() {
    /* ... */
  },
  async dropMigrations() {
    /* ... */
  },
  async disconnect() {
    /* ... */
  },
});
```

### Configuring Drivers

You can configure a driver by passing it options, e.g.

```js
const options = {
  // defaults to 'migrations'
  table: 'db_migrations',
  // The connection sub document is passed directly to the underlying database library,
  // in this case pg.Client
  connection: {
    host: 'localhost',
    port: 5432,
    database: 'postgres',
    user: 'postgres',
    password: '',
  },
};

const migrations = await marv.scan(directory);
await marv.migrate(migrations, driver(options));
```

## What Makes Marv Special

Before writing Marv we evaluated existing tools against the following criteria:

- Cluster safe
- Works with raw SQL
- Programmatic API so we can invoke it on application startup
- Supports multiple databases including PostgreSQL, MySQL, SQlite, MSSQL and Oracle via **optional** plugins
- Can be run repeatedly from integration tests
- Reports errors via events, callbacks or promise rejections rather than throwing or logging
- Follows the [rule of silence](http://www.linfo.org/rule_of_silence.html)
- Reasonable code hygiene
- Reasonably well tested

Candidates were:

- [pg-migrator](https://www.npmjs.com/package/pg-migrator)
- [db-migrate](https://www.npmjs.com/package/db-migrate)
- [migratio](https://www.npmjs.com/package/migratio)
- [postgrator](https://www.npmjs.com/package/postgrator)
- [stringtree-migrate](https://www.npmjs.com/package/stringtree-migrate)
- [migrate-database](https://www.npmjs.com/package/migrate-database)
- [node-pg-migrate](https://www.npmjs.com/package/node-pg-migrate)
- [east](https://www.npmjs.com/package/east)

Disappointingly they all fell short. Marv does all these things in less than 150 lines, with around another 150 lines for a driver.

## What Marv Doesn't Do

One of the reasons Marv is has a small and simple code base is because it doesn't come with a lot of unnecessary bells and whistles. It doesn't support

- Rollbacks (we make our db changes backwards compatible so we can deploy without downtime).
- A DSL (high maintenance and restrictive)
- Conditional migrations
- A command line interface (we may implement this in future)

## Important Notes About Transactions

Marv is unlike some other migration libraries in that it **deliberately** doesn't run your scripts in a transaction. This is because some SQL statements **cannot** be run in a transaction, and others(e.g. locking in Postgres) will automatically commit the current transaction if one exists. Unfortunately this means that in rare situations, scripts may be only partially applied, e.g.

```sql
CREATE TABLE customer (
  id BIGSERIAL PRIMARY KEY,
  name TEXT
);
CREATE INDEX customer_name ON customer (
  name
);
```

If something goes wrong (e.g. a network outage) after `CREATE TABLE` but before `CREATE INDEX`, the table would be created without the index. Because scripts are audited on successful completion, the script will be included in the next migration run, but now the `CREATE TABLE` step will fail because the table already exists. One way to work around this is by explicitly specifying a transactions...

```sql
BEGIN TRANSACTION;
  CREATE TABLE customer (
    id BIGSERIAL PRIMARY KEY,
    name TEXT
  );
  CREATE INDEX customer_name ON customer (
    name
  );
END TRANSACTION;
```

However there's still a gotcha. Now the script will either be applied or not, but consider what will happen if the network outage occurs after the script has been applied, but before Marv inserts the audit record? Because the script hasn't been audited, Marv won't know that it completed successfully and will still include it in the next migration run. Once again it will fail on the `CREATE TABLE` step. A better workaround is to make your script idempotent, e.g.

```sql
CREATE TABLE IF NOT EXISTS customer (
  id BIGSERIAL PRIMARY KEY,
  name TEXT
);
CREATE INDEX IF NOT EXISTS customer_name ON customer (
  name
);
```

Unfortunately not all statements and SQL dialects have an equivalent of `IF NOT EXISTS`. If you're especially unlucky and something goes wrong while applying a non-atomic / non-idempotent script you will have some manual clean up to do. This may involve applying the missing steps and inserting the audit record manually. The exact syntax will vary from driver to driver but should be similar to...

```bash
$ cat migrations/002.create-customer-table.sql | md5
82b392f3594050ecefd768bfe258843b
```

```SQL
INSERT INTO migrations (level, comment, "timestamp", checksum) VALUES (2, 'create customer table', now(), '82b392f3594050ecefd768bfe258843b');
```

## Advanced Usage

### Filtering Migration Files

If you would like to exclude files from your migrations directory you can specify a filter

```
migrations/
  |- 001.create-table.sql
  |- 002.create-another-table.sql
```

```js
const migrations = await marv.scan(directory, { filter: /\.sql$/ });
```

### Namespacing

All migration scripts are namespaced. If namespace is not provided explicitly they're assigned to the 'default' namespace. Namespaces can be used to isolate migrations when multiple applications maintain (a subset of) tables in same database.

Namespace can be passed as an option to the scan method, and all migrations returned from by will be assigned to that namespace. Alternatively the namespace can be set in a .marvrc file, in which case all the migrations in that folder will be assigned to it.

### .marvrc

You can configure marv by placing a .marvrc file in your migrations folder

```
migrations/
  |- .marvrc
  |- 001.create-table.sql
  |- 002.create-another-table.sql
```

```json
{
  "filter": "\\.sql$",
  "directives": {
    "audit": "false"
  },
  "namespace": "blogs"
}
```

```js
const migrations = await marv.scan(directory, { namespace: 'custom' });
```

### Checksum Validation

Marv records an MD5 checksum of every migration it applies, but by default never looks at it again. Editing an applied migration is therefore silent. To detect this, pass the `checksums` option to `migrate`.

```js
await marv.migrate(migrations, driver(options), { checksums: 'error' });
```

| Value    | Behaviour                                                        |
| -------- | ---------------------------------------------------------------- |
| `ignore` | Never compare checksums (the default)                            |
| `warn`   | Report each changed migration with `console.warn` and carry on   |
| `error`  | Fail before running anything if an applied migration has changed |

Marv compares the stored checksum with the checksum of the migration it has been given, so a migration that supplies its own `checksum` is compared on that. Migrations recorded without a checksum are skipped, as are repeatable migrations (`audit = false`), because they are never recorded.

If you edit an applied migration deliberately and know the change is safe, list the stored checksum in the migration's [Accept Directive](#accept-directive) rather than switching validation off.

### Directives

Directives allow you to customise the behaviour of migrations. You can specify directives in three ways...

1. Programatically via marv.scan

   ```js
   const migrations = await marv.scan(directory, { filter: /\.sql$/, directives: { audit: false } });
   ```

1. Via .marvrc

   ```json
   {
     "filter": "\\.sql$",
     "directives": {
       "audit": "false"
     }
   }
   ```

1. Using a specially formed comment in a migration file

   ```sql
   -- @MARV AUDIT = false
   INSERT INTO foo (id, name) VALUES
   (1, 'xkcd'),
   (2, 'dilbert')
   ON CONFLICT(id) DO UPDATE SET name=EXCLUDED.name RETURNING id;
   ```

The following directives are supported:

#### Audit Directive

```sql
-- @MARV AUDIT = false
```

When set to false, marv will run the migration but not record that it has been applied. This will cause it to be re-run repeatedly. This can be useful if you want to manage ref data, but does imply that SQL is idempotent.

#### Skip Directive

```sql
-- @MARV SKIP = true
```

When set to true, marv will skip the migration and the audit step.

#### Comment Directive

```sql
-- @MARV COMMENT = A much longer comment that can contain full stops. Yay!
```

Override the comment parse from the migration filename.

#### Accept Directive

```sql
-- @MARV ACCEPT = 5d41402abc4b2a76b9719d911017c592, 7d793037a0760186574b0282f2f435e7
```

A comma separated list of stored checksums that marv should treat as matching the migration. Use it when you have edited an applied migration deliberately, for example so a fresh install works on an older database version while existing databases need no change. Under the `warn` and `error` [checksum modes](#checksum-validation), an applied migration whose stored checksum is in the list is not reported. Any other mismatch still is, so a later accidental edit is caught. Each new deliberate edit means adding the checksum stored by the databases that applied the previous version.

Marv handles this directive itself and removes it before passing the migration to the driver. Stored checksums are never rewritten, so the directive stays in the file, which also documents the edit. For migrations that are not SQL files, set `directives.accept` programmatically.

## Debugging

You can run marv with debug to see exactly what it's doing

```
DEBUG='marv:*' npm start

marv:migrate Connecting driver +0ms
marv:pg-driver Connecting to postgres://postgres:******@localhost:5432/postgres +0ms
marv:migrate Ensuring migrations +23ms
marv:migrate Locking migrations +5ms
marv:migrate Getting existing migrations +1ms
marv:migrate Calculating deltas +7ms
marv:migrate Running 0 migrations +2ms
marv:migrate Unlocking migrations +0ms
marv:migrate Disconnecting driver +1ms
marv:pg-driver Disconnecting from postgres://postgres:******@localhost:5432/postgres +0ms
```
