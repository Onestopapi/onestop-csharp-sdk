# Changelog

## 0.4.0 (2026-12-14)

- Cloudflare: preserve binary request bodies while keeping UTF-8 for text.
- Cloudflare: forward the challenge image's Server-Timing header.

## 0.3.0 (2026-11-27)

- DataDome: add explicit interstitial, captcha page and captcha script URLs.
- Akamai: limit sensor examples to 6 POSTs and distinguish SBSD blocks by `t=`.
- Docs: clarify DataDome URL inputs and Kasada /tl cookies.

## 0.2.1 (2026-10-19)

### Added

- Imperva (utmvc): `await session.ImpervaUtmvcAsync(scriptUrl, script, cookies)` returns `ImpervaResponse`; its payload is the `___utmvc` cookie value. Example: `examples/<client>/imperva_utmvc.cs`.

## 0.2.0 (2026-10-20)

First NuGet release.

### Added

- Imperva (reese84): `await session.ImpervaAsync(scriptUrl, script)` returns `ImpervaResponse`. Example: `examples/<client>/imperva.cs`.

### Changed

- Akamai sensor: the pass is `_abck` containing `~0~` or the exact 17-byte `{"success": true}` reply (docs and examples).
- Kasada: each protected request sends the `x-kpsdk-h` from `mfc` and a fresh `x-kpsdk-cd` (docs and examples).
- TLS: use the newest Chrome profile the library has, and keep the User-Agent and `sec-ch-ua` on the latest Chrome (examples use Chrome 155).
- Cloudflare response maps are sent with keys in UTF-8 byte order, as the other SDKs do.
