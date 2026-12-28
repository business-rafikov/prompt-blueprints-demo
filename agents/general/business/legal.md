# Legal

Rules that keep the owner free of legal problems. They are not legal advice; the owner decides doubtful cases.

## Licenses

**Every project is treated as commercial software with closed source code**, also a demo, a prototype or an internal tool, because it may be sold or delivered later. Nothing may get into it that would force the owner to publish the code, pay unexpectedly, or stop selling it. If in doubt, leave it out and ask.

Applies to everything that is not written for this project: libraries, tools, base images, AI models, datasets, fonts, icons, pictures, sounds, texts and pieces of code.

### Which section applies

What matters is whether a part is **delivered** to somebody, because most licence conditions begin there.

| Part | Section |
|---|---|
| Server side of websites, web applications and services without interface | *Web projects* |
| Everything the browser loads | *Web projects*, column *Browser* |
| Mobile apps; also desktop programs, command-line tools, libraries and devices given to users | *Mobile projects* |
| Server side of a mobile app | *Web projects* |

A project with several parts applies the matching section to each. Code used by several parts follows the stricter section.

### Rules for all projects

- Check the licence **before** adding something, in the original source and for the exact version. "Free" and "on GitHub" are not licences. Without a licence, use is forbidden.
- Check transitive dependencies too, automatically where possible (`dev/automatic-checks`). Check again with every update, because licences change.
- Record each item in the project file: name, version, licence, purpose, the part it is used in, and the required notices.
- Fulfil the conditions: licence texts, copyright notices, attribution, marking of changes.
- For software with several licences to choose from, use the permissive one and record the choice.
- **Always allowed:** MIT, BSD-2/3-Clause, Apache-2.0, ISC, Zlib, Unlicense, CC0; for fonts OFL-1.1; for media CC BY with attribution.
- **NEVER in any project:** GPL or AGPL code as part of the product's own code or process; licences that forbid commercial use or competing products (CC BY-NC, SSPL, BSL, Commons Clause); material without a licence.
- **Ask the user:** every licence that neither this list nor the matching section mentions; AI models and datasets with their own terms; proprietary software, services and SDKs, even free ones.
- Development tools that are neither delivered nor leave parts of themselves in the product may have any open source licence, also GPL. Check exceptions for generated code.

### Web projects

The server side normally stays with the owner, so using it does not deliver it. It is still chosen as if it will be delivered: a customer may buy an installation, or the whole product may be sold. Handing over a container image is delivery too. The browser side is delivered to every visitor.

| Licence | Server: library in our code | Server: separate program | Browser |
|---|---|---|---|
| LGPL | Allowed if unmodified and replaceable (installed as its own package, not merged into our files) | Allowed | Ask |
| MPL-2.0, EPL-2.0 | Ask | Allowed | Ask |
| GPL | **NEVER** | Ask: for example a database server, unmodified, reached only over a network connection or command line | **NEVER** |
| AGPL | **NEVER** | Ask: its conditions already apply when users reach it over a network | **NEVER** |

- A separate program is unmodified, runs in its own process and could be replaced by another. Check the licence of its client library separately, because it becomes part of our code.
- **Content management systems under GPL** (WordPress, Drupal): own extensions and themes run in the same process and are usually regarded as derived from them. On the owner's server nothing has to be published, but when delivered they come under the GPL too. Therefore choose such a system only with the user's approval, and keep valuable own logic in a separate service.
- Before a product with separate GPL or AGPL programs is delivered to a customer, tell the user which conditions then have to be fulfilled.
- Bundling and minifying must keep required copyright notices, for example in a file with third-party licences.
- Fonts, scripts and maps from foreign servers have terms of use and send data about visitors: host them ourselves where the licence allows it (`security/privacy`).

### Mobile projects

The whole app is delivered to every user as one package, its parts are usually linked firmly together, and the app stores add their own conditions. Therefore the rules are stricter.

| Licence | In the app |
|---|---|
| LGPL | **NEVER**: users would have to be able to replace the library, which a signed app hardly permits |
| GPL, AGPL | **NEVER**, also not as a separate program inside the package |
| MPL-2.0, EPL-2.0 | Ask: changes to their own files must be published |
| SDKs of the platform (Apple, Google) | Ask once per SDK; record the terms |

