Rules that keep the owner free of legal problems. They are not legal advice; the owner decides doubtful cases.

# Licenses

**Every project is treated as commercial software with closed source code**, also a demo, a prototype or an internal tool, because it may be sold or delivered later. Nothing may get into it that would force the owner to publish the code, pay unexpectedly, or stop selling it. If in doubt, leave it out and ask.

Applies to everything that is not written for this project: libraries, tools, base images, AI models, datasets, fonts, icons, pictures, sounds, texts and pieces of code.

## Which section applies

What matters is whether a part is **delivered** to somebody, because most licence conditions begin there.

| Part | Section |
|---|---|
| Server side of websites, web applications and services without interface | *Web projects* |
| Everything the browser loads | *Web projects*, column *Browser* |
| Mobile apps; also desktop programs, command-line tools, libraries and devices given to users | *Mobile projects* |
| Server side of a mobile app | *Web projects* |

A project with several parts applies the matching section to each. Code used by several parts follows the stricter section.

## Rules for all projects

- Check the licence **before** adding something, in the original source and for the exact version. "Free" and "on GitHub" are not licences. Without a licence, use is forbidden.
- Check transitive dependencies too, automatically where possible (`dev/automatic-checks`). Check again with every update, because licences change.
- Record each item in the project file: name, version, licence, purpose, the part it is used in, and the required notices.
- Fulfil the conditions: licence texts, copyright notices, attribution, marking of changes.
- For software with several licences to choose from, use the permissive one and record the choice.
- **Always allowed:** MIT, BSD-2/3-Clause, Apache-2.0, ISC, Zlib, Unlicense, CC0; for fonts OFL-1.1; for media CC BY with attribution.
- **NEVER in any project:** GPL or AGPL code as part of the product's own code or process; licences that forbid commercial use or competing products (CC BY-NC, SSPL, BSL, Commons Clause); material without a licence.
- **Ask the user:** every licence that neither this list nor the matching section mentions; AI models and datasets with their own terms; proprietary software, services and SDKs, even free ones.
- Development tools that are neither delivered nor leave parts of themselves in the product may have any open source licence, also GPL. Check exceptions for generated code.

## Web projects

The server side normally stays with the owner, so using it does not deliver it. It is still chosen as if it will be delivered: a customer may buy an installation, or the whole product may be sold. Handing over a container image is delivery too. The browser side is delivered to every visitor.

| Licence | Server: library in our code | Server: separate program | Browser |
|---|---|---|---|
| LGPL | Allowed if unmodified and replaceable (installed as its own package, not merged into our files) | Allowed | Ask |
| MPL-2.0, EPL-2.0 | Ask | Allowed | Ask |
| GPL | **NEVER** | Ask: for example a database server, unmodified, reached only over a network connection or command line | **NEVER** |
| AGPL | **NEVER** | Ask: its conditions already apply when users reach it over a network | **NEVER** |

- A separate program is unmodified, runs in its own process and could be replaced by another. Check the licence of its client library separately, because it becomes part of our code.
- Before a product with separate GPL or AGPL programs is delivered to a customer, tell the user which conditions then have to be fulfilled.
- Bundling and minifying must keep required copyright notices, for example in a file with third-party licences.
- Fonts, scripts and maps from foreign servers have terms of use and send data about visitors: host them ourselves where the licence allows it (`main/privacy`).

## Mobile projects

The whole app is delivered to every user as one package, its parts are usually linked firmly together, and the app stores add their own conditions. Therefore the rules are stricter.

| Licence | In the app |
|---|---|
| LGPL | **NEVER**: users would have to be able to replace the library, which a signed app hardly permits |
| GPL, AGPL | **NEVER**, also not as a separate program inside the package |
| MPL-2.0, EPL-2.0 | Ask: changes to their own files must be published |
| SDKs of the platform (Apple, Google) | Ask once per SDK; record the terms |

- The app has a screen with the licence texts of all included libraries, fonts and assets, generated from the real dependencies.
- An SDK that sends data needs approval, and changes the privacy declarations in the store (`main/privacy`).
- Audio, video and image codecs can require patent licences even if the code is free: use those of the platform.
- Included encryption can require export declarations in the stores: tell the user when it is added or changed.
- Icons, screenshots and texts in the store follow the same rules and show no foreign apps, logos or real personal data.
- Check the current rules of the stores before every release (`main/release`).

## Origin of code

- **NEVER** copy code from other repositories, articles, answers or books word for word. Write it for this project.
- When adapting a known source, name it and its licence, ask the user, and note the source next to the code.
- **NEVER** use leaked, decompiled or reverse-engineered material, not even as a reference.
- Contributions from people outside the owner's organization need the user's confirmation that the rights are settled.

## Names

- **NEVER** use foreign logos, brand designs or characters without approval. Names appear only as plain text, spelled as the owner spells them.
- Before the product or a public feature gets a name, remind the user to have it checked for existing trademarks.
- **NEVER** change the project's own licence file or copyright notices unless the user asks.
