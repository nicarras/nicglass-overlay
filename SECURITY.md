# Security Policy

## Supported versions

This is a personal, fan-made project. Only the most recent release receives fixes;
there are no long-term support branches.

## Reporting a vulnerability

Please report security issues **privately** — not in a public issue.

Use GitHub's **[private vulnerability reporting](../../security/advisories/new)**
(the repository's *Security* tab → *Report a vulnerability*). Testers on the
community Discord can also send the maintainer a **direct message** instead (there
is no public invite link). Include what you found, how to reproduce it, and the
release tag affected. Please do not attach raw `Game.log` files — share only the
specific lines needed.

You'll get an acknowledgement as soon as the maintainer sees it. As a personal
project maintained in spare time, response times are best-effort.

## Scope

The overlay is a local desktop application. A few things worth knowing when assessing
its attack surface:

- It **reads** the log files Star Citizen writes to disk. It does not inject code,
  hook the game process, read game memory, or automate input.
- It serves the widget pages over a **localhost** HTTP/SSE server bound to the local
  machine.
- Optional cloud sync of market price observations authenticates via Sigil OIDC →
  Amazon Cognito → short-lived STS credentials → DynamoDB. There are no long-lived
  cloud keys in the client; the persistent secret for it (a Sigil refresh token) is stored
  encrypted at rest, outside the state directory.

- Optional **Discord mute and deafen** (touch panel only, off until the player allows it in Discord) talks to the
  Discord app on the same PC through Discord's documented local connection. It uses PKCE with no client secret. Its
  refresh token is stored the same way as the Sigil one; the access token stays in memory.

- Optional **diagnostic log sharing** (off by default in public releases) uploads log
  files with the same short-lived credentials. A Lambda verifies the caller's Sigil
  token and hands back a presigned upload that can only write under that caller's
  own folder; the client has no direct storage permission and cannot read anything
  back. Machine details (PC name, network addresses, Windows user name, home folder)
  and any screen text the overlay read but could not recognise are removed on the
  client before upload. The bucket is private, encrypted at rest,
  TLS-only, and deletes uploads after 90 days. What is sent is listed in the
  README's *Diagnostic logs* section.

- Optional **career sync** (off by default) copies play-session records to a private
  table that only two Lambdas can access. The one that writes takes the player's identity from the
  verified Sigil token, never from the request, and refuses any field it does not know.
  The website reads the same records back with its own sign-in, which it keeps in memory
  only. Profiles are private unless the player turns on a share link on the website. The
  second Lambda serves those links without a sign-in: it can only read, checks that the link
  is still on at every visit, and removes what the player chose not to show.
  A player can delete everything from the overlay or the website. What is sent is
  listed in the README's *Your career online* section.

- Optional **journal sync** (off by default, separate from career sync) keeps the journal and the player's plans the
  same in the overlay and in that table. They are never part of a shared profile: the public Lambda reads only session
  records.

The purchase ledger stays on the local machine by design and is not uploaded. Neither is the
journal or the session history unless its own sync is on. Raw log files leave the machine only through
diagnostic log sharing, above.
