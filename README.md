# Warpkeep

**A persistent multiplayer strategy game built as a Farcaster Mini App.** Players
founded a keep, sent workers out for supplies and returned to the same settlement
the next time they opened Farcaster. The Mini App reached **35 unique users at launch**.

Development has halted. This archive preserves the published frontend. The
screenshots and engineering notes below are open to everyone, without a sign-in.

[Explore the alpha](#the-alpha) · [How persistence worked](#returning-to-the-same-keep) · [Game assets](https://github.com/0xAell/Warpkeep-Assets#readme) · [Mini App manifest](.well-known/farcaster.json)

## The alpha

<p align="center">
  <a href="images/miniapp/warpkeep-portrait-realm-alpha-0.3.43-1284x2778.png"><img src="images/miniapp/warpkeep-portrait-realm-alpha-0.3.43-1284x2778.png" width="31%" alt="The shared realm in the Farcaster Mini App"></a>
  <a href="images/miniapp/warpkeep-portrait-resource-alpha-0.3.43-1284x2778.png"><img src="images/miniapp/warpkeep-portrait-resource-alpha-0.3.43-1284x2778.png" width="31%" alt="A wheat farm with one worker ready to gather food"></a>
  <a href="images/miniapp/warpkeep-portrait-worker-alpha-0.3.43-1284x2778.png"><img src="images/miniapp/warpkeep-portrait-worker-alpha-0.3.43-1284x2778.png" width="31%" alt="The worker view in Warpkeep"></a>
</p>

Look at the wheat farm in the middle. One worker is on the road to a wood
site, one is heading home and another is gathering gold. Only the last
worker is free. Keeping the busy workers visible helped explain why the
player could send just one.

## Returning to the same keep

The hard part was making a short visit on a phone fit a world that kept
running after the player left.

- **Identity.** Cloudflare Workers verified the Farcaster sign-in so the
  game could reconnect a returning player to their settlement.
- **Shared decisions.** A tap on the farm requested an assignment.
  SpacetimeDB checked the worker and site before committing the change.
- **Time away.** The server calculated resource collection using its own
  clock. A player could close the Mini App and return later without keeping
  a timer running on the phone.

The [asset archive](https://github.com/0xAell/Warpkeep-Assets#readme) includes
later design studies as well as artwork from the alpha. The development
source is private. This frontend alone cannot run the multiplayer service.

## Release record

<details>
<summary>Alpha 0.3.43 · Build history and verification</summary>

The archived Alpha 0.3.43 payload was built from signed private source commit
`5f77c3cec555823fd52b73c90080032867fc2ed4`. It retains the bounded
browser clock-lag repair and now gives specific, privacy-safe QR sign-in
feedback for invalid or expired requests, network or timeout failures, bridge
configuration, rejected or throttled exchanges, service unavailability, and
invalid session responses. It replaces the misleading generic rejection label
without changing the bridge protocol, session expiry, or gameplay rules. A
successful owner sign-in still requires a fresh phone-approved check. The
source passed focused authentication tests, TypeScript, runtime asset checks,
Pages release configuration checks, Mini App verification, and file-size
policy. The reviewed build's `index.html` SHA-256 is
`18658055f4fa1c2376fae34d9d34e400c4bb308f922de48aaeb604a1de0c3a4d`;
`404.html` is byte-for-byte identical for single-page app routing.

The original restored Alpha 0.3.43 build came from private source
`f39d57c8622077e6543a16e5610d0e4ec73910da`. Its rebuilt `index.html`
matched the last successful old production deployment. The complete historical
Pages artifact had expired, so that match never established byte-for-byte
identity for every old asset. The restoration was published in
[`3e9170f`](https://github.com/0xAell/Warpkeep-Live/commit/3e9170fdc14e5b73083db7dd381de77236d4f06c).

`CNAME` binds the site to the apex domain and `.nojekyll` serves the built files
as-is. This repository contains no private source, credentials, or unpublished
0.4 build. A future release needs its own reviewed source, generated build,
backend, deployment, and player-session checks.

</details>

## Credits and licensing

The public legal texts, notices, and license inventory came byte-for-byte from
the restored source and are unchanged by this auth hotfix. The licensing and
asset-provenance guides retain source classifications while identifying records
that remain in the private development repository. Warpkeep-authored software
follows [Apache-2.0](LICENSE); confirmed project-owned creative work follows
[CC BY 4.0](LICENSE-CC-BY-4.0). Third-party and unresolved-rights material
retains its own terms. The
[provenance-required classification](licenses/LicenseRef-Warpkeep-Provenance-Required.txt)
is not a license grant. See [licensing](LICENSING.md),
[asset provenance](ASSETS-LICENSE.md), the
[license inventory](docs/legal/license-inventory.md), [notices](NOTICE), and
[trademark scope](TRADEMARKS.md) before reuse.
