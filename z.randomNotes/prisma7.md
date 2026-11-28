> > Prisma 7 Notes

> One-line mental model
> Prisma Migrate builds the tables. Prisma Client uses them. The driver carries the SQL to PostgreSQL.

> A. Prisma Schema (schema.prisma)
> The single file where you define your database models, fields, data types, and relationships. Everything else in Prisma is generated from this file.

> B. Prisma Client
> Interview answer: "Prisma Client is an auto-generated, type-safe query library that Prisma creates from my schema. I write JavaScript methods like findMany and create, and it converts them into SQL, runs them through a database driver, and returns the results as plain objects."
> • It only reads and writes data inside tables that already exist (create, findMany, update, delete).
> • You get it by running prisma generate. In Prisma 7, run this explicitly, because the automatic post-install generation was removed.
> • Autocomplete works in plain JavaScript too, because the editor reads the generated types.
> • Compile-time error checking needs TypeScript, so only claim that benefit when you use TS.

> C. Prisma Migrate
> Prisma Migrate manages changes to your database structure. You change schema.prisma, run prisma migrate dev, and it generates SQL that creates or alters the real tables in PostgreSQL. It also keeps a history of every change in the migrations folder.

• Migrate = builds the table (columns and types).
• Client = saves and reads the data inside it.
• Order is always: Migrate first, then Client.

> D. Prisma Config (prisma.config.ts)
> A Prisma 7 feature. This file sits in the project root and tells the Prisma CLI where the schema and migrations are and which database URL to use for commands like migrate.
> • The connection URL for the CLI is now set here, not inside the datasource block of schema.prisma.
> • Part of Prisma 7's move toward explicit configuration over hidden defaults.

> E. Driver and Driver Adapter (biggest Prisma 7 change)
> Driver: a library that knows how to talk to one specific database. The pg driver is the one for PostgreSQL: it opens the connection, sends SQL, and returns rows as JavaScript.

Driver adapter: the connector that lets Prisma Client use a driver. Prisma 7 no longer bundles database drivers, so a plain new PrismaClient() with no arguments does not work for the normal setup. You must pass an adapter:

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL });
const prisma = new PrismaClient({ adapter });
• Local PostgreSQL: use the pg adapter (@prisma/adapter-pg).
• Neon (hosted PostgreSQL) also has its own adapter (@prisma/adapter-neon), useful for serverless-style connections. Check the Prisma docs when you deploy.
• Old tutorials that use new PrismaClient() alone will break, so always check the Prisma version first.

> F. The full flow

1. Your Express route calls Prisma Client, for example prisma.user.findMany().
2. Prisma Client turns that into a SQL query.
3. It hands the SQL to the pg driver through the adapter.
4. The driver sends it to PostgreSQL over a connection.
5. PostgreSQL runs it and returns rows.
6. The driver converts the rows to JavaScript, Prisma returns clean objects, and Express sends them as the response.

> G. Other Prisma 7 changes worth knowing
> • Rust-free client: the old Rust query engine is gone, the runtime is built in TypeScript, so bundles are smaller and cold starts are faster.
> • Generated client no longer lives in node_modules, so follow the docs for the generator output path and your import path.
> • Configuration moved into prisma.config.ts.

> #Setup, Files, Commands & Workflow

## 1. Our Tech Stack

- **Express.js:** Handles API routes and HTTP requests.
- **Prisma 7:** ORM used to interact with the PostgreSQL database.
- **PostgreSQL:** Relational database.
- **Neon:** Cloud-hosted PostgreSQL database.
- **Prisma Client:** Allows us to perform database operations using JavaScript.

---

## 2. Important Prisma Files & Folders

### `prisma/schema.prisma`

This is the main Prisma schema file.

- Defines database models, fields, data types, relationships, and constraints.
- Prisma uses this schema to understand our database structure.
- We write our models inside this file.

