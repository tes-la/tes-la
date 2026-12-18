<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Derrick: I build things, take them apart, and try to understand why they work." width="100%">
</picture>

I'm interested in the parts of software most people never see: how information moves, where it lives, what happens when a connection breaks, and what a server actually needs to know (and, more importantly, what it doesn't).

I like working close to the fundamentals: protocols, browser capabilities, security models. Most of my building time has gone into one project, on purpose, because going deep teaches me more than going wide.

I don't have everything figured out. That's rather the point.

You can find me at [tesslar@proton.me](mailto:tesslar@proton.me).

---

## Whisper

[**whisper-chat.org**](https://whisper-chat.org) is an end-to-end encrypted, ephemeral chat with voice, video and file sharing that runs entirely in the browser. There are no accounts and no history. A room is deleted when the last person leaves, when it sits idle, or when someone burns it.

It started from one question:

> *What if a conversation didn't need to become a permanent record?*

**How it works**

- **Authentication:** a shared session code is the only credential. It's stretched with PBKDF2 (200,000 iterations) and split with HKDF into a room id the server sees and an auth key it never does.
- **Key exchange:** hybrid ECDH P-256 and ML-KEM-768, so recorded traffic stays safe even if a future quantum computer breaks the classical half.
- **Messaging:** a Double Ratchet with a fresh AES-256-GCM key per message, forward secrecy, and self-healing after a compromise. Frames are padded to size buckets.
- **Verification:** both people compare 12 words out of band, which exposes anyone who got the code and joined first.
- **Calls:** WebRTC with signalling inside the ratchet, an optional relay-only mode to hide your IP, and a video-blur pipeline that fails closed, so the raw camera track is never sent.
- **Server:** a Cloudflare Worker and two Durable Objects, one per room and one global coordinator. The relay forwards opaque frames and stores no content.
- **Hardening:** a strict CSP with no third-party hosts, and SSRF-guarded link previews that are off by default.

**What it doesn't protect against**

I'd rather you hear it from me. These are in the docs too, not buried:

- **Anonymity.** The relay sees your IP while you're connected.
- **A hostile server shipping altered JavaScript.** There are no signed bundles yet.
- **A compromised device, a browser extension, or a screenshot.**
- **Someone who gets the code before your partner joins.** The verification words exist to catch this.
- **Traffic analysis.** Timing, message counts and turn-taking remain visible.

Whisper has **not had an independent security audit**. The primitives are standard, but how they're composed is custom. The [docs](https://whisper-chat.org/docs) include the full threat model, a reading order for reviewers, and a changelog of issues I found in my own review. If you want to break it, please do.

---

## Toolbox

**Languages and web:** `JavaScript` `Python` `HTML5` `CSS3`
**Cryptography:** `Web Crypto API` `ECDH` `ML-KEM-768` `Double Ratchet` `HKDF` `PBKDF2` `AES-GCM`
**Networking:** `WebRTC` `WebSockets` `HTTP`
**Infrastructure:** `Cloudflare Workers` `Durable Objects` `Hono` `Git` `Linux` `Node.js`

<sub>My preferred tool is the one that gets the job done without introducing ten new problems.</sub>

## What I'm thinking about

- Getting independent review of how Whisper's protocol is put together
- Verifiable delivery of browser crypto code, since a server can always ship different JavaScript
- Sharding Whisper's single coordinator without breaking its rate limiting

These are open problems, not finished work.
