# dsh-farm-delegation-policy

Host subagent admission limit sized for the specialist roster.

This configuration-only bundle owns one harness concern and can be added or removed without editing another plugin.

## Install

```sh
dsh plugin --profile <profile> add ./farm-delegation-policy
```

Or link it from this checkout and list `dsh-farm-delegation-policy` in `dsh.profile.bundles`.

## Generated files

- `patches/delegation.yml`
- `package.json` — manifest, DSH engine range and patch order
- `README.md`, `LICENSE`, `scripts/verify.mjs`, `.github/workflows/ci.yml`

Regenerate from the monorepo with `npm run harness:render`. Check drift with
`npm run harness:check`. A patch replaces a row's whole config, never a partial merge.

## Remove

Remove the package from the profile, or delete it from `profiles/farm-profiles.yaml` and run
the generator. No other plugin needs an edit.
