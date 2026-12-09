# Personal Use License

A proprietary, source-available license and companion template suite for software and hosted products that are **free for individual personal use and internal small-business use**, while reserving **source-code reuse, modification, redistribution, client-facing consulting, third-party service provision, and automated data extraction**.

> **Not Open-Source Software:** Making source code publicly visible under this license does not grant open-source rights.
> **Scope Across History:** Unless explicitly excluded in writing by the Maintainer, the license covers the current version and all previous revisions, commits, releases, branches, tags, and archived copies of the project.
> **Momentary Grant & Future Changes:** Any permission is strictly momentary and applies only while actively in effect; the Maintainer reserves the right to make future changes for any preexisting distributions, and no previous or future access outside the active period is covered.
> **Not Legal Advice:** These templates are provided for drafting convenience only and must be reviewed with qualified legal counsel for your product and jurisdiction before use.

---

## What It Covers

| Permission / Activity | Hosted / Official Product | Source Code & Project Materials |
|---|---|---|
| Individual personal use & learning | Permitted free of charge | View / download only; no reuse rights |
| Freelancer, sole proprietor, or small-business internal use | Permitted free of charge | View / download only; no reuse rights |
| Client work, paid consulting, resale, or service for others | Separate signed agreement required | Separate signed agreement required |
| Copying, modifying, redistributing, or self-hosting for others | Not permitted without signed agreement | Separate signed agreement + prompt upstream source return & exclusive usage grant |
| Automated scraping, dataset creation, TDM, or AI/ML training | Prohibited without written license (subject to mandatory statutory exceptions) | Prohibited without written license (subject to mandatory statutory exceptions) |

---

## Repository Structure

| Path | Purpose |
|---|---|
| [`templates/LICENSE`](templates/LICENSE) | Core **Personal Use License** template defining personal/internal permissions, commercial restrictions, upstream-return conditions for authorized modifications, automated access/TDM restrictions, warranty disclaimer, liability limits, and statutory savings. |
| [`templates/TERMS_OF_USE.md`](templates/TERMS_OF_USE.md) | Companion **Use, Access, and Accuracy Terms** for hosted products, covering non-advisory disclaimers, user responsibility, `tdm-reservation` signaling, and mandatory-law limits. |
| [`templates/CONTRIBUTOR_LICENSE_AGREEMENT.md`](templates/CONTRIBUTOR_LICENSE_AGREEMENT.md) | Companion **Contributor License Agreement (CLA)** granting the Maintainer exclusive worldwide rights of use in accepted contributions while preserving non-waivable statutory authorship rights. |
| [`templates/CONTRIBUTING.md`](templates/CONTRIBUTING.md) | Companion **Contributing Guide** requiring prior written Maintainer authorization and a signed CLA before submitting or merging changes. |
| [`LICENSE`](LICENSE) | Template distribution terms governing copying, placeholder completion, and renamed derivatives of this repository. |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history and Semantic Versioning policy (`MAJOR.MINOR.PATCH`) for the template suite. |

---

## Quick Start (Adopting in a Project)

1. **Copy the suite** from [`templates/`](templates/) into your repository root so relative links between `LICENSE`, `TERMS_OF_USE.md`, `CONTRIBUTOR_LICENSE_AGREEMENT.md`, and `CONTRIBUTING.md` resolve directly:
   - `templates/LICENSE` -> `<your-repo>/LICENSE`
   - `templates/TERMS_OF_USE.md` -> `<your-repo>/TERMS_OF_USE.md`
   - `templates/CONTRIBUTOR_LICENSE_AGREEMENT.md` -> `<your-repo>/CONTRIBUTOR_LICENSE_AGREEMENT.md`
   - `templates/CONTRIBUTING.md` -> `<your-repo>/CONTRIBUTING.md`
2. **Replace all placeholders** listed below across every copied file.
3. **Adapt jurisdiction-specific clauses** with legal counsel:
   - In `TERMS_OF_USE.md`, update the mandatory-law example under *No responsibility or liability* to match your governing law.
   - In `CONTRIBUTOR_LICENSE_AGREEMENT.md`, review *Copyright and authorship* (written for civil-law jurisdictions where copyright itself cannot be transferred and exclusive usage rights are granted instead; adapt if using a common-law copyright assignment).
4. **Add a visible link** from your README and hosted product UI/footer to `LICENSE` and `TERMS_OF_USE.md`.
5. **Keep or remove the informational footer:** `templates/LICENSE` and `templates/TERMS_OF_USE.md` include a non-governing provenance footer pinned to a template version (for example, `v1.0.1`). Keeping it helps others discover the canonical license, while your local copy remains the sole governing text; remove both the footer and the "Personal Use License" name if you modify substantive terms.
6. **Verify no `<...>` placeholders remain** before publishing.

### Placeholder Reference

| Placeholder | Meaning | Example |
|---|---|---|
| `<PROJECT_NAME>` | Public name of your software or product | `Acme Planner` |
| `<YEAR>` | Copyright year or year range | `2026` |
| `<COPYRIGHT_HOLDER>` | Legal name of the copyright owner | `Jane Doe` |
| `<MAINTAINER>` | Name of the maintainer or maintaining entity | `Jane Doe` |
| `<HOSTED_PRODUCT>` | Description of the hosted or official product covered by Section 1 | `the hosted Acme Planner web application` |
| `<INTERNAL_USE_SCOPE>` | Allowed internal business activities for freelancers/small businesses | `planning, analysis, and operations` |
| `<TOOL_PURPOSE_DESCRIPTION>` | Plain-language summary of what the tool is for (non-advisory disclaimer) | `general-purpose planning and informational tool` |
| `<CONTACT_TARGET>` | Repository URL, contact page, or email for licensing inquiries | `the project repository` |
| `<MANDATORY_LAW_REFERENCE>` | Optional reference to mandatory local statutory limits in `TERMS_OF_USE.md` | `applicable mandatory consumer and liability statutes` |
| `<COPYRIGHT_LAW_CLAUSE>` | Applicable copyright-transferability / exclusive-usage-rights clause in the CLA | Statutory reference or common-law assignment clause |

---

## Third-Party Dependencies

The Personal Use License governs your project's own materials, integrations, modifications, and combined product—not standalone third-party libraries:

- Third-party dependencies remain under their own licenses and notice requirements (for example, documented in a `THIRD_PARTY_NOTICES` file when bundled or distributed).
- Prefer permissive dependencies (`MIT`, `BSD`, `ISC`, `Apache-2.0`). Avoid strong copyleft dependencies (`GPL`, `AGPL`) in distributed or combined works unless you hold a separate compatible license, as their reciprocity obligations conflict with proprietary source restrictions.

---

## Versioning

Each release of the Personal Use License template suite is tagged with a Semantic Version (`vMAJOR.MINOR.PATCH`, starting at `v1.0.0`) and recorded in [`CHANGELOG.md`](CHANGELOG.md):

- **MAJOR** (`2.0.0`): Substantive changes to permissions, restrictions, obligations, or disclaimers.
- **MINOR** (`1.1.0`): New templates, non-breaking clarifications, or added placeholders.
- **PATCH** (`1.0.1`): Editorial or documentation fixes without changing legal meaning.

Adopter copies reference a pinned release tag purely as **informational provenance**—future updates to this repository never retroactively alter an adopting project's local `LICENSE` or `TERMS_OF_USE.md`.

---

## Reusing These Templates

You may copy, fill in the placeholders in, and use these templates free of charge for your own projects under [`LICENSE`](LICENSE). If you alter the substantive legal terms beyond completing placeholders and jurisdiction references, you must publish your modified version under a different name rather than "Personal Use License."
