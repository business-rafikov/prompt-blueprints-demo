# Standards

Which external standards and official guides apply, and how they are followed. The other topics contain only our decisions and the most important rules; for everything else the standard itself is the source.

## Rules

- **MUST:** follow the official standard, style guide and documentation of every language, framework, platform, protocol and tool used. Habit, blog articles and the memory of an agent do not replace them.
- **MUST:** fulfil **every requirement that applies** in the checklists of the table *Security checklists*. A requirement may be left out only if it concerns something the product does not have, or with the user's approval (`workflow/approvals`). Both are recorded with the reason.
- Use the current stable edition. The editions named here were checked in December 2026; look for a newer one when a major step begins. Drafts and working versions are not binding.
- Before writing code in an area, open the standard or official guide for it. If it cannot be reached, say so and do not claim conformity.
- **Order of sources:** the normative standard (W3C, WHATWG, IETF, ISO), then the official documentation of the maker, then MDN and OWASP, then established books and guides. Articles and answers in forums are only hints.
- If a standard contradicts a rule in `agents/`, name the conflict and ask. Until the answer the order in `AGENTS.md` applies, but for security, privacy and accessibility the stricter of the two.
- If two standards contradict each other, the more specific one applies; record the decision in `workflow/decisions`.
- **NEVER** write "conforms to", "certified" or "compliant" in the product or its documents unless this was checked for this version and by whom is recorded. Many standards need an external examination.
- Refer to requirements by edition and number, for example `ASVS v5.0.0-6.2.1`, in tests, findings and exceptions. Do not copy the text: some checklists have licences that restrict this (`business/legal`, *Licenses*).

## Security checklists

| Checklist | Applies to | Required |
|---|---|---|
| [OWASP ASVS](https://github.com/OWASP/ASVS) 5.0 | Web applications, APIs, services | Level 2. Level 1 only for prototypes without real data. Level 3 for banking, health records, critical infrastructure, or where failure endangers people. The user confirms the level |
| [OWASP Top 10](https://owasp.org/Top10/2025/) 2025 | The same | All ten risks are examined in every security audit |
| [OWASP API Security Top 10](https://owasp.org/API-Security/) 2023 | Every API | All ten |
| [OWASP MASVS](https://mas.owasp.org/) with MASTG | Mobile apps | All eight groups; protection against manipulation (RESILIENCE) only if the threat model needs it |
| [OWASP Top 10 for LLM applications](https://genai.owasp.org/) 2026 | AI models in the product | All ten, together with `main/ai` |
| [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) | Build and delivery | All ten |
| [OWASP Smart Contract Top 10](https://owasp.org/www-project-smart-contract-top-10/) 2026 | Smart contracts | All ten |
| [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | How to fulfil the above | The sheet for the area is read before building it. Its *ASVS index* shows which sheet belongs to which requirement |
| [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) 4.2 | How to test the above | For the audit of the whole project |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Ubuntu, Kubernetes, databases, cloud accounts | Level 1 in production |
| [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) | Kubernetes | Profile *Restricted* |

**How a checklist is worked through**

1. When the area is planned, go through all requirements and mark each one in the project file or a list linked there: applies, does not apply (reason).
2. Fulfil the applicable ones while building, not at the end. Where possible a test or automatic check carries the number of the requirement.
3. In the looped audit (`dev/auditing`), check those that the step touches; before a release, all of them. Status: *fulfilled* (with proof), *open*, *exception* (with approval).
4. An open requirement is a finding. "Probably fulfilled" counts as open.

## Web

- **Normative:** the [HTML](https://html.spec.whatwg.org/), DOM and Fetch standards of WHATWG, the CSS and other [Recommendations of the W3C](https://www.w3.org/TR/), and [ECMAScript](https://tc39.es/ecma262/). A W3C *Working Draft* is not a standard.
- **[MDN](https://developer.mozilla.org/)** is the working reference. Features marked *deprecated* or *non-standard* are not used; *experimental* ones only as an improvement without which the page still works.
- **Browser support:** use features that are [Baseline](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) *widely available*. *Newly available* ones need a fallback. Baseline says nothing about screen readers and old devices: test these. Supported browsers: project file of `main/ui`.
- **Accessibility:** [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA, for complete pages and in every layout; [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) for own components. WCAG 3 is a draft. In the EU, the European Accessibility Act with EN 301 549 can apply: the user decides.
- **Security:** MDN's [practical implementation guides](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides), all marked as required, and the check of the public address with the HTTP Observatory.
- **Languages and texts:** the [internationalization guides of the W3C](https://www.w3.org/International/).

## Protocols, formats and processes

| Area | Standard |
|---|---|
| HTTP, caching | RFC 9110, RFC 9111; which rules apply to interfaces: `main/api` |
| Errors of an API | RFC 9457 (`application/problem+json`) |
| Description of an API | OpenAPI, JSON Schema, AsyncAPI for events |
| Encrypted connections | RFC 9325, TLS 1.3 (1.2 permitted) |
| Login of people | NIST SP 800-63B-4, WebAuthn (W3C) |
| Login between systems | OAuth 2.0 with RFC 9700, OpenID Connect, JWT with RFC 8725 |
| Identifiers | RFC 9562 (UUID) |
| E-mail of the domain | SPF (RFC 7208), DKIM (RFC 6376), DMARC (RFC 9989) |
| Tracing and measuring | W3C Trace Context, OpenTelemetry, naming rules of Prometheus |
| Containers | OCI specifications |
| Secure development | NIST SP 800-218 (SSDF), SLSA for the origin of artifacts |
| Zero trust, incidents | NIST SP 800-207, NIST SP 800-61 Rev. 3 |
| List of contents (SBOM) | SPDX or CycloneDX |
| Dates, currencies, languages | ISO 8601, ISO 4217, BCP 47 |

Languages and frameworks: `coding/general-rules`, *Standards*. Databases: `data/transactions` and the documentation of the exact version.