Example:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model Task {
  id          String   @id @default(uuid()) @db.Uuid
  title       String
  description String?
  completed   Boolean  @default(false)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

**Important:**

- `@id` → Defines the primary key.
- `@default(uuid())` → Generates a UUID for new records.
- `@db.Uuid` → Uses PostgreSQL's UUID data type.
- `String?` → Optional field.
- `@default(false)` → Default value is false.
- `@default(now())` → Sets the current date and time.
- `@updatedAt` → Automatically updates the field when a record changes.

### `prisma7.config.ts`

This is our Prisma configuration file.

It tells Prisma where to find the schema, where to store migrations, and which database URL to use for migration operations.

Our configuration uses `DIRECT_URL`:

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",

  migrations: {
    path: "prisma/migrations",
  },

  datasource: {
    url: env("DIRECT_URL"),
  },
});
```

**Important:** We use the direct database connection for Prisma CLI migration operations.

### `.env`

Stores environment variables and database connection strings.

```env
PORT=4000
DATABASE_URL="YOUR_POOLED_CONNECTION_STRING"
DIRECT_URL="YOUR_DIRECT_CONNECTION_STRING"
```

- `DATABASE_URL` → Used by our Prisma Client application connection.
- `DIRECT_URL` → Used by Prisma CLI for migrations.

Never expose your actual database credentials or commit `.env` to GitHub.

### `prisma/migrations/`

Stores migration history.

Whenever we make schema changes and run a migration command, Prisma creates a new migration folder.

Example:

```text
prisma/
├── migrations/
│   ├── 20261115093901_create_task/
│   │   └── migration.sql
│   └── migration_lock.toml
└── schema.prisma
```

- `migration.sql` → Contains SQL commands generated from our schema changes.
- `migration_lock.toml` → Stores migration provider information.
- Each migration folder represents a database schema change.

**Important:** Don't manually edit or delete migrations that have already been applied unless you understand the migration history and consequences.

### `generated/prisma/`

Stores the Prisma Client generated from our schema.

- Generated using `prisma generate`.
- Contains the code required by Prisma Client.
- We import `PrismaClient` from this generated output.
- Don't manually edit generated files.

### `lib/prisma.js`

Our Prisma Client setup file.

We create the Prisma Client instance here and export it so that different Express routes can reuse it.

```js
import "dotenv/config";

import { PrismaClient } from "../generated/prisma/client.ts";
import { PrismaNeon } from "@prisma/adapter-neon";

const adapter = new PrismaNeon({
  connectionString: process.env.DATABASE_URL,
});

export const prisma = new PrismaClient({ adapter });
```

**Why create this file?**

Instead of creating a new Prisma Client instance in every route, we create one reusable instance and import it wherever database operations are required.

### `server.js`

Our main Express application file.

- Defines API routes.
- Imports the Prisma instance.
- Handles incoming requests.
- Performs database operations through Prisma Client.

Example:

```js
import express from "express";
import { prisma } from "./lib/prisma.js";

const app = express();

app.use(express.json());

const PORT = process.env.PORT || 4000;

app.post("/tasks", async (req, res) => {
  const { title, description } = req.body;

  const newTask = await prisma.task.create({
    data: {
      title,
      description,
    },
  });

  res.status(201).json({
    message: "Task created successfully",
    task: newTask,
  });
});

