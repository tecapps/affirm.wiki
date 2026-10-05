# Frontend

The Vue application lives in `app/`. Much of what's there today is scaffolding that shows off Nuxt features, plus early
versions of the places and account screens.

## Conventions

- Write every component with the Composition API and `<script setup lang="ts">`.
- Rely on [auto-imports](Project-Structure#auto-imports) for Vue, Nuxt, components, and composables.
- Fetch server data with `useFetch`, which runs during server-side rendering and hydrates on the client, so the first
  render needs no loading spinner:

  ```ts
  const { data, pending, error } = await useFetch("/api/ping");
  ```

- Use `$fetch` for calls triggered by the user, such as form submissions.
- Style with Tailwind utilities and DaisyUI classes. See [Styling](Styling).

## Pages

Nuxt builds the route table from the files in `app/pages/`.

| Route         | File                      | What it does                                                        |
| ------------- | ------------------------- | ------------------------------------------------------------------- |
| `/`           | `pages/index.vue`         | Hero, stats, and feature cards. Shows the `message` from `/api/ping` |
| `/about`      | `pages/about.vue`         | Tech stack and project structure overview                           |
| `/list`       | `pages/list.vue`          | Lists places from placeholder data                                  |
| `/place/:id`  | `pages/place/[id].vue`    | One place with hard-coded reviews; throws a 404 for an unknown ID   |
| `/login`      | `pages/login.vue`         | Email and password form that posts to `/api/login`                  |
| `/register`   | `pages/register.vue`      | Email, name, and password form that posts to `/api/register`        |

The places pages read from `useFakePlaceDataDeletMe()`, which returns two hard-coded places. As the name says, it's
meant to go once real data exists. The login and register pages log the response to the console and don't act on it
yet. See [Authentication](Authentication).

## Layout

`app/app.vue` wraps every page in `<NuxtLayout>` and adds `<NuxtRouteAnnouncer>` for screen readers. The only layout,
`layouts/default.vue`, puts the `AppHeader` navigation in a sticky column beside the page content, with `AppFooter`
underneath.

## Components

| Component                     | Tag                      | Purpose                                                                 |
| ----------------------------- | ------------------------ | ----------------------------------------------------------------------- |
| `AppHeader.vue`               | `<AppHeader>`            | Site title and navigation links to Home, About, and List                |
| `AppFooter.vue`               | `<AppFooter>`            | Copyright line                                                          |
| `FeatureCard.vue`             | `<FeatureCard>`          | DaisyUI card with `title`, `description`, an optional `badge`, and a slot |
| `ui/Button.vue`               | `<UiButton>`             | Renders a `<NuxtLink>` when given `to`, otherwise a `<button>`          |
| `ui/Input.vue`                | `<UiInput>`              | Labelled input bound with `v-model`; `useId()` ties the label to the input |
| `places/PlaceLink.vue`        | `<PlacesPlaceLink>`      | Card-style link to `/place/:id`                                         |
| `places/RatingDisplay.vue`    | `<PlacesRatingDisplay>`  | Five stars plus the numeric rating                                      |
| `places/ReviewCard.vue`       | `<PlacesReviewCard>`     | One review: author, date, comment, rating                               |

### `UiButton` props

| Prop       | Type                                    | Notes                                    |
| ---------- | --------------------------------------- | ---------------------------------------- |
| `type`     | `"primary" \| "secondary" \| "accent"`  | Required. Picks the DaisyUI `btn-*` class |
| `isSubmit` | `boolean`                               | Sets `type="submit"` on the `<button>`   |
| `to`       | `string`                                | Turns the button into a link             |

### `UiInput` props

| Prop          | Type     | Notes                                |
| ------------- | -------- | ------------------------------------ |
| `label`       | `string` | Required                             |
| `placeholder` | `string` | Required                             |
| `type`        | `string` | Defaults to `text`                   |
| `v-model`     | `string` | Required                             |

The Playwright suite checks that each `UiInput` label points at its own input. See [Testing](Testing).

## Composables

| Composable                  | Returns                                                                       |
| --------------------------- | ----------------------------------------------------------------------------- |
| `useAppInfo()`              | `appName`, `version` (read from `package.json`), and a computed `greeting`    |
| `useFakePlaceDataDeletMe()` | The placeholder places array. Delete it once places come from the database    |

## Plugins and middleware

- **`plugins/app-init.ts`** provides `appName` app-wide, so `useNuxtApp().$appName` returns `"Affirm"`.
- **`middleware/log.global.ts`** runs on every navigation, because of the `.global` suffix, and logs the from and to paths
  in the browser console. Named middleware without `.global` must be attached to a page with
  `definePageMeta({ middleware: ["name"] })`.

## Nuxt modules

`nuxt.config.ts` enables `@nuxt/eslint`, `@nuxt/fonts`, `@nuxt/icon`, `@nuxt/image`, `@nuxt/scripts`, and
`nuxt-auth-utils`. Affirm deliberately doesn't use [Nuxt UI](https://ui.nuxt.com); DaisyUI fills that role.

Icons come from the Iconify `heroicons` and `logos` sets, which are installed as dev dependencies:

```vue
<Icon name="heroicons:bolt" size="2rem" />
```

## Read the right Nuxt docs

Nuxt 3 and Nuxt 4 differ in places, especially around the `app/` directory. Use the
[Nuxt 4 documentation](https://nuxt.com/docs/4.x) and check which version a page or blog post covers.
