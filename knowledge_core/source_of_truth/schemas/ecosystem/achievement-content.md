# Achievement content — Markdown editorial contract

Status: draft integration contract, revision 1.

Knowledge Substrate is the single editable editorial source for the public, localized content of PiQ achievements. The operational publisher, validation of rules and reward references, and the published SQL projection belong to Runtime / Gamification. This document defines only the Markdown-to-publication mapping, not a new runtime schema or an executable achievement rule.

## Source and identity

- Source files: `knowledge_core/source_of_truth/docs/ecosystem/{ru,en,de,fi,zh}/technology/platform/psychology-in-quotes/achievements/{code}.md`.
- RU is the canonical document. Each translation declares `lang` and `translation_of` and retains the same semantic anchors.
- The canonical RU page has the namespaced front matter extension `achievement_content`: `schemaVersion`, `product`, `code`, `ruleVersion`, `publicationVersion`, `reward`. Its values form the existing Runtime manifest. They are references to installed definitions and reward programs, not definitions of business rules. The remaining front matter is the existing documentation metadata.
- No independently editable locale JSON or duplicate passport manifest in a product repository. Generated bundles may contain `passport.json` and the five locale JSON files to satisfy the existing publisher. They are derived artifacts, not editorial sources.
- Front matter `description` is the document/search description, not the exported achievement description. The localized `title` is taken from front matter and must agree with the H1.

## Explicit extraction map

Parse Markdown structure, not visual HTML or guessed paragraphs. Headings use explicit `{#id}` anchors. Exported prose blocks contain one plain-text paragraph directly under the corresponding heading, with whitespace normalized. The `#description` and `#congratulations` blocks may contain several plain-text paragraphs. The extractor preserves their boundaries as blank lines. A `#tagline` paragraph may use one Markdown emphasis span with plain surrounding text, such as an emoji. The extractor exports the text without markup. The heading label is not part of the exported prose. Reject absent/duplicate required anchors, ambiguous blocks, unsupported markup and unknown criterion IDs.

| Runtime field | Markdown source |
| --- | --- |
| title | front matter title, equal to H1 |
| tagline | #tagline |
| description | #description |
| congratulations | #congratulations |
| rewardDescription | #reward-description if manifest reward is non-null; otherwise JSON null |
| criteria[code].title | text of the heading with the exact criterion code as its anchor |
| criteria[code].hint | optional #code-hint subsection, one plain-text paragraph |
| criteria[code].helpUrl | official localized document URL plus #code |
| criteria[code].actions | optional explicitly anchored #code-actions subsection, a list of HTTPS Markdown links (label and URL) |
| knowledgeUrl | official localized URL of the document |

The detailed how-to text, program status, troubleshooting and #claim-reward are not exported as UI copy. #tagline and #description are different fields. #claim-reward remains a public navigation anchor independently of #reward-description. The ShadeTunes access effect is explained in the description and how-to; do not fabricate a reward grant: the existing Runtime manifest for shade-resource has reward=null.

For Good Start, the #four-channels-actions links are human-readable documentation. Validate their URL set against the canonical active public Telegram roster in Storytelling and validate the immutable chat IDs against the installed rule before publication. Runtime action links must be derived from or checked against that roster, not a separately maintained client list. Other actions must pass the existing Runtime URL allowlist and limits. Only an explicitly anchored #code-hint block supplies a hint; do not infer a hint from arbitrary instructional paragraphs.

Criterion IDs: good-start uses account-registered, piq-linked, four-channels; shade-resource uses good-start, book-completed, subscription-active, unique-shade-action, cooldown; gift-of-gifts uses gift-completed; knowledge-ambassador proposes referral-arrived (must match the installed Runtime criterion before publication). The Runtime definition determines required criteria and progress.

## Publication and review

- Extract the five locales together into the existing Runtime content envelope. A new editorial revision is an explicit increase of publicationVersion on the canonical RU page; the document version, rule version, reward program version and visual revision remain independent. Use the first available newer revision if an environment has already published the same number with different content; never overwrite an immutable publication.
- The initial Markdown revision is 2 because a draft JSON bundle used revision 1 in product development. Verify actual publication history before applying it.
- PR checks validate Markdown, translations, links, content limits and the generated envelope; produce a preview for the editor. A main commit can generate a publication candidate automatically, but only approved content is applied to the target environment through Runtime's authorized publisher on Nexus. Use least privilege; do not expose owner/production database credentials to a public GitHub workflow.
- Publish all five locales of an achievement atomically. Exact retries are safe. On validation or delivery failure keep the last accepted publication, show a failure and allow safe retry. Track source commit and revision in the publication/deployment record using the existing operational mechanism.
- A content publication never activates a program, awards an achievement, grants rights, modifies counters, or resends previous notifications. The current draft pages and example congratulations require editorial approval and production readiness before public activation. Do not claim that a guide alone makes a reward available.

The existing publisher contract remains the source of truth for envelope validation and runtime semantics. This Markdown mapping is a scoped extension for these editorial documents, not an expansion of the general document metadata schema to all pages.
