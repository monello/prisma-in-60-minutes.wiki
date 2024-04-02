## Initialize Prisma

```bash
npx prisma init --datasource-provider postgresql
```

### Relevant commits

 * [initialize prisma for postgres](https://github.com/monello/prisma-in-60-minutes/commit/9b6af0e12804df30c90d4fdae4d2a18f55da9596)

## Perform a migration

```bash
npx prisma migrate dev --name initial_database
```

or just:

```bash
npx prisma migrate dev
```

### Relevant commtis

* [create initial schema and run first migration](https://github.com/monello/prisma-in-60-minutes/commit/8de47cc902ae0e4235e7ad82ed16bb5bf2ecc62a)


### The first run

The first time you run a prisma migration a few things happen:

1. If we don't have the `@prisma/client` package installed yet it will even install it for us automatically.
2. Another thing this script does is to generate a Prisma client and places this inside the `node_modules` folder. This is now where that `generator` in the `schema.prisma` file came into play.

>  The really cool thing is that Prisma now created all the code inside this Prisma client to interact (CRUD) with our database as is relevant to out schema. All of this is also generated in TypeScript so we also get type-safety.

3. It will create a new folder and `migrations.sql` file in a folder called `migrations` with the generated SQL in the SQL variant for the database type you use, in this case PostgreSQL
   1. If the `migrations` folder does not yet exist, it will be created automatically
   2. The sub-folder name with include a timestamp and the name you provided. You can just type a sentence it will automatically convert space to underscores
   3. In this SQL file will be ALL the SQL in the variant that you need for your database provider (MySQL, PostgreSQL etc) to apply the changes that will align your database to the latest schema

4. It will run the SQL on your database
5. It will track what migration files have already been run so they won't get run again

### Subsequent runs
1. Only the steps required will be run, generate the migration SQL file, run it on your database and log the migration as complete


## Re-generate the Prisma client