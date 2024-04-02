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


## Re-generate the Prisma client