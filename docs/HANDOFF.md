# Handoff — v2v-tma

## Status (2026-11-29): live thin client on the real engine
`cmd/server` embeds the Mini App and forwards `/v1/*` to the engine (`ENGINE_URL` =
v2v-demo `WEB_ADDR`); no stub since 2026-10-15. Served over HTTPS at
`https://app.pere.org.ua` since 2026-10-17 (`docs/DEPLOY.md`), `CHECKOUT=stars` on
the engine. Verified locally end to end (`WEB_DEV_AUTH=1`, `CHECKOUT=mock`): 11
topics, session, message with `ui_actions` + server cart, mock checkout; browser
smoke `minions/e2e.sh tma` in v2v-demo. **Not verified:** a real Stars payment; voice
inside the Telegram webview. While the engine runs text-only, `GET /v1/features`
hides the mic and the sound toggle.

```
 Telegram bot (v2v-bot) ─┐
 this TMA                ─┼──►  engine /v1 (v2v-demo)  ──► LLM / STT / TTS
 plain web (v2v-web)     ─┘     sessions, catalog, cart, orders, limits
```

## What lives where
| Here | In the engine (v2v-demo) |
|---|---|
| `web/` client (Telegram SDK, haptics, Web Speech, cart UI) | `initData` validation (`TMA_BOT_TOKEN`), sessions, dialogue, catalog, cart |
| static + `/v1` proxy | Stars invoice (`CHECKOUT=stars`), orders, payment confirmation |
| | per-user daily cap (`WEB_PRINCIPAL_DAILY_TURNS`) |

The bot that hosts the Mini App must be the one whose token is the engine's
`TMA_BOT_TOKEN`, and **v2v-bot** (same token) relays `pre_checkout_query` /
`successful_payment` to the engine's channel API. That is already implemented.

**Demo shop deep link:** `?startapp=shop_<slug>` (Telegram `start_param`) or `?shop=<slug>`
opens that shop's chat only (`tenantTopicFrom` in `core.mjs`, `GET /v1/topics/{id}`): no picker,
no "← Теми"; `404` / `410` show a fixed line. Browser check in v2v-demo:
`minions/e2e.sh tma-shop 'http://127.0.0.1:8085/?shop=<slug>'` (engine with `TENANTS_DIR`).

## Backlog, in order
1. ~~HTTPS~~ **done 2026-10-17** (`docs/DEPLOY.md`). The @BotFather Menu Button /
   Mini App URL is set by hand (Valentyn).
2. **First real Stars payment** (small amount), then refund to verify the whole loop —
   postponed on purpose (Valentyn: last).
3. **Voice — done, not yet verified inside Telegram.** The mic records (MediaRecorder) and posts the raw audio to the engine's `POST /v1/sessions/{id}/voice`; the sound toggle ("🔊 З озвучкою") plays the engine's spoken reply (`audio_b64`), falling back to browser SpeechSynthesis. Without MediaRecorder it falls back to Web Speech. Headless-chromium check with a fake mic passed; the Telegram webview (mic permission, autoplay) is untested.
4. **Frontend debt, what is left**: quick prompts come from the engine (Ukrainian only); no i18n of the UI strings; `themeParams` / `MainButton` unused (the theme is fixed dark). Done: Tailwind CDN → committed `web/assets/tailwind.css` (`make css` to regenerate after changing classes), `lang` from the Telegram user, `app.js` split into ES modules (`core.mjs` pure helpers, `recorder.mjs`, `app.mjs`).
5. **Client tests**: `web/test/*.test.mjs` (`node --test`) cover `core.mjs`. The DOM wiring in `app.mjs` has no tests.

## Rules for the next agent
- `make check` must pass before every commit; the repo is **public** — no tokens, no
  `.env*`, no description of an open weakness before it is fixed.
- Never add a client-supplied price or amount to any endpoint; checkout is `{}`.
- Topics without a catalog (most of them) have nothing to order: the UI shows
  "лише розмова" and no cart.
- Code and comments in English; user-facing strings may stay Ukrainian.
