<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shadehq-dev/.github/main/profile/shade-logo-white.svg">
    <img src="https://raw.githubusercontent.com/shadehq-dev/.github/main/profile/shade-logo-ink.svg" alt="SHADE" height="48">
  </picture>
</p>

<p align="center">
  <strong>One open-source base for your business.</strong>
</p>

---

SHADE is one open-source base for a business: its customers, bookings, orders and content in one place, with sign-in,
permissions and privacy built in. Build its website, app or tools on top, and write only what's particular to that business.

The setup belongs to the business. It runs on a server the business chooses, with no licence keys, so changing
developer or host never means starting over: the next one picks up where the last one left off. SHADE is open source under Apache-2.0, so anyone may
host it, run it and change it. Frontends in any framework read the content over the API: Astro, Next.js, Nuxt,
SvelteKit or plain HTTP. It's built in the Netherlands for Europe first and follows EU rules by design, but it runs
anywhere.

> [!NOTE]
> SHADE is young. [0.1.0-next.2](https://github.com/shadehq-dev/shade-docs/blob/main/content/7.project/3.changelog.md)
> is a pre-release, 0.1.0 isn't out yet and nothing runs in production. Work is paused for now, so there's no date for
> 0.1.0. Data formats, the API and the module SDK may still change between versions.

## Repositories

| Repository | What it is |
| --- | --- |
| `shade` | The core: API, admin app and module SDK |
| `shade-frontend` | The `@shadestack/*` frontend packages and the starter sites |
| `shade-docs` | The documentation |
| `shade-programs` | Runs an instance's own services as containers, in any language, approved from the admin |
| `shade-site` | SHADE's own website, an Astro frontend built on SHADE |
| `shade-desk` | A local development app that runs SHADE sites side by side |

### Official modules

Every official module is free and public under Apache-2.0.

| Module | What it adds |
| --- | --- |
| `website` | Pages, navigation, posts, theme, redirects and deploys, with a visual editor |
| `appointments` | Opening hours, available times on the site and bookings in the admin |
| `commerce` | Products, orders, stock and hosted checkout |
| `analytics` | Page views without cookies, of the site and of other sites |
| `error-forwarding` | Sends the errors SHADE stores to a GlitchTip or Sentry the business picks |
| `nl` | PDOK address lookup and KvK company lookup, each opt-in |
| `payments` | Payment providers, and the base for building your own |
| `forms` | Forms on the site and their submissions in the admin |
| `editorial` | Editorial workflow for content teams |
| `import` | Bringing content in from other systems |

## Help and security

Help with SHADE itself comes from the project, in the open:
[GitHub Discussions](https://github.com/shadehq-dev/shade/discussions). Help with one particular setup comes from the
developer or host who built it; anyone may set SHADE up and look after it, with no partnership or permission needed.
Please report vulnerabilities privately, to [security@shadehq.dev](mailto:security@shadehq.dev) or through GitHub's
private reporting on the repository, never in a public issue.

## How it's built

Much of SHADE's code is written with AI, and a person reviews every change. AI never touches customer data, backups
or secrets.

---

<sub>RG Digital made SHADE's name and logo and runs the project. There's no trademark claim, only one request: the
licence allows it, but please don't rebrand SHADE and sell it as your own product.</sub>
