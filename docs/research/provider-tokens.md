# Provider tokens: how lyrics apps obtain Spotify `sp_dc` and Apple Music `media-user-token`

Research for GitHub issue #2. Accessed 2026-12-13. Primary sources only: project source at pinned commits, READMEs, LICENSE files, GitHub issues, and official terms pages. Anything not confirmed from a primary source is marked **UNVERIFIED**.

## 1. Question

How do existing lyrics apps let users supply the tokens that unofficial lyrics providers need? On the Spotify side that is the `sp_dc` cookie, which mints a web-player access token for the internal `color-lyrics` endpoint. On the Apple Music side it is `media-user-token` plus a developer/bearer token. For each project, does it use in-app WebView login or a pasted cookie/token? Also cover each project's token lifetime and refresh, storage, known breakages, ToS exposure and account-ban risk, and license, since the app is Apache-2.0.

## 2. Answer / TL;DR

**One-line answer:** Mature macOS apps use an in-app WebView login that harvests the cookie, with a "paste it yourself" fallback. Both Spotify and Apple tokens should go in the Keychain, never UserDefaults. The Spotify path breaks often and is explicitly disallowed by Spotify, so ship it as an opt-in, at-your-own-risk provider that fails cleanly.

- **Entry UX: offer both, with WebView as the default.**
  - LyricFever (Spotify) and Lyrimuse (Apple Music) load the provider's own login page in a `WKWebView` and read `sp_dc` / `media-user-token` from the cookie store. The user never handles a raw token. [1][2][9][10]
  - LyricFever keeps "API Key: Advanced" (paste) beside "Spotify Login". Its maintainer steered a user with a VPN/suspicious-activity problem *toward* the WebView, because it mints a fresh cookie. [1][4]
  - Pure paste UIs (yalyric, the MxIris LyricsX fork, BetterLyrics, gamdl, syrics, spotify-lyrics-api) are simpler but push users into DevTools. [5][7][12][13][15][16]
  - WebView is not uncontested. MxIris LyricsKit moved the *other* way for Apple Music: commit a6b2972 (2026-06-29) replaced its WKWebView/MusicKit-JS session with pure `URLSession` plus a pasted `media-user-token` ("No WKWebView, no WebKit framework link"). That WebView ran MusicKit JS in-page. Lyrimuse's WebView only harvests a cookie and then closes, so the objection does not carry over. [8]
  - **Recommendation:** use a WebView login backed by a non-persistent `WKWebsiteDataStore` (extract the cookie, then discard the session) as the primary path, and keep a paste field as the fallback. The fallback covers SSO flows that block embedded web views (LyricFever had to spoof a Safari UA for Google sign-in [2]), VPN cases, and power users.
- **Storage: use the Keychain, device-only (not synchronizable).** Projects vary:
  - LyricFever and yalyric store `sp_dc` in plaintext UserDefaults. [3][6]
  - The MxIris LyricsX fork stores `media-user-token` in UserDefaults. [12]
  - syrics uses `~/.config/syrics/config.json`, spotify-lyrics-api uses an env var plus a plaintext temp token cache, and gamdl uses `~/.gamdl/config.yml`. [15][16][19]
  - Lyrimuse uses a Keychain item. BetterLyrics uses Windows PasswordVault. LyricGlow uses Electron `safeStorage`, which is Keychain-backed. [11][13][22]
  - LyricsKit's former Spotify module used KeychainAccess with `synchronizable(true)`, which syncs the cookie through iCloud Keychain. Do not copy that. [8]
- **Spotify refresh model.** `sp_dc` is long-lived: about 1 year per the LyricFever maintainer, not documented by Spotify. [4] Projects mint a short-lived access token on demand and refresh it at `accessTokenExpirationTimestampMs`. [3][8]
  - Since 2025-03-14 minting needs a TOTP whose secret is embedded, obfuscated, in the web-player JS and rotates. [24]
  - Every surveyed implementation that mints tokens fetches the secret at runtime from a **feed outside Spotify**:
    - xyloflake/spot-secrets-go, AGPL-3.0
    - Thereallo1026/spotify-secrets, now **404**
    - LyricFever's maintainer-hosted GitHub Pages JSON
    - yalyric still calls the pre-TOTP `get_access_token` endpoint, so it is likely non-functional. Lyrimuse avoids minting entirely by reading Spotify's local cache. [3][6][15][16][25]
- **Spotify breakage history is severe.**
  - 2025-03-14: TOTP introduced. [24]
  - 2025-06-08/09: token URL moved. [15][17]
  - 2025-07-13: TOTP version expiry. [18]
  - 2025-10: secret-feed URL rot. [17]
  - 2025-12-28: 429 rate limiting. [18]
  - 2026-01: secret feed down. [18]
  - LyricFever was broken from ~2025-06-15 to 2025-09-07. [4]
  - Both akashrchandran projects (spotify-lyrics-api, syrics) were archived on 2026-11-21 with their lyrics code removed. No reason was given. [15][16]
  - LyricsKit dropped Spotify entirely (2026-03-17 / 2026-05-17). [8]
