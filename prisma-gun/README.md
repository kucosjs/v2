# Prisma Gun

Connect Prisma Client model calls to Gun peers — schemaless, syncable storage without SQL.

## Install

```sh
npm install prisma-gun
```

## Start a Gun relay

```sh
node node_modules/prisma-gun/relay.js
```

Or connect to your own Gun peer.

## Set up Prisma

Generate your Prisma Client, then wrap it with `withGun`.

```js
import { PrismaClient } from './generated/prisma/client.js';
import { gunStubAdapter, withGun } from 'prisma-gun';

const peers = process.env.DATABASE_URL?.split(',').map((s) => s.trim()) ?? [];

export const db = withGun(new PrismaClient({ adapter: gunStubAdapter }), {
  peers,
  name: 'my-app',
});
```

```dotenv
DATABASE_URL=http://localhost:8765/gun
```

## Usage

```ts
await db.user.create({ data: { email: 'ada@example.com', name: 'Ada' } });
await db.user.findMany({ where: { name: { contains: 'A' } }, take: 10 });
await db.user.count({ where: { name: { equals: 'Ada' } } });
```

`withGun` supports create, createMany, findUnique, findFirst, findMany, count, update, updateMany, upsert, delete, deleteMany, plus scalar filters, sorting, and offset pagination on models with a single `id`.

## Relational queries and transactions

For relations and transactions, use `prisma-gun/records`:

```ts
import { withGunRecords } from 'prisma-gun/records';

const db = withGunRecords(prisma, {
  peer: 'http://localhost:8765/gun',
  name: 'my-app',
  models: {
    user: {
      key: ['id'],
      defaults: () => ({ createdAt: new Date().toISOString() }),
    },
  },
});
```

See `records.d.ts` for the full model definition type.

## License

MIT