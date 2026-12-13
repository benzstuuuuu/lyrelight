# Dependency licenses and terms vs Apache-2.0

Research for issue #3. Checked on 2026-12-13 against the LICENSE file in each upstream repo (GitHub license API plus file contents), the crates.io and PyPI registry metadata, and LRCLIB's own API notes.

## Answer

Every listed dependency that v1 would bundle, link or call is compatible with screen-lyrics shipping under Apache-2.0, with one exception: **spotify-lyrics-api is GPL-3.0**. It must stay "read to learn only". Do not copy its code, and do not bundle or link it. Everything else is permissive (MIT, BSD-2-Clause, BSD-3-Clause or Apache-2.0). Those licenses only require us to keep the copyright notice and license text in the source and in the shipped app's acknowledgements. LRCLIB publishes no terms of service and no data license. Its only rules are "send a User-Agent" and "honour Retry-After on 429/503".

## "Check before use" set

| Item | License / terms (primary source) | v1 use | Compatible with Apache-2.0? | Duty |
|---|---|---|---|---|
| **LRCLIB** API (`lrclib.net`) | Server code is MIT, `Copyright (c) 2024 tranxuanthang` ([LICENSE](https://github.com/tranxuanthang/lrclib/blob/main/LICENSE)). The API itself has no published ToS and no data license. [llms.txt](https://lrclib.net/llms.txt) says: "No API key is required; anonymous access is allowed." "Rate limits apply per client. Honor `Retry-After` on `429` and `503` responses." "Identify your client with a `User-Agent` header." | Called over HTTP (default provider) | Yes. Calling a network API does not touch our license. We ship none of its code. | Send a `User-Agent` that identifies screen-lyrics and its version. Back off on 429/503 using `Retry-After`. No attribution is required, though crediting LRCLIB in the About box is courteous. See risk 1. |
| **mediaremote-adapter** | BSD-3-Clause, `Copyright (c) 2025, Jonas van den Berg and contributors` ([LICENSE](https://github.com/ungive/mediaremote-adapter/blob/master/LICENSE)) | Bundled as a helper (Perl script plus `MediaRemoteAdapter.framework`, run through `/usr/bin/perl`) | Yes. BSD-3 is permissive. | Binary redistribution must reproduce the copyright notice, conditions and disclaimer in the docs or other materials, so it goes in the app's acknowledgements. Do not use the authors' names to endorse the product (clause 3). |
| **media-remote** crate | MIT, `Copyright (c) 2025 nohackjustnoobb` ([LICENSE](https://github.com/nohackjustnoobb/media-remote/blob/master/LICENSE)). crates.io 0.5.2 reports `MIT` ([registry](https://crates.io/crates/media-remote)). Its README says it uses "a bundled Perl script … via mediaremote-adapter". | Linked Rust dependency | Yes | Keep the MIT notice. It redistributes mediaremote-adapter, so its BSD-3 notice applies as well. |
| **audiotee** | MIT, `Copyright (C) 2025 Nick Payne`, but **stated only in the README** ([README "License"](https://github.com/makeusabrew/audiotee#license)). The repo has no LICENSE file, and the GitHub license API reports none. | Reference for Core Audio process taps | Yes. MIT is permissive. | If code is copied, keep the MIT notice and cite the README as the grant. The missing LICENSE file is a weak point, so asking upstream to add one is cheap insurance. |
| **catap** | MIT, `Copyright (c) 2025-2026 Sage Betko` ([LICENSE](https://github.com/sbetko/catap/blob/main/LICENSE)). PyPI `license_expression: MIT` ([PyPI](https://pypi.org/project/catap/)). | Read to learn (Python, so not something we would bundle) | Yes | Only if code is ported: keep the MIT notice. |
| **MusanovaKit** | MIT, `Copyright (c) 2023 rryam` ([LICENSE](https://github.com/rryam/MusanovaKit/blob/main/LICENSE)) | Read to learn (Apple Music TTML parser) | Yes, as far as the code license goes | Keep the MIT notice if code is ported. See risk 2. |
| **spotify-lyrics-api** | **GPL-3.0** ([LICENSE](https://github.com/akashrchandran/spotify-lyrics-api/blob/main/LICENSE)) | Read to learn (the `sp_dc` token exchange flow) | **No, not for bundling, linking or copying.** GPL-3.0 code inside an Apache-2.0 app would force the combined work under GPL-3.0. Reading it to understand the protocol and then writing our own implementation is fine. | Do not copy code. Reimplement from the protocol, not from its source. See risk 2. |

## Reusable set ("use the code")

All six are confirmed permissive, so code may be reused in an Apache-2.0 app.

| Repo | License (LICENSE file) | Copyright line to keep |
|---|---|---|
| [LyricFever](https://github.com/aviwad/LyricFever/blob/main/LICENSE) | MIT | `Copyright (c) 2024 Avi Wadhwa` |
| [yalyric](https://github.com/Question406/yalyric/blob/main/LICENSE) | Apache-2.0 | Apache-2.0 §4: keep the license and any NOTICE file. The repo has no NOTICE file, so nothing extra is needed beyond marking modified files. |
| [LyricGlow](https://github.com/ateymoori/lyricglow/blob/main/LICENSE) (ateymoori) | MIT | `Copyright (c) 2025 AmirHossein Teymoori` |
| [HyperHDR](https://github.com/awawa-dev/HyperHDR/blob/master/LICENSE) | MIT | `Copyright (c) 2020-2026 awawa-dev`. The repo also ships `3RD_PARTY_LICENSES`. If we copy a vendored component rather than HyperHDR's own code, check that component's entry there. |
| [AudioCap](https://github.com/insidegui/AudioCap/blob/main/LICENSE) | BSD-2-Clause | `Copyright (c) 2024 Guilherme Rambo` (binary redistribution must reproduce the notice in the docs) |
| [SkyLightWindow](https://github.com/Lakr233/SkyLightWindow/blob/main/LICENSE) | MIT | `Copyright (c) 2025 Lakr Aream` |

Note: GitHub has several unrelated "LyricGlow" repos, and one of them (`Reingl/LyricGlow`) is GPL-3.0. The spec links `ateymoori/lyricglow`, which is MIT. Copy only from that one.

## What v1 must do (compliance checklist)

1. Ship a `THIRD_PARTY_NOTICES` (or an Acknowledgements pane) with the full license text and copyright line of every bundled or linked item: mediaremote-adapter (BSD-3), media-remote (MIT) and any MIT/BSD/Apache code copied from the reusable set. A crate-level tool such as `cargo about` can generate the Rust side.
2. Wherever Apache-2.0 code from yalyric is copied, add a "modified by" note in each modified file (Apache-2.0 §4(b)).
3. Keep GPL-3.0 code (spotify-lyrics-api) out of the tree and out of the app bundle.
4. Send an identifying `User-Agent` to LRCLIB and honour `Retry-After`.

## Risks outside code licensing (not blockers for C-1/LC-01, but worth knowing)

1. **Lyrics copyright.** LRCLIB grants no license on the lyrics text. Copyright in the lyrics belongs to the songwriters and publishers. Displaying them is the same posture every LRCLIB client takes. Licensing the content itself is a product and legal question, separate from Apache-2.0 compatibility.
2. **Unofficial Spotify and Apple Music lyric endpoints.** The flows that spotify-lyrics-api (Spotify `sp_dc` cookie) and MusanovaKit (Apple Music private endpoints) demonstrate fall under those services' own terms, not under the repos' licenses. This report does not settle whether calling them is allowed under Spotify's or Apple's terms. That belongs with the provider and token decision.
3. **Private framework use.** mediaremote-adapter works by loading a helper framework into the Apple-entitled `/usr/bin/perl` to reach the private MediaRemote framework (see its [README](https://github.com/ungive/mediaremote-adapter#readme)). The license is fine. The risk is technical breakage on future macOS releases and Mac App Store ineligibility, and neither affects direct distribution under Apache-2.0.

## Sources

- GitHub license files (links in the tables above), read through `gh api repos/<owner>/<repo>/license`.
- crates.io API: `https://crates.io/api/v1/crates/media-remote` (repository and license `MIT`, version 0.5.2).
- PyPI JSON: `https://pypi.org/pypi/catap/json` (`license_expression: MIT`, homepage `github.com/sbetko/catap`).
- LRCLIB: `https://lrclib.net/docs` (JS shell pointing to `llms.txt`) and `https://lrclib.net/llms.txt` (API usage rules). `docs.txt` and `docs.md` returned 404 on 2026-12-13.
- Apache-2.0 §4 redistribution conditions: https://www.apache.org/licenses/LICENSE-2.0#redistribution
- GPL-3.0 incompatibility with distributing GPL code under Apache-2.0 (the FSF says Apache-2.0 code can go into GPL-3.0 projects, not the reverse): https://www.apache.org/licenses/GPL-compatibility.html