app.listen(PORT, () => {
  console.log(`Server is running on port number ${PORT}`);
});
```

---

## 3. Important Prisma Commands

We use `pnpm exec prisma` to run Prisma CLI commands in our project.

### 1. Initialize Prisma

```bash
pnpm exec prisma init --datasource-provider postgresql --output ../generated/prisma
```

Initializes Prisma configuration and creates the basic Prisma setup files.

### 2. Validate Schema

```bash
pnpm exec prisma validate
```

Checks whether our Prisma schema is valid.

It does not create or modify database tables.

### 3. Create and Apply Migration

```bash
pnpm exec prisma migrate dev --name create-task
```

- Compares the Prisma schema with the existing migration history.
- Generates a migration SQL file.
- Applies the migration to the development database.
- Updates the migration history.

Use a meaningful migration name, such as:

```bash
pnpm exec prisma migrate dev --name add-completed-field
```

### 4. Generate Prisma Client

```bash
pnpm exec prisma generate
```

Generates Prisma Client based on our current Prisma schema.

Run this after changing the schema when you need to update the generated client.

### 5. Open Prisma Studio

```bash
pnpm exec prisma studio
```

Opens a graphical interface to view and manage database records.

### 6. Reset Development Database

```bash
pnpm exec prisma migrate reset
```

Resets the development database and reapplies migrations.

**Warning:** This deletes existing data. Don't run it on a database containing data you need.

---

## 4. Important Prisma Client Methods

These are the basic methods we use for CRUD operations.

| Method         | Purpose                                   |
| -------------- | ----------------------------------------- |
| `create()`     | Creates a new record                      |
| `findMany()`   | Retrieves multiple records                |
| `findUnique()` | Retrieves one record using a unique field |
| `findFirst()`  | Retrieves the first matching record       |
| `update()`     | Updates an existing record                |
| `delete()`     | Deletes a record                          |
| `count()`      | Counts matching records                   |

Example:

```js
// CREATE
await prisma.task.create({
  data: {
    title: "Learn Prisma",
  },
});

// READ
await prisma.task.findMany();

// UPDATE
await prisma.task.update({
  where: { id: taskId },
  data: { completed: true },
});

// DELETE
await prisma.task.delete({
  where: { id: taskId },
});
```

Here, `task` represents the `Task` model in our Prisma schema.

---

## 5. How Prisma Migration Works

Whenever we create or modify a model in `schema.prisma`, we need to synchronize the database structure.

**Flow:**

1. Modify `schema.prisma`.
2. Run `prisma validate` to check the schema.
3. Run `prisma migrate dev --name migration-name`.
4. Prisma generates an SQL migration file.
5. Prisma applies the SQL migration to PostgreSQL.
6. Prisma updates the migration history.
7. Generate the Prisma Client if needed.

**Remember:**

- `schema.prisma` → Defines the desired database structure.
- `migration.sql` → Contains the SQL changes.
- `migrate dev` → Applies schema changes to the database.
- `generate` → Generates Prisma Client from the schema.

---

## 6. Overall Application Flow

```text
Client (Postman)
      |
      | HTTP Request
      v
Express API (server.js)
      |
      | Calls Prisma Client
      v
Prisma Client (lib/prisma.js)
      |
      | Uses Prisma Neon Adapter
      v
Neon PostgreSQL Database
      |
      | Returns Query Result
      v
Prisma Client
      |
      v
Express API
      |
      | HTTP Response (JSON)
      v
Client (Postman)
```

### Migration Flow

```text
schema.prisma
      |
      v
Prisma CLI
      |
      v
Generate migration.sql
      |
      v
Apply migration to Neon PostgreSQL
      |
      v
Database schema updated
      |
      v
Prisma Client generation
```

---

## 7. Important Things to Remember

- **Schema first:** Define or modify models in `schema.prisma`.
- **Migration:** Use `migrate dev` to apply database structure changes.
- **Client generation:** Use `generate` to update Prisma Client.
- **Reusable instance:** Create Prisma Client once in `lib/prisma.js` and reuse it.
- **Database connection:** Application queries use `DATABASE_URL`; migrations use `DIRECT_URL` in our setup.
- **Migration history:** Keep migration files in version control.
- **Generated folder:** Don't manually modify generated Prisma Client files.
- **Data safety:** `migrate reset` deletes development database data.

### Quick Command Revision

```bash
# Validate schema
pnpm exec prisma validate

# Create and apply migration
pnpm exec prisma migrate dev --name create-task

# Generate Prisma Client
pnpm exec prisma generate

# Open Prisma Studio
pnpm exec prisma studio

# Start Express development server
pnpm dev
```

**Our main workflow:**

`Define Schema → Validate → Migrate → Generate Client → Import Prisma Client → Perform CRUD Operations`
