## Installation and Setup
### [Node.js](https://nodejs.org/en/download)
Ensure you have the latest LTS version installed, as Next.js is a Node-based framework.

### [Git](https://git-scm.com/downloads)
Version control is crucial, so install Git for repository management.

### [Visual Studio Code](https://code.visualstudio.com/download) (or your preferred IDE)
VS Code is recommended for its excellent support for JavaScript and React.

**If you're using VSCode, also install the following recommended extensions.**
* [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [TailwindCSS Intellisense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

### [pnpm](https://pnpm.io/installation)
While npm is bundled with Node.js, we use `pnpm` for its efficiency.

### [Postman](https://www.postman.com/downloads/) (OPTIONAL)
Postman is great for testing APIs

### [Github Desktop](https://desktop.github.com) / [GitKraken](https://www.gitkraken.com) (OPTIONAL)
You can install either Github Desktop or GitKraken. These programs allow you to easily do version control without the CLI.

***

## Running the project
To get started with the project, follow these steps:

Clone the repository
```bash
git clone https://github.com/UoaWDCC/uabc-portal.git
```

Navigate to the project root and install dependencies.
```bash
pnpm install
```

Create the .env file and update the relevant fields

```bash
cp .env-example .env
```
* DATBASE_URL
* GOOGLE_CLIENT_ID
* GOOGLE_CLIENT_SECRET
* NEXTAUTH_URL
* NEXTAUTH_SECRET
* ENVIRONMENT


Then, run the development server:

```bash
pnpm dev
```

The app is running on [http://localhost:3000](http://localhost:3000).

***

## Other useful commands:
Run this open up storybook for component documentation.
```bash
pnpm storybook
```
Run this to bring up Drizzle Studio (This is a very useful database viewer)
```bash
pnpm drizzle-kit studio
```

Run this to push your schema changes to the database
```bash
pnpm db:push
```

***
## Version control

Have a look at [this](https://docs.github.com/en/get-started/using-github/github-flow) to learn about the GitHub flow branching strategy. How to create a branch and merge that branch into main. This is covered more in depth under [Ticket Lifecycle](https://github.com/UoaWDCC/uabc-portal/wiki/Admin#ticket-lifecycle) on the admin page.

You can also use this [cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf) to learn about git commands.

***
## Useful Resources
### Tech Stack
- [Next.js 14 (App Router)](https://nextjs.org/)
- [React](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Zustand](https://docs.pmnd.rs/zustand/getting-started/introduction)
- [Tanstack Query](https://tanstack.com/query/latest)

- [Drizzle](https://orm.drizzle.team/docs/overview) (using PostgreSQL)
- [NextAuth](https://authjs.dev/getting-started/introduction)

### Component Documentation
- [Storybook](https://storybook.js.org/docs/writing-stories)

### Other reads
- [Naming Conventions](https://github.com/kettanaito/naming-cheatsheet)
- [React best practices and design principles](https://alexkondov.com/tao-of-react/#name-components)