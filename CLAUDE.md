# numberbroom-mcp

## Secrets and AI
- Shared provider keys (DeepSeek, Bright Data, ElevenLabs) live once in the Cloudflare account Secrets Store (`default_secrets_store`, id `f3469f66761d4d5ab34df79a1044fe8b`). Workers bind them with `[[secrets_store_secrets]]` and read them with `await env.NAME.get()` (use the `secret()` helper). Never copy them into per-Worker secrets. This project binds none today; add a binding (binding name equal to the secret name) only when code needs the key.
- The master copy of every shared value is Doppler `shared/prd`. Local dev and scripts: `doppler run -p shared -c prd -- <command>`. Never create or read .env or .dev.vars for real values, and never put a key in code, commits or chat. Ask Cameron before changing any value in Doppler or Cloudflare.
- Project-only secrets (Stripe, OAuth, session, AWS, webhook keys) stay with this project.
- TypeSafe Jev: never call api.typesafe.ai directly or hold a TypeSafe key. Call the shared gateway (cameron-creations/ai-gateway, https://ai-gateway.beetrootpro.workers.dev) via service binding `JEV_GATEWAY` or `JEV_GATEWAY_URL` with `JEV_GATEWAY_TOKEN`; model and spend cap are set only in the gateway. Use the wire-ai-gateway skill.
- Never deploy without Cameron's OK.
