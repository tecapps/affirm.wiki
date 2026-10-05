# Affirm

Affirm is a Nuxt 4 web application that runs on Cloudflare Workers, with its data in Cloudflare D1 through Drizzle ORM.
The source lives in [tecapps/affirm](https://github.com/tecapps/affirm).

The repository's own documentation grew too long to read in one sitting, so this wiki splits it into short pages. Each
page covers one topic, and the sidebar groups them by what you're trying to do.

## Start here

| If you want to…                         | Read                                                                      |
| --------------------------------------- | ------------------------------------------------------------------------- |
| Get the app running on your machine     | [Getting started](Getting-Started)                                        |
| Find your way around the code           | [Project structure](Project-Structure)                                    |
| Look up a `pnpm run` script             | [Commands](Commands)                                                      |
| Change the database schema              | [Database migrations](Database-Migrations)                                |
| Open a pull request                     | [Branching and pull requests](Branching-and-Pull-Requests)                |
| Understand how code reaches production  | [Deployment](Deployment)                                                  |
| Avoid the traps everyone else fell into | [Gotchas](Gotchas)                                                        |
| See what's unfinished or broken         | [Known issues](Known-Issues)                                              |

## Stack at a glance

| Layer           | Technology                         | Notes                                        |
| --------------- | ---------------------------------- | -------------------------------------------- |
| Framework       | Nuxt 4                             | Application source in `app/`                 |
| UI              | Vue 3 with the Composition API     | `<script setup lang="ts">` everywhere        |
| Styling         | Tailwind CSS v4 and DaisyUI 5      | Catppuccin Mocha theme                       |
| Server          | Nitro                              | API routes in `server/api/`                  |
| Database        | Cloudflare D1 (SQLite) and Drizzle | One database per environment                 |
| Hosting         | Cloudflare Workers                 | `affirm` (production), `affirm-staging`      |
| Package manager | pnpm 12                            | Node.js 26, both installed by mise           |
| Linting         | Trunk and ESLint                   | Trunk manages most linters and formatters    |
| Testing         | Vitest and Playwright              | Only the Playwright suite has tests so far   |
| CI/CD           | GitHub Actions and Workers Builds  | Actions checks the code; Workers Builds ships |

```mermaid
graph LR
    subgraph "Frontend (app/)"
        A["Vue 3 + Nuxt 4"] --> B["Tailwind CSS v4"] --> C["DaisyUI"] --> D["Catppuccin Mocha"]
    end
    subgraph "Backend (server/)"
        E["Nitro"] --> F["Drizzle ORM"] --> G["Cloudflare D1"]
    end
    subgraph "Tooling"
        H["mise + pnpm"]
        I["Trunk"]
        J["Wrangler"]
    end
    H --> A
    H --> E
    I --> A
    I --> E
    J --> G
```

## Where this wiki came from

The pages summarise `README.md`, `GETTING-STARTED.md`, `AGENTS.md`, `WORKTRUNK.md`, and `SECURITY.md`, checked against
the code on the `staging` branch at commit `45a78c3`. Where the repository's documents and its code disagree, the wiki
follows the code and lists the mismatch on [Known issues](Known-Issues).

## Questions

Ask syn ([@synmux](https://github.com/synmux)), who's happy to help.
