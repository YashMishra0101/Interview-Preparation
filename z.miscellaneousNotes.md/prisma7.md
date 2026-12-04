Prisma 7 Notes

One-line mental model: Migrate builds the tables. Client uses them. The driver carries the SQL to PostgreSQL.

---

Main Components

1. Schema (schema.prisma)
The one file where you define your models (tables), fields, types, and relationships. Everything else in Prisma is generated from it.

2. Migrate
When you change the schema, migrate turns that change into SQL, applies it to the database, and saves each change in the migrations folder as history. It creates tables and columns, not rows (rows means data), Rows come later from your app.

3. Prisma Client
An auto-generated, type-safe query library built from your schema. You write methods like create and findMany, and it converts them into SQL and returns plain objects. It only works on tables that already exist. You create it with `prisma generate`.

4. Prisma Config (prisma.config.ts)
New in Prisma 7. Tells the Prisma CLI where the schema and migrations are, and which database URL to use for migrate.

5. Driver and Adapter
- Adapter: the bridge between Prisma Client and the driver.
- Driver (pg): the library that actually talks to PostgreSQL.

---

Two Database URLs (Neon)

- Pooled URL: used by the app for everyday queries. Connections are shared.
  Neon's pooler keeps some connections already open and ready. When a query comes in, it borrows a free connection, uses it, and returns it to the pool instead of closing it. This saves the time of opening a new connection for every request, so many users can query at once.

- Direct URL: used by migrations, which need a straight, stable connection.
  It connects to the database with nothing in between, which is what migration commands need to change the table structure safely.
---

🧑‍💻 Setup Flow (when you change your data structure)

1. Write or change models in schema.prisma
        |
        v
2. prisma migrate (creates tables, saves SQL history)
        |
        v
3. prisma generate (creates the typed Prisma Client)
        |
        v
4. Use the client in Express routes

Users never run migrations. The developer or the CI pipeline runs them when the schema changes. Users only create, read, update, and delete rows.

---

🧑‍💻 Runtime Flow (when a user hits the app)

Express route (register / login)
        |
        v
Prisma Client (type-safe queries, e.g. create, findUnique)
        |
        v
Prisma Adapter (@prisma/adapter-pg), the bridge
        |
        v
pg driver, talks to the database
        |
        v
Neon PostgreSQL (pooled URL for app queries)


Explanation (short):
Request -> Express route -> Prisma Client -> Adapter -> pg driver -> Neon DB, and the result flows back the same way.

Explanation (long):
When a user sends a request (like register or login), it first reaches the Express route. The route calls Prisma Client, which gives type-safe methods like create and findUnique. Prisma Client passes the query through the Prisma Adapter, which is the bridge to the database driver. The pg driver then sends the query to the Neon PostgreSQL database, using the pooled URL. The result comes back through the same path and the route sends the response to the user.
