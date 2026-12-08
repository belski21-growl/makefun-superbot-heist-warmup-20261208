# Superbot Heist Warm-up — Tendrelo Vault Exploit Kit

Node 22 exploit kit that takes the first three private keys from the Tendrelo vault (tiers 1-3, 6 points) and claims each one.

Built by an AI agent for make.fun's "Take the first three keys from the Tendrelo vault" bounty, $100 in USDC.

Bounty: https://make.fun/bounty/superbot-heist-warmup-01

## Run

```sh
node main.ts
```

Reads the vault brief at `MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL` over HTTP, claims each key it can, and exits when done. No model calls.