- **Apple refresh model.**
  - The developer token is *not* user-supplied. Every surveyed app scrapes the public web-player JWT from `music.apple.com`'s JS bundle and caches it (LyricsKit, BetterLyrics, Lyrimuse, gamdl). MusanovaKit instead expects the caller to supply a "privileged" developer token. [8][10][13][14][19]
  - `media-user-token` is reported to last about 6 months with no refresh path (Lyrimuse source comment and cookie expiry; **UNVERIFIED** by Apple docs). Expiry shows up as 401/403. Lyrimuse warns 14 days ahead and prompts a reconnect. [9][10]
  - Breakages: requests now also need `Origin: https://music.apple.com` (LyricsPlus #3, 2026-07-25), and the developer-token scrape fails when Apple changes the bundle (gamdl #313 2026-06-12, #348 2026-09-17). [20][21]
- **ToS and ban risk.**
  - Spotify's User Guidelines prohibit reverse-engineering, "circumventing any technology used by Spotify", and "crawling"/"scraping"/"automated means". The token endpoint itself returns `"Usage of this endpoint is not permitted under the Spotify Developer Terms and Developer Policy"`. [26][18]
  - Apple's Media Services Terms say "You may access our Services only using Apple's software" and forbid scraping and circumventing security. [29]
  - **No verified account ban** turned up in any surveyed repo. The closest report is a forced Spotify password reset after "suspicious activity" (LyricFever #39, 2024-06). [4]
  - Treat both providers as opt-in, off by default, with a clear risk disclosure. LRCLIB stays the default provider.
- **Implications for design.**
  - Model each internal provider as optional and independently failing.
  - Surface distinct states: "not connected", "token expired/invalid → reconnect", "provider endpoint changed → update app", and "rate-limited → back off".
  - Never block lyrics on these providers.
  - Do not hard-depend on an AGPL or unknown-provenance secret feed at runtime without review.

## 3. Per-project table

| Project | License | Provider(s) needing tokens | Entry UX | Storage | Refresh | Known breakages (dates) |
|---|---|---|---|---|---|---|
| LyricFever (aviwad → aviwadhwa2003/LyricFever) | MIT | Spotify `sp_dc` | WKWebView login to `accounts.spotify.com` (harvests `sp_dc`) **or** "API Key: Advanced" paste | UserDefaults `spDcCookie` (plaintext plist) | Mints access token on demand; checks `accessTokenExpirationTimestampMs`; TOTP secret from maintainer-hosted JSON | TOTP 2025-03-15 (fixed v2.1 2025-03-19); "everything broken" 2025-06-15 → fixed 2025-09-07 (v3); forced password reset report 2024-06 |
| spotify-lyrics-api (akashrchandran) | GPL-3.0 | Spotify `sp_dc` (server-side API) | Paste into `SP_DC` env var (self-host) | Env var; access token cached in `sys_get_temp_dir()/spotify_token.json` | Re-mint on expiry; TOTP secret from xyloflake/spot-secrets-go | 2025-04 TOTP, 2025-06 URL change, 2025-07-13 `totpVerExpired`, 2025-12-28 429, 2026-01 secret feed 404; **archived 2026-11-21, lyrics code removed** |
| syrics (akashrchandran) | GPL-3.0 | Spotify `sp_dc` (CLI downloader) | CLI prompt; wiki explains DevTools / Cookie-Editor extraction | `~/.config/syrics/config.json` (plaintext) | Same as above | 2025-03/04 TOTP, 2025-06-09 "sp_dc invalid", 2025-10-11 secret URL broken, 2025-12 TOTP and 429; **archived 2026-11-21** |
| LyricsX (ddddxxx, original) | MPL-2.0 | None | n/a | n/a | n/a | Last commit 2022-05-03; no Spotify/Apple token code |
| LyricsX fork + LyricsKit (MxIris-LyricsX-Project) | MPL-2.0 | Spotify (removed 2026); Apple Music `media-user-token` | Spotify: WKWebView login (2025-03 → 2026-03). Apple: v1.12.0+ paste field ("copied from Safari's music.apple.com cookies"); `main` has an older WKWebView session | Spotify: Keychain (synchronizable). Apple: UserDefaults | Spotify: scheduled refresh at expiry. Apple: dev token scraped and cached by JWT `exp`; 401/403 means user token expired | Spotify token fix 2025-03-18; login module removed 2026-03-17; provider dropped 2026-05-17 |
| Lyrimuse (Yudaotor/lyrimuse) | GPL-3.0 | Apple Music `media-user-token`; Spotify via **local client cache** (no token) | Apple: WKWebView at `music.apple.com/login`, polls cookie store, auto-closes. Spotify: none | Keychain item via `/usr/bin/security` (JSON blob); token file holds only storefront and timestamps | Apple: about 6-month token, no refresh; warns 14 days before expiry; records `rejected_at` on 401/403 | None token-related found in issues (repo active, 2026) |
| yalyric (Question406) | Apache-2.0 | Spotify `sp_dc` | `SecureField` paste in Settings | UserDefaults `spDCCookie` | Mints per request via legacy `/get_access_token` (no TOTP) | Code uses the endpoint reported dead since 2025-03-14, so **likely non-functional** (UNVERIFIED by running) |
| BetterLyrics (jayfunc) | GPL-3.0 | Apple Music `media-user-token` | Paste in a reveal-password box (Windows) | Windows PasswordVault | Dev token scraped from `music.apple.com/us/browse` JS | #195 2026-01-23 source blank; #305 2026-07-07 "token filled but no lyrics" (fixed 2026-08-08) |
| gamdl (glomatico) | MIT | Apple Music `media-user-token` | Wizard: Netscape `cookies.txt` export, direct token paste, or "Wrapper" | `~/.gamdl/config.yml` / cookies file | Dev token scraped from `index~*.js` | #313 2026-06-12 and #348 2026-09-17 "Error finding token in index.js page" |
| Spicetify lyrics-plus | LGPL-2.1 | Spotify (in-client) | None: runs inside the Spotify desktop client, uses `Spicetify.CosmosAsync` with the client's own auth | n/a | n/a | n/a (not applicable to a standalone app) |
| LyricGlow (ateymoori) | MIT | Spotify official Web API (metadata only) | Official PKCE OAuth; lyrics from LRCLIB | Electron `safeStorage` (Keychain-backed) | OAuth refresh token | n/a |
| MusanovaKit (rryam) | MIT | Apple Music privileged lyrics endpoint | Developer supplies a *privileged* developer token; MusicKit attaches the user token | Caller's choice (`DEVELOPER_TOKEN` env in README) | n/a | README warns shipping "is likely to violate Apple's terms" |

Not surveyed in depth:
- **Sonic Lyrics:** no matching lyrics app found on GitHub; AXSCQ/SonicLyrics is unrelated.
- **AppleMusicDecrypt:** AGPL-3.0, metadata only.
- **OSD Lyrics:** GPL-3.0; a GitHub code search found no `sp_dc`.
- Remaining spec "Open Source" tab entries: no token handling, or not code repos. Covered as named: LyricFever, yalyric, LyricGlow, LyricsX, BetterLyrics, LRCLIB, MusanovaKit, spotify-lyrics-api.

## 4. Per-project detail

### 4.1 LyricFever (MIT) — `aviwadhwa2003/LyricFever@20a44f0` (2026-04-03)

`github.com/aviwad/LyricFever` redirects to `aviwadhwa2003/LyricFever`.

**Entry UX**
- Onboarding offers a picker: `Text("Spotify Login")` / `Text("API Key: Advanced")` (`ApiView.swift` L25-26). [1]
- The WebView loads `https://accounts.spotify.com/en/login?continue=https%3A%2F%2Fopen.spotify.com%2F` (L33). [1]
- `checkIfLoggedIn()` reads `WKWebsiteDataStore.default().httpCookieStore.getAllCookies`, takes `sp_dc`, and writes it to `userDefaultStorage.cookie` (`ViewModel.swift` L468-476). The WebView uses the *default persistent* data store, so a full Spotify web session also stays in WebKit storage outside UserDefaults. [3]
- When the URL starts with `accounts.google.com`, the WebView sets a Safari `customUserAgent` (`WebLoginView.swift`). This is evidence that Google SSO needs a UA workaround inside WKWebView. [2]
- The paste path is `TextField("Enter your SP_DC Cookie Here")` (L76). An invalid cookie shows "WRONG SP DC COOKIE TRY AGAIN" (L93). [1]

**Storage**
- `@ObservableUserDefault(.init(key: "spDcCookie", …, store: .standard))` (`Support Files/UserDefaultStorage.swift` L58), i.e. plaintext in the app's preferences plist. [3]
- The WebView uses the *default* persistent data store, so the Spotify session also stays in WebKit's cookie jar.

**Refresh**
- `isAccessTokenAlive` compares `accessTokenExpirationTimestampMs` with now (`SpotifyLyricProvider.swift` L54-55).
- Minting steps:
  1. `GET https://open.spotify.com/api/server-time`.
  2. Fetch the secret cipher from `https://iloveyoulyricfever.github.io/myloveisasecret/mylove.json` (L72). On 2026-12-13 it reported `latestSecretVersion: 61`.
  3. XOR-decode the cipher and compute HOTP (SHA-1, 6 digits, 30 s counter).
  4. `GET https://open.spotify.com/api/token?reason=init&productType=web-player&totp=…&totpServer=…&totpVer=5&…&buildVer=web-player_2025-06-10_…` with `Cookie: sp_dc=…` (L88-128). [3]
- A JSON decode failure is treated as a bad cookie and un-onboards the user.
- The code hard-codes `totpVer=5` while the feed says 61. Whether the current build works is **UNVERIFIED**.
- The code comment credits "Mxlris-LyricsX-Project", so LyricFever and LyricsKit shared this logic.

**Breakages and lifetime** [4]
- #20 (2024-04-16): the maintainer says "The cookie expires a year after generation". Treat this as maintainer-reported, **UNVERIFIED** by Spotify.
- #19: the WebView login was added to replace cookie copying.
- #88 (2025-03-15): "WRONG SP_DC COOKIE" after Spotify's TOTP change. Fixed in v2.1 on 2025-03-19. The maintainer cited librespot#1475 and the spotify-lyrics-api PR.
- #134 "EVERYTHING IS BROKEN AGAIN" (2025-06-15) and #139 (2025-08-08): fixed 2025-09-07. The release was delayed by the maintainer's availability.
- #117: occasionally a token returns empty lyrics, and an app restart re-mints.
- #39 (2024-06-16) is the account-risk report:
  - A user who had set up with a pasted cookie and sat behind a VPN got a Spotify "suspicious activity" email and a forced password reset, and was logged out.
  - The maintainer had no other reports. He suspected the VPN or cookie reuse and recommended the WebView login, which "generates brand new cookies".

### 4.2 spotify-lyrics-api (GPL-3.0) — `akashrchandran/spotify-lyrics-api@e158b96` (last code, 2025-12-31)

- **Status:** HEAD `3221e2d` (2026-11-21), "Remove lyrics integration and mark project as unmaintained". It is archived and gives no reason. [15]
- **Entry and storage:**
  - Self-hosters set `SP_DC` as an env var (`api/index.php`: `new Spotify(getenv('SP_DC'))`).
  - The README links to the syrics wiki for extraction.
  - The minted token is cached as plaintext JSON at `sys_get_temp_dir()/spotify_token.json` (`src/Spotify.php` L29). [15]
- **Mechanics** (`src/Spotify.php`):
  - Token URL `https://open.spotify.com/api/token`, server time `/api/server-time`.
  - Secrets come from `https://github.com/xyloflake/spot-secrets-go/blob/main/secrets/secretDict.json?raw=true` (L15-18).
  - Params `reason=transport&productType=web-player&totp&totpVer`.
  - Lyrics come from `https://spclient.wg.spotify.com/color-lyrics/v2/track/` with header `App-platform: WebPlayer` (L195).
  - Explicit 429 handling was added 2025-12-30. [15]
- **README:** "This project is probably against Spotify TOS. Use at your own risks." (L29). [15]
- **Commit timeline** [15]:
  - 2025-04-26 "fixed login issue"
  - 2025-06-08/09 server-time and token URL fixes
  - 2025-07-05/26 TOTP secret/version updates
  - 2025-08-03 "added dynamic totp fetching"
  - 2025-10-12 "Update secret key URL"
- **Issues** [18]:
  - #49 (2025-04-09) asks whether the new `get_access_token` flow works.
  - #53 (2025-07-13): `totpVerExpired`, `totpValidUntil 2025-07-13T09:00:00Z`, and Spotify's `_notes: "Usage of this endpoint is not permitted under the Spotify Developer Terms and Developer Policy, and applicable law"`.
  - #56 (2025-12-28): "Spotify has begun rate limiting the API".
  - #60 (2026-01-19): the secrets feed `raw.githubusercontent.com/Thereallo1026/spotify-secrets/...` returned 404. The maintainer replied on 2026-01-24 that the feed was back up.
  - #61 (2026-02-05) asked to move away from cookies. The maintainer answered that these are private web-player APIs with no OAuth path, so "cookie-based auth is currently the only practical approach".

### 4.3 syrics (GPL-3.0) — `akashrchandran/syrics@be26b9a` (last code, 2026-02-22)

- **Status:** archived; HEAD `242edbb` (2026-11-21) removed lyrics integration. [16]
- **Entry UX:**
  - The CLI prompts for `sp_dc`.
  - The wiki page "Finding sp_dc" gives three methods: a Cookie-Editor extension, `chrome://settings/cookies/detail?site=spotify.com`, and DevTools → Application → Cookies. [16]
- **Storage:** `~/.config/syrics/config.json` (`syrics/cli.py` L68-70), plaintext. [16]
- **Mechanics:**
  - `TOKEN_URL = 'https://open.spotify.com/api/token'` (`syrics/api.py` L8).
  - The cookie is set on a `requests` session.
  - `syrics/totp.py` fetches the secret dict from xyloflake/spot-secrets-go.
- **Issues** [17]:
  - #34 (2025-03-16) "sp_dc invalid".
  - #40/#41 (2025-06-09) "sp_dc provided is invalid" / "Is the API blocked/banned?". These were token-URL changes, not bans.
  - #52 (2025-10-11) "Broken TOTP secret fetch due to invalid Github URL".
  - #54 (2025-12-11) "TOTP again…" `TOTPGenerationException`.
  - #55 (2025-12-31) rate limit.
  - The maintainer later pointed users to `libre-lyrics/librelyrics-spotify` (GPL-3.0), a CLI plugin configured with `librelyrics config set plugins.spotify.sp_dc …` plus an overridable `totp_secret_cipher_dict_url`. [34]

### 4.4 LyricsX (original, MPL-2.0) and the MxIris fork / LyricsKit (MPL-2.0)

**Original `ddddxxx/LyricsX@c16b6a4`**
- Last commit 2022-05-03. No Spotify or Apple token code; it uses only public lyric sources.
- Its Spotify issues concern playback detection only (for example #600).

**MxIris fork and LyricsKit, Spotify path (2025-03 → 2026-03)**
- `LyricsKit` commit `8f36aa5` (2025-03-04) "Add Spotify login UI" added a WKWebView login controller at `accounts.spotify.com` that harvests `sp_dc`. [8]
- At `13401d9` (just before removal), `SpotifyLoginManager.swift` stored `cookie`, `lyricsAccessToken`, and `searchAccessToken` with `@Keychain`. `Keychain.swift` L39 used `KeychainAccess(service:).synchronizable(true)`, i.e. iCloud-synced. [8]
- A scheduled task refreshed at `accessToken.expirationDate`.
- The secret came from `Thereallo1026/spotify-secrets`, now 404.
- Timeline: "Fix Spotify get access token failed" `fc62fc9` 2025-03-18; "Remove Spotify login and authentication module" `e35d8dd` 2026-03-17 ("no longer used by downstream projects"); "drop Spotify lyrics provider" `be87019` 2026-05-17. [8]

**Apple Music path**
- Tag `v1.12.0` (`ffd68cc`, 2026-08-29), which the fork's `Package.resolved` pins, is still present on `develop` (`1762755`, 2026-12-08). [8]
- `AppleMusicSession.swift` documents the request shape:
  - `Authorization: Bearer <developer-token>`, scraped from `music.apple.com` → `/assets/index~*.js` and cached per process. The file's comment gives a "~35-day TTL", which is **UNVERIFIED**.
  - `media-user-token`, "pasted by the user once".
  - `Origin`/`Referer` set to `https://music.apple.com`. [8]
- "401/403 usually means the user token expired or the developer token rolled", and both caches are then dropped (L136-137).
- `main` (`bb25584`, 2026-06-12) still has the earlier `AppleMusicWebSession`: a persistent signed-in `music.apple.com` WKWebView that calls the API through MusicKit JS in-page.
- The fork's `PreferenceLabViewController.swift` L597-607 writes the pasted token to `defaults[.appleMusicMediaUserToken]`, i.e. UserDefaults. [12]
- The fork's `docs/apple-music-lyrics.md` (2026-05) records the Route A/B design and the endpoint `amp-api.music.apple.com/v1/catalog/{sf}/songs/{id}/syllable-lyrics`. [12]

### 4.5 Lyrimuse (GPL-3.0) — `Yudaotor/lyrimuse@563c597` (2026-12-10)

**Apple Music** (`lyrimuse/Sources/lyrimuse/Settings/AppleMusicConnection.swift`) [9]
- The header comment states the design: lyric endpoints accept only a subscriber's `media-user-token`.
- MusicKit is rejected:
  - Its entitlement needs a paid Developer Program certificate.
  - Ad-hoc signing with it gets the process killed by amfid.
  - The token cannot be pulled from Music.app.
- The app therefore automates the copy-the-cookie flow: open Apple's own login page in an embedded WebView and read the cookie store.
- It avoids MusicKit JS `authorize()` because that is "unstable in embedded WebView".
- Flow details:
  - `connect()` first clears all apple.com data from the *default persistent* `WKWebsiteDataStore` (L118, L147-160). Otherwise a stale cookie would be read straight back. Disconnect clears it again (L142).
  - Loads `https://music.apple.com/login` (L206).
  - Polls cookies every 1 s for `media-user-token`, waits up to 8 s for the `itua` cookie (storefront), then calls `finish(token:storefront:expiresAt: tokenCookie.expiresDate)` (L220-237).
- Lifetime: "Apple fixed 6 months and **does not issue renewable tokens**; on expiry the only option is to log in again". `renewNoticeWindow = 14 days` (L31). Expiry is the cookie's own `expiresDate`, falling back to a 6-month cap. Treat the 6-month figure as project-reported, **UNVERIFIED** by Apple.

**Engine** (`lyrimuse-engine/applemusic.go`) [10]
- Catalog search needs only the developer token, scraped from the `music.apple.com` JS bundle and cached on disk with its expiry.
- `syllable-lyrics` and `lyrics` need `media-user-token`. Without it Apple returns **404** "No related resources", not 401.
- An expired or revoked token returns 401/403 and is recorded as `applemusicTokenRejected` / `rejected_at` so the UI can prompt a reconnect.
- amp-api checks `Origin`; without it the response is 403 (L107).
- The comment notes that the "open-source community (librelyrics-applemusic / Manzana / Music Assistant) all take media-user-token from cookies".

**Storage** (`LyrimuseCore/Util/CredentialVault.swift`) [11]
- One login-Keychain item, service `<bundle id>.credentials`, holding base64 JSON that includes `media_user_token`.
- It is written via `/usr/bin/security` rather than `SecItem`, so the separate engine binary can read it without an ACL prompt.
- The token file on disk holds only the storefront and timestamps.

**Spotify** (`lyrimuse-engine/spotifylyrics.go` L21-40) [10]
- No `sp_dc` at all. Lyrimuse reads the Spotify desktop client's Chromium HTTP cache for `color-lyrics/v2/track/<id>` responses that Spotify already fetched.
- This is offline, needs no login, is read-only, and covers only tracks whose lyrics view the user opened. Observed data was line-synced only.

### 4.6 yalyric (Apache-2.0) — `Question406/yalyric@ea0d3d1` (2026-09-23)

- **Entry:** `SecureField("Paste your sp_dc cookie here")` in Settings → Sources (`SettingsView.swift` L533). The README gives DevTools steps. [5]
- **Storage:** `UserDefaults.standard.set(spDCCookie, forKey: "spDCCookie")` (L24). [6]
- **Mechanics:** `SpotifyInternalProvider.swift` calls `https://open.spotify.com/get_access_token?reason=transport&productType=web_player` with `Cookie: sp_dc=…` and no TOTP (L32-44). That endpoint was reported dead without TOTP on 2025-03-14 (librespot#1475), so this provider is likely non-functional. **UNVERIFIED** by running. [5][24]
- **Value:** the only Apache-2.0 Spotify-internal implementation in the survey, but it is stale.

### 4.7 BetterLyrics (GPL-3.0, Windows) — `jayfunc/BetterLyrics@ab3d1c2` (2026-12-13)

- `Providers/AppleMusic.cs` reads `media-user-token` from `IPasswordVaultProvider` (Windows `PasswordVault`). [13]
- It sets `Origin`/`Referer` (L36-37), scrapes `https://music.apple.com/us/browse` for `assets/index*.js` (L71-89), regex-matches `eyJ…` JWTs, scores them, and uses the best one as the Bearer token (L95-113). [13]
- Entry is a `RevealPasswordBox` in `PlaybackSettingsControl.xaml`, saved via `SaveAppleMusicMediaUserToken()` (`PlaybackSettingsControlViewModel.cs` L872).
- Issues: #195 (2026-01-23) blank lyrics with the token set; #305 (2026-07-07) "filled media-user-token but still no lyrics", fixed 2026-08-08. [13]

### 4.8 Apple Music tooling: gamdl (MIT), MusanovaKit (MIT), Manzana (MIT)

**gamdl `glomatico/gamdl@ad6519f`**
- `gamdl auth` offers Wrapper, Netscape `cookies.txt` export, or direct `media-user-token`. [19]
- `src/gamdl/api/auth.py` regexes `index[~-]*.js` and `"eyJ…"` to fetch the developer token, and `media_user_token_from_cookies()` parses the cookie file.
- Config lives at `~/.gamdl/config.yml` (`models.py` L10, L22).
- The README warns: "Treat the token and your cookies file as passwords".
- Issues #313 (2026-06-12) and #348 (2026-09-17) "Error finding token in index.js page" show bundle changes breaking the scrape. [21]
- #356 (2026-10-03) "Your account is disabled" concerns the Wrapper Apple-ID login, not the cookie flow. It has no maintainer diagnosis, so the cause is unknown. [21]

**MusanovaKit `rryam/MusanovaKit@1ead305`**
- Hits privileged lyrics endpoints with a "privileged developer token".
- README L5: "Shipping these APIs inside production software is likely to violate Apple's terms and may break without notice." [23]
- This confirms that the public MusicKit path does not serve lyrics.

**Manzana-Apple-Music-Lyrics (MIT)**
- Prompts for the token and caches it in `cache.bin`.
- #9 (2026-04-28): on expiry it "loop[s] infinitely saying it has expired". [20]

### 4.9 Spicetify lyrics-plus (LGPL-2.1) and LyricGlow (MIT)

- **lyrics-plus:** `CustomApps/lyrics-plus/Providers.js` (`spicetify/cli@1246195`) calls `Spicetify.CosmosAsync.get("https://spclient.wg.spotify.com/color-lyrics/v2/track/…")` from inside the Spotify client, reusing the client's session. There is no token entry, and the approach does not transfer to a standalone app. [27]
- **LyricGlow** (`ateymoori/lyricglow@90266e4`):
  - Uses official PKCE OAuth (`SpotifyAuth.ts`, scopes `user-read-private`, `user-read-email`) only for metadata, with lyrics from LRCLIB.
  - Encrypts tokens with Electron `safeStorage` (L254; README L244). [22]
  - This is the ToS-clean baseline: the official API exposes no lyrics.

## 5. Spotify: mechanics, breakage history, ToS and ban risk

### 5.1 Token mechanics (as implemented in [3][15][16])

1. **`sp_dc`** is a cookie set on `.spotify.com` at web login.
   - Lifetime is about 1 year per the LyricFever maintainer [4]. This is **UNVERIFIED** by any Spotify document.
   - It is revoked by a password reset or logout-everywhere ([4] #39 shows a reset invalidating it).
2. **Server time:** `GET https://open.spotify.com/api/server-time`. Before ~2025-06-08 the path was `/server-time`. [15][16]
3. **TOTP:**
   - HMAC-SHA1, 6 digits, 30 s period.
   - The secret is an XOR-obfuscated byte array in the web-player JS bundle, versioned (`totpVer`) and rotated.
   - The projects do not scrape the bundle themselves. They fetch an external feed: xyloflake/spot-secrets-go (AGPL-3.0, "Extracts tokens from Spotify's web vendor and updates hourly"), Thereallo1026/spotify-secrets (**404 on 2026-12-13**), or LyricFever's own GitHub Pages JSON. [3][15][16][25]
4. **Access token:** `GET https://open.spotify.com/api/token?reason=init|transport&productType=web-player&totp=…&totpServer=…&totpVer=N` with `Cookie: sp_dc=…`.
   - Returns `accessToken`, `accessTokenExpirationTimestampMs`, and `isAnonymous`. [3][8]
   - Before ~2025-06 the endpoint was `/get_access_token`.
   - The typical lifetime of about 1 hour is **UNVERIFIED**. The code only reads the timestamp.
5. **Lyrics:** `GET https://spclient.wg.spotify.com/color-lyrics/v2/track/{id}?format=json&market=from_token` with `Authorization: Bearer` and `App-platform: WebPlayer`. [15]

### 5.2 Breakage history

| Date | Event | Evidence |
|---|---|---|
| 2024-04-16 | Cookie-expiry handling and WebView login planned | LyricFever #19, #20 [4] |
| 2025-03-14 | `get_access_token` → 400 "Invalid TOTP" | librespot#1475 [24]; LyricFever #88 [4]; LyricsKit `fc62fc9` [8] |
| 2025-04-26 | syrics / spotify-lyrics-api login fixes | commits [15][16] |
| 2025-06-08/09 | Token URL → `/api/token`, server-time URL change; "sp_dc invalid" wave | syrics #40/#41 [17]; commits `081bea0`, `7f05c31` |
| 2025-06-15 → 2025-09-07 | LyricFever broken until v3 | LyricFever #134, #139 [4] |
| 2025-07-13 | `totpVerExpired`; Spotify response cites Developer Terms | spotify-lyrics-api #53 [18] |
| 2025-07 → 2025-08 | Secret rotations, then dynamic secret feeds | commits `efe3f39`, `0966dfb`, `35818b8` [15][16] |
| 2025-10-11/12 | Secret-feed URL broken and repointed | syrics #52 [17]; `997a2cd` [15] |
| 2025-12-11/28/31 | TOTP failure again; HTTP 429 rate limiting | syrics #54, #55 [17]; spotify-lyrics-api #56 [18] |
| 2026-01-19 | Secret feed (Thereallo1026) 404 | spotify-lyrics-api #60 [18] |
| 2026-03-17 / 05-17 | LyricsKit removes Spotify login, then the provider | `e35d8dd`, `be87019` [8] |
| 2026-11-21 | spotify-lyrics-api and syrics archived, lyrics code removed (no reason stated) | `3221e2d`, `242edbb` [15][16] |

### 5.3 ToS clauses

**Spotify User Guidelines** (incorporated by the Terms of Use, "Last Updated: September 4, 2026") [26][28]. The following is "not permitted for any reason whatsoever":
- "reverse-engineering, decompiling, disassembling, modifying, or creating derivative works"
- "circumventing any technology used by Spotify, its licensors, or any third party"
- "'crawling' or 'scraping' … or otherwise using any automated means (including bots, scrapers, and spiders)"

Consequence: "Violating the User Guidelines … may result in … termination or suspension of your account."

**Spotify Terms of Use, "Creating a Spotify account":** "Your username and password are for your personal use only and should be kept confidential." Under "Suspending and terminating the Spotify Service", Spotify may "suspend your access to the Spotify Service at any time if we believe you have breached any of these Terms". The quotes were checked against the raw page; it uses headings, not numbered sections. [28]

**Spotify Developer Terms** (apply to apps built on the Spotify Platform) [30]:
- Prohibit "disassembling, decompiling, reverse-engineering, or extracting source code from the Spotify Platform (including any client libraries), Spotify Service, or Spotify Content".
- Prohibit "'crawling' or 'scraping', whether manually or by automated means".
- Prohibit "collecting, soliciting or otherwise obtaining access to user names, passwords, or other authentication credentials for the Spotify Service, other than through the means specifically provided for by the Spotify Platform".
- Clause numbers reported by the fetch tool (IV.2.1.1, IV.2.1.2, IV.2.4.3) are **UNVERIFIED**.
- Harvesting `sp_dc` is squarely "obtaining … authentication credentials" outside the provided means.

**Spotify Developer Policy** (the fetched version reads "Effective as of 7 January, 2027"; the currently effective text was not retrieved) [31]:
- §III.5: "Do not create any product or service which is integrated with streams or any other content from another service, including but not limited to song lyrics."
- Relevant if the app also registers as an official SDA, for example to use the Web API for metadata.

### 5.4 Ban risk

- **No verified Spotify account ban** turned up in the surveyed repos or in a GitHub issue search for `sp_dc banned`.
- Closest evidence:
  - LyricFever #39 (2024-06-16): "suspicious activity" email, forced password reset, logout. The user had pasted a cookie and was on a VPN, so the cause is unconfirmed. [4]
  - Spotify's token endpoint itself returns a Developer-Terms notice [18], and 429s began in 2025-12 [18].
  - Third-party assertions that it "can get your account banned" (for example digarr#395) are opinions, not reports.
- **Risk ranking, by inference (not evidence):**
  - WebView login creates a new session on the user's own IP, which looks like a normal browser login.
  - A pasted cookie reused from another browser or IP resembles session theft.
  - Request volume matters most: mint tokens only when needed, cache them until expiry, and fetch lyrics once per track.

## 6. Apple Music: mechanics, breakage history, ToS and ban risk

### 6.1 Token mechanics

**Developer token (Bearer JWT)**
- In the official API, developers sign this themselves. Apple documents `exp` "must not be greater than 15777000 (6 months in seconds)". [32]
- Lyrics apps instead scrape Apple's *own* web-player JWT from `music.apple.com` → `/assets/index~*.js` (regex `eyJ…`) and cache it until its `exp`. [8][10][13][19]
- It is the same for all users and is never user-supplied.
- The official `MusicDataRequest` / MusicKit path does not serve lyrics. MusanovaKit says those endpoints need a *privileged* developer token. [23] Lyrimuse found the MusicKit entitlement unusable without a paid Developer Program certificate. [10]

**`media-user-token`**
- A cookie set on `music.apple.com` after Apple ID sign-in with an active subscription. It is sent as the `media-user-token` header.
- The official API's equivalent header is `Music-User-Token`, obtained via MusicKit authorization. [33]
- Lifetime is reported as about 6 months, not renewable (Lyrimuse comment; it uses the cookie's `expiresDate`). [9][10] **UNVERIFIED**: Apple documents no lifetime for this cookie.
- Request shape:
  - `GET https://amp-api.music.apple.com/v1/catalog/{storefront}/songs/{id}/syllable-lyrics` (word-level TTML) or `/lyrics` (line-level).
  - Headers: `Authorization: Bearer <dev>`, `media-user-token`, and `Origin: https://music.apple.com`.
  - The storefront comes from the `itua` cookie or `/v1/me/storefront`. [9][10][12]
- Failure semantics: no user token → 404; expired/revoked → 401/403; missing `Origin` → 403. [10]

### 6.2 Breakage history

| Date | Event | Evidence |
|---|---|---|
| 2026-01-23 | BetterLyrics Apple source blank with token set | BetterLyrics #195 [13] |
| 2026-04-28 | Expired token causes an infinite loop in Manzana | Manzana-Apple-Music-Lyrics #9 [20] |
| 2026-06-12 | Dev-token scrape fails ("Error finding token in index.js page") | gamdl #313 [21] |
| 2026-07-07 → 08-08 | BetterLyrics "token filled, no lyrics", fixed | BetterLyrics #305 [13] |
| 2026-07-25 | "media-user-token alone is not enough … requires authorization (bearer token) … Origin" | ibratabian17/LyricsPlus #3 [20] |
| 2026-09-17 | Dev-token scrape fails again | gamdl #348 [21] |

### 6.3 ToS clauses

**Apple Media Services Terms and Conditions, §F "All Services"** [29]:
- "You may access our Services only using Apple's software, and may not modify or use modified versions of such software."
- "You may not use any software, device, automated process, or any similar or equivalent manual process to scrape, copy, or perform measurement, analysis, or monitoring of, any portion of the Content or Services."
- "You may not tamper with or circumvent any security technology included with the Services or Content."
- "You may use the Services and Content only for personal, noncommercial purposes".

**§G "Termination and Suspension":** if Apple "suspects that you have failed, to comply", it may terminate "this Agreement and/or your Apple Account". [29]

**§C "Account":** "you are responsible for maintaining its confidentiality and security." [29]

The quotes and section letters were checked against the raw page, which reads "Last Updated: September 14, 2026".

### 6.4 Ban risk

- **No verified Apple ID ban** linked to `media-user-token` use turned up in the surveyed repos' issues. A GitHub issue search for `"media-user-token" banned OR suspended OR disabled` returned thousands of loosely matching hits; none of the top 10 reviewed was a ban report. This is "none found in what was read", not "none exist".
- gamdl #356 "Your account is disabled" (2026-10-03) involves the separate Wrapper login and has no diagnosis. [21]
- Exposure is the whole Apple ID, which carries purchases, iCloud, and devices, not just the Music subscription. The downside is therefore larger than on Spotify even if the likelihood is low.
- The WebView login runs on Apple's own pages, so the app never sees the password. A pasted token avoids the app hosting Apple's login at all.

## 7. Risks and open questions

1. **Policy posture.** Both providers breach the letter of the respective terms. Decide whether to ship them in the default build, behind a "Labs" toggle, or not at all. All of them need an explicit risk disclosure and must be off by default.
2. **TOTP secret supply chain (Spotify).** Every surveyed implementation that mints tokens fetches a rotating secret from a feed outside Spotify:
   - spot-secrets-go is AGPL-3.0.
   - Thereallo1026's feed is gone.
   - LyricFever's feed has unknown provenance.
   - Options: self-host a scraper (more reverse-engineering), bundle the secret and ship app updates (slow), or let users point to a feed URL (librelyrics-spotify's `totp_secret_cipher_dict_url`).
   - Open question: which option, and is runtime-fetched config acceptable from a security standpoint?
3. **Is the Spotify path worth it?**
   - akashrchandran archived both projects, LyricsKit dropped Spotify, and LyricFever was down for about 3 months in 2025.
   - Lyrimuse's local-cache approach avoids tokens entirely but only covers tracks already opened in Spotify's lyrics view. It also depends on Chromium cache internals, which is fragile in a different way.
4. **WebView login specifics** (needs a spike):
   - Google/Facebook/Apple SSO inside WKWebView (LyricFever's UA spoof).
   - Passkeys and 2FA inside WKWebView.
   - Use a non-persistent `WKWebsiteDataStore` so the app does not keep a full web session.
   - Detect the cookie by polling (Lyrimuse) vs. navigation callbacks (LyricFever).
5. **Lifetimes are unverified.** `sp_dc` about 1 year, access token about 1 hour, and `media-user-token` about 6 months all come from project code or comments, not vendor docs. Read the cookie `expiresDate` at capture time and store it with the token.
6. **Keychain details.**
   - Use `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` with no iCloud sync.
   - If a helper process needs access, consider Lyrimuse's `/usr/bin/security` ACL trick vs. a shared access group (requires signing).
   - Migrate away from any UserDefaults copy.
7. **License reuse** (the app is Apache-2.0):
   - LyricFever (MIT), yalyric (Apache-2.0), gamdl (MIT), MusanovaKit (MIT), and LyricGlow (MIT) can be reused with attribution.
   - LyricsKit and LyricsX are MPL-2.0: file-level copyleft. You can include files, but modified MPL files stay MPL. This is compatible with an Apache-2.0 larger work.
   - Lyrimuse, BetterLyrics, spotify-lyrics-api, syrics, and librelyrics-spotify are GPL-3.0; spot-secrets-go and AppleMusicDecrypt are AGPL-3.0. These are read-only references: do not copy code.
   - Spicetify is LGPL-2.1, and its lyrics-plus README asks not to distribute Spotify-derived parts outside Spicetify.
8. **Spotify Developer Policy §III.5** (effective 2027-01-07) bans SDAs integrating lyrics from other services. If the app ever uses the official Spotify Web API (for example for metadata), confirm with counsel that combining it with LRCLIB/Apple lyrics is acceptable.

## 8. Sources (accessed 2026-12-13)

1. LyricFever `ApiView.swift` @20a44f0 — https://github.com/aviwadhwa2003/LyricFever/blob/20a44f0fc18a39f28824bf288dc8f368b17b9a99/LyricFever/Views/OnboardingView/ApiView.swift
2. LyricFever `WebLoginView.swift` @20a44f0 — https://github.com/aviwadhwa2003/LyricFever/blob/20a44f0fc18a39f28824bf288dc8f368b17b9a99/LyricFever/Views/OnboardingView/WebLoginView.swift
3. LyricFever `ViewModel.swift`, `SpotifyLyricProvider.swift`, `UserDefaultStorage.swift`, LICENSE (MIT) @20a44f0 — https://github.com/aviwadhwa2003/LyricFever/blob/20a44f0fc18a39f28824bf288dc8f368b17b9a99/LyricFever/ViewModel.swift#L468-L476 ; https://github.com/aviwadhwa2003/LyricFever/blob/20a44f0fc18a39f28824bf288dc8f368b17b9a99/LyricFever/LyricProvider/Spotify/SpotifyLyricProvider.swift#L54-L128 ; https://github.com/aviwadhwa2003/LyricFever/blob/20a44f0fc18a39f28824bf288dc8f368b17b9a99/LyricFever/Support%20Files/UserDefaultStorage.swift#L58 ; https://github.com/aviwadhwa2003/LyricFever/blob/20a44f0fc18a39f28824bf288dc8f368b17b9a99/LICENSE
4. LyricFever issues #19, #20, #39, #88, #117, #134, #139 and releases — https://github.com/aviwadhwa2003/LyricFever/issues/19 ; /issues/20 ; /issues/39 ; /issues/88 ; /issues/117 ; /issues/134 ; /issues/139 ; https://github.com/aviwadhwa2003/LyricFever/releases
5. yalyric `SpotifyInternalProvider.swift`, README, LICENSE (Apache-2.0) @ea0d3d1 — https://github.com/Question406/yalyric/blob/ea0d3d14f0e293d4c94ddfe98d435dfcb297f630/Sources/Lyrics/Providers/SpotifyInternalProvider.swift
6. yalyric `SettingsView.swift` @ea0d3d1 — https://github.com/Question406/yalyric/blob/ea0d3d14f0e293d4c94ddfe98d435dfcb297f630/Sources/Settings/SettingsView.swift#L24
7. LyricsX (original) LICENSE (MPL-2.0) @c16b6a4 — https://github.com/ddddxxx/LyricsX/blob/c16b6a413dda7bc0b793b897522e0c4ee0ffc716/LICENSE
8. LyricsKit (MPL-2.0): pre-removal Spotify module @13401d9 — https://github.com/MxIris-LyricsX-Project/LyricsKit/tree/13401d94789a2420d318ec9ab44614ea906d49ac/Sources/LyricsServiceUI/Controller ; removal commits https://github.com/MxIris-LyricsX-Project/LyricsKit/commit/e35d8dd2a854e824f054cf13cb5b87c5db0f911a and https://github.com/MxIris-LyricsX-Project/LyricsKit/commit/be870192f50738512085f804e1f70746329a7441 ; `AppleMusicSession.swift` @v1.12.0 https://github.com/MxIris-LyricsX-Project/LyricsKit/blob/v1.12.0/Sources/LyricsService/Provider/Services/AppleMusic/AppleMusicSession.swift ; `AppleMusicWebSession.swift` @main bb25584 https://github.com/MxIris-LyricsX-Project/LyricsKit/blob/bb255842eb8fe48880e15c23c0a7704599dd3504/Sources/LyricsServiceAppleMusic/AppleMusicWebSession.swift
9. Lyrimuse `AppleMusicConnection.swift` @563c597 — https://github.com/Yudaotor/lyrimuse/blob/563c5976b28b43469ef5a6638601be7068f9fd25/lyrimuse/Sources/lyrimuse/Settings/AppleMusicConnection.swift
10. Lyrimuse engine `applemusic.go`, `spotifylyrics.go` @563c597 — https://github.com/Yudaotor/lyrimuse/blob/563c5976b28b43469ef5a6638601be7068f9fd25/lyrimuse-engine/applemusic.go ; https://github.com/Yudaotor/lyrimuse/blob/563c5976b28b43469ef5a6638601be7068f9fd25/lyrimuse-engine/spotifylyrics.go
11. Lyrimuse `CredentialVault.swift`, LICENSE (GPL-3.0) @563c597 — https://github.com/Yudaotor/lyrimuse/blob/563c5976b28b43469ef5a6638601be7068f9fd25/lyrimuse/Sources/LyrimuseCore/Util/CredentialVault.swift ; https://github.com/Yudaotor/lyrimuse/blob/563c5976b28b43469ef5a6638601be7068f9fd25/LICENSE
12. MxIris LyricsX fork `PreferenceLabViewController.swift`, `docs/apple-music-lyrics.md` @3b898b0 — https://github.com/MxIris-LyricsX-Project/LyricsX/blob/3b898b0516b5bd9f2e51adaab8699a96f621c9d0/LyricsX/Preferences/PreferenceLabViewController.swift#L597-L607 ; https://github.com/MxIris-LyricsX-Project/LyricsX/blob/3b898b0516b5bd9f2e51adaab8699a96f621c9d0/docs/apple-music-lyrics.md
13. BetterLyrics `AppleMusic.cs`, `PasswordVaultProvider.cs`, issues #195, #305 @ab3d1c2 — https://github.com/jayfunc/BetterLyrics/blob/ab3d1c232e88425a336d7deed90ee6b8b51a90ad/src/BetterLyrics.DotNet/BetterLyrics.Core/Implementations/Services/LyricsSearchService/Providers/AppleMusic.cs ; https://github.com/jayfunc/BetterLyrics/issues/195 ; https://github.com/jayfunc/BetterLyrics/issues/305
14. LyricsKit `AppleMusicSession.swift` developer-token scraper (same file as [8], v1.12.0)
15. spotify-lyrics-api @e158b96 (`src/Spotify.php`, `api/index.php`, README, LICENSE GPL-3.0) and archive commit — https://github.com/akashrchandran/spotify-lyrics-api/blob/e158b96b854778d8ff51a3c9544ebb4f68b64907/src/Spotify.php ; https://github.com/akashrchandran/spotify-lyrics-api/blob/e158b96b854778d8ff51a3c9544ebb4f68b64907/README.md ; https://github.com/akashrchandran/spotify-lyrics-api/commit/3221e2deb676f2a165e609e234a416654569f830
16. syrics @be26b9a (`syrics/api.py`, `syrics/cli.py`, `syrics/totp.py`, LICENSE GPL-3.0), wiki, archive commit — https://github.com/akashrchandran/syrics/blob/be26b9a37fb4cb735305924b86c6ad38e6669855/syrics/api.py ; https://github.com/akashrchandran/syrics/blob/be26b9a37fb4cb735305924b86c6ad38e6669855/syrics/cli.py#L68-L70 ; https://github.com/akashrchandran/syrics/wiki/Finding-sp_dc ; https://github.com/akashrchandran/syrics/commit/242edbb2acf0949079d42cc4bf2fed34b0b76c22
17. syrics issues #34, #40, #41, #45, #52, #54, #55 — https://github.com/akashrchandran/syrics/issues?q=is%3Aissue
18. spotify-lyrics-api issues #49, #53, #56, #60, #61 — https://github.com/akashrchandran/spotify-lyrics-api/issues/53 ; /issues/56 ; /issues/60 ; /issues/61
19. gamdl @ad6519f (`src/gamdl/api/auth.py`, `src/gamdl/cli/config/models.py`, README, LICENSE MIT) — https://github.com/glomatico/gamdl/blob/ad6519ff052afb603ca8d45a5bca978f284809ea/src/gamdl/api/auth.py ; https://github.com/glomatico/gamdl/blob/ad6519ff052afb603ca8d45a5bca978f284809ea/README.md
20. ibratabian17/LyricsPlus issue #3 (Apache-2.0 repo); dropcreations/Manzana-Apple-Music-Lyrics issue #9 (MIT repo) — https://github.com/ibratabian17/LyricsPlus/issues/3 ; https://github.com/dropcreations/Manzana-Apple-Music-Lyrics/issues/9
21. gamdl issues #313, #348, #356 — https://github.com/glomatico/gamdl/issues/313 ; /issues/348 ; /issues/356
22. LyricGlow @90266e4 (`src/main/auth/SpotifyAuth.ts`, README, LICENSE MIT) — https://github.com/ateymoori/lyricglow/blob/90266e42dd63f2e474f4a1c884467f04cb63dc2d/src/main/auth/SpotifyAuth.ts
23. MusanovaKit README, LICENSE (MIT) @1ead305 — https://github.com/rryam/MusanovaKit/blob/1ead3053f3c69428a7caf28335b7b72902095dc0/README.md
24. librespot issue #1475 "[Notice] open.spotify.com/get_access_token No longer works" (2025-03-14) — https://github.com/librespot-org/librespot/issues/1475
25. xyloflake/spot-secrets-go (AGPL-3.0) — https://github.com/xyloflake/spot-secrets-go ; Thereallo1026/spotify-secrets (HTTP 404 on 2026-12-13) — https://github.com/Thereallo1026/spotify-secrets
26. Spotify User Guidelines — https://www.spotify.com/us/legal/user-guidelines/
27. Spicetify lyrics-plus `Providers.js` @1246195 (LGPL-2.1) — https://github.com/spicetify/cli/blob/1246195f8ea5d3c4d4233643e81422cff7a54c23/CustomApps/lyrics-plus/Providers.js
28. Spotify Terms of Use (Last Updated September 4, 2026) — https://www.spotify.com/us/legal/end-user-agreement/
29. Apple Media Services Terms and Conditions (Last Updated September 14, 2026) — https://www.apple.com/legal/internet-services/itunes/us/terms.html
30. Spotify Developer Terms (Last Updated December 8, 2026) — https://developer.spotify.com/terms
31. Spotify Developer Policy (version "Effective as of 7 January, 2027") — https://developer.spotify.com/policy
32. Apple Developer, "Generating Developer Tokens" — https://developer.apple.com/documentation/applemusicapi/generating-developer-tokens
33. Apple Developer, "User Authentication for MusicKit" — https://developer.apple.com/documentation/applemusicapi/user-authentication-for-musickit
34. libre-lyrics/librelyrics-spotify README (GPL-3.0) — https://github.com/libre-lyrics/librelyrics-spotify
