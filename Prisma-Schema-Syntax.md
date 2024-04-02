## Create table (model)

https://www.prisma.io/docs/orm/prisma-schema/data-model/models

Tables are called `models`

All models in Prisma must have an some form of unique identifier. This could be a single field or a combination of more than one field.

The field does not have to be named "id", but you have to designate the field as an ID using the `@id` or `@unique` field-level attribute.
If you are defining a combination of fields you don't set this to the left of the field name, but rather below the fields as a block-level attribute

The Prisma extension gives a nice explanation when your model does not yet have an ID:

>Error validating model "User": Each model must have at least one unique criteria that has only required fields. Either mark a single field with `@id`, `@unique` or add a multi field criterion with `@@id([])` or `@@unique([])` to the model. 

The Prisma documentation is very good so I'm not going to event attempt to make notes here :)

### Relevant commits

* [create initial schema and run first migration](https://github.com/monello/prisma-in-60-minutes/commit/8de47cc902ae0e4235e7ad82ed16bb5bf2ecc62a)
* [more detailed schema example including enum](https://github.com/monello/prisma-in-60-minutes/commit/716f5d9f27ea5e0e60bc0cfe243798636287d2d2)