- The app has a screen with the licence texts of all included libraries, fonts and assets, generated from the real dependencies.
- An SDK that sends data needs approval, and changes the privacy declarations in the store (`security/privacy`).
- Audio, video and image formats: `business/legal`, *Media formats*.
- Included encryption can require export declarations in the stores: tell the user when it is added or changed.
- Icons, screenshots and texts in the store follow the same rules and show no foreign apps, logos or real personal data.
- Check the current rules of the stores before every release (`workflow/release`).

### Origin of code

- **NEVER** copy code from other repositories, articles, answers or books word for word. Write it for this project.
- When adapting a known source, name it and its licence, ask the user, and note the source next to the code.
- **NEVER** use leaked, decompiled or reverse-engineered material, not even as a reference.
- Contributions from people outside the owner's organization need the user's confirmation that the rights are settled.

### Names

- **NEVER** use foreign logos, brand designs or characters without approval. Names appear only as plain text, spelled as the owner spells them.
- Before the product or a public feature gets a name, remind the user to have it checked for existing trademarks.
- **NEVER** change the project's own licence file or copyright notices unless the user asks.

## Media formats

Which formats for audio, video and images are permitted on the web and in mobile apps. State: December 2026. The situation changes: before the first release with media and in every legal audit (`dev/auditing`), check the current terms at the sources below.

### Two different rights

- **Copyright** of the program that encodes or decodes: *Licenses*.
- **Patents** on the format itself. A free licence such as MIT or Apache-2.0 for the program does **not** settle the patents of others. "Royalty-free" means that the makers of the format demand nothing; others may still claim something.

What the product does with the format decides:

| Activity | Rule |
|---|---|
| **Play** | Only with the decoder of the browser or operating system. Its maker is responsible for it |
| **Record, convert on the device** | Only with the encoder of the platform: MediaCodec or Media3 (Android), AVFoundation (iOS), MediaRecorder or WebCodecs (browser) |
| **Deliver** content (stream, download) | According to the tables. Payment by users and a large number of users can create fees |
| **Own encoder or decoder** in app, page or device | **NEVER** for formats marked "platform only", also not compiled to WebAssembly |
| **Convert on the server** | Prefer AV1, VP9, Opus. For others use a cloud service whose contract states who pays patent fees, otherwise ask |

### Video

| Format | Web | Mobile | Notes |
|---|---|---|---|
| **AV1** | **First choice** | Allowed, first choice where the device decodes it in hardware | Free according to its makers. Others claim patents (pools, lawsuits since 2025 and 2026), mainly against makers of devices and large services: ask before a large commercial video service |
| **VP9, VP8** | Allowed | Allowed | As AV1 |
| **H.264 (AVC)** | Allowed as fallback, platform only | Allowed, platform only | Video that is free for users: no fees according to a promise of the pool from 2010; confirm that it still applies. **Ask** if users pay for video (subscription, single purchase), with advertising-financed channels, or with very many users: for new licensees, higher fees apply since 2026 |
| **H.265 (HEVC)** | **NEVER** deliver without approval | Recordings of the camera: play and convert, platform only. Deliver: ask | Several pools with separate fees; not playable everywhere |
| **H.266 (VVC), EVC, LCEVC** | **NEVER** | **NEVER** | Fees, hardly supported |
| **MPEG-1, MPEG-2, MPEG-4 Part 2** | Only as input, to be converted | Only as input | Patents have expired or nearly so, but outdated |
| **ProRes, DNxHD, VC-1 (WMV)** | Only as input, ask | Only as input, ask | Terms of the makers |

### Audio

