## Repository Structure
```
.
├── src
│   ├── app
│   │   ├── api
│   │   │   └── **/route.ts
│   │   ├── **/layout.tsx
│   │   └── **/page.tsx
│   ├── components
│   │   └── **/*.tsx
│   ├── hooks
│   │   ├── query
│   │   └── **/use*.ts
│   ├── lib
│   │   └── db
│   │       ├── schema.ts
│   │       └── index.ts
│   ├── stores
│   │   └── **/*.ts
│   ├── stories
│   │   └── **/*.stories.ts
│   ├── tests
│   ├── types
│   └── env.ts
├── playwright
│   └── **/*.test.ts
├── public
├── README.md
└── package.json
```

`app` -- this is where all the pages live. A page is denoted by a file name `page.tsx`. Routing is done based on the file tree. i.e. `app/hello/page.tsx` would lead to the route `localhost:3000/hello`.

`app/api` -- this is where the api endpoints are. They are denoted by a file named `route.ts`. We export our `GET`, `POST`, `PATCH`, `DELETE` etc. functions to be consumed.

`components` -- react components

`db` -- database files. The drizzle client is exported from `@/db` (index.ts). `schema.ts.` defines the schema of our pgsql database (the tables, columns and relations).

`hooks` -- custom react hooks. All hooks are prefixed with the `use` keyword. the `hooks/query` folder is for tanstack query hooks.

`lib` -- utility functions and other stuff

`stores` -- external state stores

`stories` -- storybook component documentation

`tests` -- utils for unit & integration tests

`types` -- typescript types

`playwright` -- e2e tests

`public` -- public assets

## Database Schema
![image](https://github.com/UoaWDCC/uabc-portal/assets/119282717/c0035f49-3066-4e23-86c7-a9b0298b5f11)Last updated (28/05/2024) 
-- made via [SqlDBM](https://sqldbm.com/) and can be accessed on the UABC account.