## The Prisma Client

When you run a migration or manually generate the Prisma, it will create a Prisma client in your `node_modules` folder.
This client contains everything you will need to interact with your database from your code.

In order to do this you need to import it into your file and instantiate an instance of the client.

Prisma will give you the required snippet to do this each time you generate or re-generate the Prisma client.

![image](https://github.com/monello/prisma-in-60-minutes/assets/187608/0a85d0f2-f216-4c27-a72f-4cfd6492bf28)

```typescript
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()
```