| Format | Web | Mobile | Notes |
|---|---|---|---|
| **Opus** | **First choice** | **First choice** | A pool demands fees from makers of **devices**, not for software and content: ask if the product is a device |
| **FLAC, Vorbis, PCM (WAV), ALAC** | Allowed | Allowed | Without loss, except Vorbis |
| **MP3** | Allowed | Allowed | Patents have expired |
| **AAC-LC, HE-AAC, xHE-AAC** | Allowed as fallback, platform only | Allowed, platform only | Delivering content needs no licence, own encoders and decoders do. **NEVER** include FDK-AAC or FAAC |
| **AC-3, E-AC-3** | Ask | Ask | Patents have expired in most countries, but names and logos are protected |
| **AC-4, Dolby Atmos, DTS, MPEG-H** | **NEVER** without contract | **NEVER** without contract | Fees and trademarks |
| **AMR** | Only as input | Only as input, platform only | Recordings of older phones |

### Images

| Format | Rule |
|---|---|
| **JPEG, PNG, GIF, WebP, AVIF, SVG** | Allowed. SVG from others: `data/files`, *Graphic files* |
| **JPEG XL** | Allowed with a fallback, because not every browser shows it |
| **HEIC, HEIF with HEVC** | Only as input from the camera, converted with the platform. **NEVER** deliver on the web |

### Containers, streaming, protection

- **Allowed:** MP4, WebM, Ogg, Matroska, WAV, CMAF, HLS. MPEG-DASH: ask, because fees were demanded for it too.
- **Only as input:** MOV, AVI, WMV, FLV, 3GP.
- A container says nothing about the content: check the format of picture **and** sound inside, not the file extension.
- **Copy protection** (Widevine, FairPlay, PlayReady) needs contracts with the makers: ask.

### Usual combinations

| Purpose | First | Fallback |
|---|---|---|
| Video on the web | WebM or MP4 with AV1 or VP9 and Opus | MP4 with H.264 and AAC-LC |
| Audio on the web | Opus | MP3 |
| Playing in the app | AV1 or VP9 and Opus, if the device supports them | MP4 with H.264 and AAC-LC |
| Recording in the app | MP4 with H.264 and AAC-LC through the platform; for speech Opus where available | – |
| Pictures | AVIF or WebP | JPEG or PNG |

- Name the exact format in the attribute `type` with `codecs=…`, and ask the device (`canPlayType`, `mediaCapabilities`, `MediaCodecList`) instead of recognizing the model.
- Recordings of iPhones are often HEVC and HEIC: request the compatible form when choosing, or convert on the device before uploading.
- Keep the original only if it is needed, and deliver only converted files.

### Programs

- **FFmpeg** is LGPL by default. With `--enable-gpl` (needed for x264 and x265) the whole program becomes GPL, and with `--enable-nonfree` it must not be passed on. Check with `ffmpeg -L` and `ffmpeg -buildconf` which version is really installed; ready packages are often GPL.
- **Server:** FFmpeg as a separate program: LGPL version allowed, GPL version ask (*Web projects*).
- **Browser:** no FFmpeg as WebAssembly: the usual package `@ffmpeg/core` is GPL. Use WebCodecs.
- **Mobile:** no FFmpeg in the app (*Mobile projects*). `ffmpeg-kit` has also been discontinued. Use Media3 and AVFoundation.
- **x264, x265, FDK-AAC, libheif with x265:** **NEVER** in delivered parts.
- **OpenH264:** the patent fees are paid by the maker only for its own finished file, downloaded from its server, not for self-compiled code: ask.
- For every library that plays, records or converts media, find out which formats it contains and switch off those that are not needed.

### Before release

- [ ] All formats that the product accepts, creates and delivers are in the project file, with activity and program.
- [ ] No encoder or decoder for a "platform only" format is in the app, page or image that is delivered.
- [ ] The user has decided all cases marked "ask", with a lawyer if users pay for video or the product is a device.
- [ ] Rights to the content itself (music, pictures, recordings of people) are settled: *Licenses*, `security/privacy`.

**Sources:** [Via LA](https://www.via-la.com/) (H.264, AAC), [Access Advance](https://accessadvance.com/) (HEVC, VVC, video services), [AOMedia](https://aomedia.org/license/) (AV1), [Opus](https://opus-codec.org/license/), [MDN on media formats](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats), [formats of Android](https://developer.android.com/media/platform/supported-formats), [FFmpeg](https://ffmpeg.org/legal.html).
