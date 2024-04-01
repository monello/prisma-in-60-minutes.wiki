## Prisma Schema File

### `generator`

This is is what the code will be generated in to. 

It takes this special Prisma-specific syntax used in this file and generates a Prisma client based on these instructios for our project.

So in short it says take all the Prisma code we give you and use the "prisma-client-js" provider to generate the code we need for this project.

This is the default generator and the one used 99% of the time.

### `datasource`

This is more self-explanatory:

We are using "postgreSQL" and it needs a conenction string "url"

### Schema Syntax
* All tables must have an ìd field - The Prisma plugin wil actually prompt/warn you to do so
* Designate a field as the id field using the `@id`
* Set default values using `@default()`
* Set and auto-increment default value using `autoincrement()`