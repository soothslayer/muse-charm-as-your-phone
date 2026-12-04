# Muse Charm as Your Phone — Setup Guide

A practical setup for using a Muse Charm as a voice-first front end to Muse,
with a Mac mini at home doing the heavy lifting: reading texts and email,
browsing the web, and filling logins — so you can leave your phone in your pocket.

This is a *guide*, not a turnkey installer. Every home setup is different,
and the pieces below are glued together with your own accounts, so read
each section before you copy it.

> **Status:** phone calls are the one thing not solved here yet.
> Everything else below is what I actually use day to day.

## What this does

- Wake up, ask the Charm for a morning briefing: news from your favourite
  subreddits, important emails, and texts you need to reply to.
- Reply to texts and emails by voice, without pulling out your phone.
- Ask Muse to do something on the web. It tries its own browser first;
  if a site blocks it, it falls back to Chrome on the Mac mini.
- If a login is needed on the web, it fills it from 1Password — never
  from a password pasted into chat.

## What it doesn't do (yet)

- Phone calls. The Charm can make calls in some setups, but a full
  phone-replacement calling flow is not part of this guide.
- Anything that needs your phone's screen. The iPhone-control fallback
  is an idea, not a finished piece.

## Architecture

```
Muse Charm (voice, push-to-talk)
        |
        v
Muse agent (your Muse — desktop / mobile / web, all in sync)
        |
        +-- BlueBubbles API on Mac mini  -->  iMessage / SMS
        +-- Email connector               -->  read / reply to email
        +-- Muse's own browser            -->  web tasks
        +-- Chrome on Mac mini (CDP)      -->  web fallback when blocked
        +-- 1Password MCP                 -->  fill logins, scoped vault only
```

The Charm is the microphone and speaker. The agent and the Mac mini
are where the work happens.

## Prerequisites

- A Mac mini (or any always-on Mac) at home
- An iPhone, with iMessage set up
- A Muse account, and a Muse Charm (or just the Muse app to start)
- A 1Password account
- A BlueBubbles server (see below)

No credentials go in this repo. Anywhere you see `<TOKEN>` or
`<YOUR-...>` below, substitute your own value and keep it out of git.

## 1. BlueBubbles — texts from the Mac mini

BlueBubbles runs on the Mac mini and exposes iMessage / SMS over a
local API, so the agent can read messages and send replies on your behalf.

1. Install BlueBubbles Server on the Mac mini and pair it with your iPhone.
2. Confirm it can see your messages in its own UI first.
3. Give your Muse agent the BlueBubbles API address and key
   (as a secret / environment value, never committed to git).
4. Start read-only: ask Muse to *summarise* unread texts before you let
   it send anything. Sending in your name should be an explicit,
   per-message approval until you trust the flow.

Security notes:

- Keep the BlueBubbles server on your home network / tailnet only.
  Do not expose it to the public internet.
- Treat anything sent through it as sent by you. Preview before sending.

## 2. Email — briefings and replies

Connect your email to Muse through its normal email connector
(Gmail in my case). The morning briefing flow is:

1. Unread / important emails, summarised.
2. Draft replies for the ones that need an answer.
3. You approve a reply before it is sent.

Same rule as texts: drafts first, sends only on your word.

## 3. Morning briefing — Reddit + email + texts

This is a prompt / routine, not a separate app:

> "Give me a morning briefing: summarise my favourite subreddits,
> summarise important unread emails, and list texts I need to reply to."

Tune the subreddit list and what counts as "important" in your
agent's instructions. Keep it short — a briefing you won't listen to
is worse than no briefing.

## 4. Web fallback — Chrome on the Mac mini (CDP)

Muse's own browser handles most web tasks. Some sites block agent
browsers, so the fallback is a real Chrome on the Mac mini, driven
over the Chrome DevTools Protocol (CDP):

1. Launch a dedicated Chrome profile on the mini with remote debugging
   enabled, bound to localhost only (e.g. port 9222).
2. Expose it to your agent only over your private network / SSH tunnel
   — never directly to the internet.
3. The agent drives that Chrome for the blocked site, then reports back.

If you use Tailscale, serve the CDP port tailnet-only. If you use SSH,
forward a local port to the mini. Either way, localhost-only on the mini
is the point.

## 5. Logins — 1Password MCP (fill only)

When the web fallback needs a login, the agent fills it from 1Password
via its MCP server. The safe way to set this up:

1. Create a **separate shared vault** (e.g. "Agent Logins") for only
   the logins the agent is allowed to use.
2. Create a 1Password **service account** with read-only access to
   that vault only — no unlock prompt, scoped and revocable.
3. Point the 1Password MCP at that service account.
4. Rule: **fill only, do not submit** unless you explicitly say so.
   One-time MFA codes stay human-supplied — you read the code, the
   agent enters it.

Never put a 1Password token, master password, or any credential in
this repo, in chat logs, or in a screenshot you share.

## 6. The Charm itself

1. Set the Charm up in the Muse app, on Wi-Fi.
2. If it offers a cellular plan during setup, **skip it** unless you
   want the cellular clock to start — the free year is tied to
   activation, and terms say the plan is not transferable to another
   Meta account, so think twice before activating it under an account
   you later plan to move it from.
3. In the app, check the plan still shows as *not activated* while
   you are testing on Wi-Fi. If it shows active or a start date, stop
   and don't reset the device yet.

## A second use case: a companion / second brain

The same setup works as a companion for someone who benefits from
being talked through their day hands-free — e.g. an older relative:

- "What did we talk about yesterday?"
- "What do I need to do today?"
- "What's left to do, and what's next?"

Memory, reminders, and a calm voice that can recall what was said
before are the point here, not automation for its own sake. Set the
Charm up under *their* account if it is theirs, and test on Wi-Fi
only until you are sure about the cellular plan (see section 6).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Muse can't see texts | BlueBubbles server running? iPhone paired? API key correct? |
| A site blocks Muse's browser | Try the Mac mini Chrome fallback (section 4) |
| Login won't fill | Is the login in the scoped "Agent Logins" vault? Service account still valid? |
| Charm shows cellular as active | Stop, don't reset yet — check the plan status in the app first |

## Disclaimer

This is a personal setup guide, shared as-is. It touches your
messages, email, and passwords, so understand each piece before you
turn it on, keep secrets out of git, and don't expose any of these
services to the public internet.
