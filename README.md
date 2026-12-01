# dsh-pi-signin

A one-shot terminal sign-in to a model provider, booted as a dsh profile of
its own. It obtains the stored sign-in a profile's model route authenticates
with, such as `llm-pi-ai/openai-codex` for a ChatGPT subscription, and exits.

## Provides

`@sleepymug/dsh-pi-signin/app`, which the package's `cordis.patch.yml` mounts after
dsh-base:

```
dsh pi-signin [provider]
                 sign in to the provider, openai-codex by default; a bare
                 provider means llm-pi-ai/<provider>, and <scope>/<id> names
                 any flow dsh registers
dsh pi-signin --help
                 list the sign-ins dsh registers
```

- Exit codes:
  - `0` once signed in, or for `--help`;
  - `1` when the sign-in fails or is cancelled, or there is no such flow;
  - `2` on more than one provider.

## Design

- **One attempt.** The app waits for dsh's startup to commit, since flows
  register while the tree starts, runs one attempt of `ctx.authorization`,
  and asks dsh to exit. A long-running profile must not select the bundle.
- **The terminal.** A flow's notices, its page and code, go to stderr, with
  how to forward an OAuth loopback callback when the browser is on another
  machine. Its prompts are answered from stdin, in the terminal's own echo,
  so a secret is visible while typed. Ctrl-D at a prompt declines; Ctrl-C
  aborts.
- **The credential.** The flow writes it to the dsh home's
  `.credentials.yaml`. A dsh running on the same home picks it up without a
  restart, and the provider's adapter refreshes it from then on.

## Built on

- `@deepseek-ai/dsh-authorization`'s `ctx.authorization`, for the flows.
- `@deepseek-ai/dsh-credentials`, for credential keys.
- dsh's launcher: `ctx.cmdlineArgs`, `ctx.appReady` and `ctx.appExit`.

## How it runs

Once, make the profile, which lists `@deepseek-ai/dsh-base` and
`@sleepymug/dsh-pi-signin` in its bundles:

```
dsh plugin --profile pi-signin add @sleepymug/dsh-pi-signin
```

or, from a checkout of this repository, after `pnpm install` and
`pnpm build`:

```
dsh plugin --profile pi-signin add link:<checkout>
```

Then:

```
$ dsh pi-signin
[signin] Signing in to OpenAI Codex (llm-pi-ai/openai-codex). Ctrl-D at a prompt declines; Ctrl-C aborts.
[signin] Select OpenAI Codex login method:
  1) Browser login (default)
  2) Device code login (headless)
Choice [1]:
```

## Setting a model's context limit

The sign-in only stores the credential; the profile that uses the model,
such as `web`, sets its context limit, in that profile's patch,
`~/.dsh/profiles/<profile>/cordis.patch.yml`. llm-pi-ai's catalog sizes
each model as pi-ai lists it, such as 272,000 tokens for most of the
`openai-codex` route's, which may be less than a subscription allows. A
row for `llm-pi-ai` overrides it, model by model:

```yaml
- id: llm-pi-ai
  config:
    providers:
      openai-codex:
        modelOverrides:
          gpt-6.2-sol:
            contextWindow: 1000000
          gpt-6-astra:
            contextWindow: 1000000
```

The overrides are read when dsh starts, so restart it after a change. An
id the installed catalog does not list changes nothing, without an error,
so confirm the new size in the web UI's model picker.

## Developing

```
pnpm install
pnpm build
pnpm lint
```
