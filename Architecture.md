## Project architecture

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

# Rationale

## Project Email Services (SES)
We've opted for Amazon SES as our email service provider. With Amazon SES, we benefit from a complimentary 12-month period of service, providing ample time to explore its capabilities. It's backed by extensive documentation and a thriving community of users, offering invaluable support and insights.
Moreover, integrating with AWS services introduces us to a broad spectrum of tools, enriching our skill set for future projects. Despite its initial learning curve, Amazon SES proves to be a reliable and scalable solution, ideal for projects of any scale.

### Pros:
- Reliable and scalable infrastructure
- Extensive documentation and community support
- Complimentary 12-month free tier, including 3000 messages per month
- Pay-as-you-go pricing model for future scalability
### Cons:
- Initial learning curve may require some time investment
- Testing limit of 200 emails per day in sandbox


### references
https://aws.amazon.com/ses/pricing/#:~:text=custom%20estimate%20now%C2%A0%C2%BB-,AWS%20Free%20Tier,-As%20part%20of
https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html