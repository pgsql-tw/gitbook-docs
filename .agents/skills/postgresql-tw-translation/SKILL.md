---
name: postgresql-tw-translation
description: Translate and review PostgreSQL manuals in Traditional Chinese for the pgsql-tw documentation project. Use for manual chapter translation, version alignment, terminology, or publication-format and navigation maintenance; not for general SQL advice.
---

Translate against the PostgreSQL major version named by the working branch. Confirm the branch and repository before applying project-specific paths. The observed baseline is branch `15` of `C:/Workspaces/gitbook-docs`, commit `9e1029c`, examined on 2026-09-06; do not assume later branches have identical contents.

Read [references/style.md](references/style.md) when translating or reviewing prose. It distinguishes observed conventions from editorial recommendations and records source files.
Before new translation, semantic review, or investigating a suspected official erratum, read [references/source-validation.md](references/source-validation.md) to distinguish authoritative source text from conversion artifacts. Purely mechanical maintenance need not load it unless the repair raises a source-content question.

## Select the working mode

Choose the mode from the user's requested outcome; do not turn maintenance into a new translation or a full semantic re-review without authorization.

- **New translation:** Confirm the target version and source, agree on the batch's prose style, and review the complete translated scope. Before each new translation batch, present concise Traditional Chinese style options using the same representative source excerpt, wait for the user's choice, then record and apply it. This style-choice gate applies to new translation, not mechanical maintenance or a revision that retains the approved style.
- **Revision re-review:** Compare the revised submission with its prior version, all same-page rejection reasons, applicable user rulings, and valid prior review coverage. Read [references/review-workflow.md](references/review-workflow.md) before reviewing or resubmitting revisions. Retain the approved style unless the user requests a style change.
- **Formatting/navigation maintenance:** Preserve technical prose and protected content; scope changes to markup, structure, links, or navigation. Check content preservation and actual public rendering when applicable. Do not ask for a fresh prose-style choice or claim a new semantic approval merely because maintenance checks pass. If a technical-content choice becomes necessary, separate it from the mechanical repair and obtain direction where required.

Read the repository's collaboration protocol and applicable user decisions before translation, review, or publication. Resolve `<translation-root>` with `python scripts/pg_project.py`, then read `<translation-root>/agents/PROTOCOL.md`. Use `outputs/pg-translation` for active translation work. A project can select this root in `pg-project.json` while leaving version-labelled evidence in place. For older checkouts without explicit path configuration, the resolver still recognizes a single legacy root. See [references/project-tools.md](references/project-tools.md) for version and path selection. The skill does not grant permission to submit externally, publish, commit, or push.

## Work page by page with chapter context

Translate and review one page at a time; reading the whole manual first is not required. The manual is reference material whose pages are largely self-contained, and most review findings concern sentence-level precision against the official text. Cross-page problems come from terminology drift, repeated sentence patterns, navigation titles, and repeated passages; handle them with the two steps below instead of a full-manual pre-read.

- **Before starting a new chapter or page family:** read the chapter's README/overview and two or three already published neighboring pages. Note the terms, title forms, and recurring sentence patterns they use. For repetitive page families (catalog, view, and information-schema column tables; reference command and client-application pages; release notes; contrib modules), settle a representative pattern from published pages before translating the rest, and record it in the batch's working notes. The manual's own guides, such as the documentation style guide and the error-message style guide in the appendices, explain the source authors' intent for terms such as *should*/*must* and for callouts; consult them when a wording choice depends on that intent.
- **After finishing a batch:** sweep the batch and its neighboring published pages for consistency. Search for different renderings of the same concept, for repeated sentences or descriptions that were revised in one place only, and for page TOCs, chapter READMEs, and navigation entries whose titles no longer match their target headings. Align new pages with the established neighboring usage. Report conflicts that affect published pages or would require a site-wide change for a decision under the project protocol; do not batch-replace terminology across the site.

## Select the publishing target

Determine the publishing target from the user's request and repository guidance/configuration, independently of the working mode. The current project target is GitBook, as recorded in `AGENTS.md`; this is a project setting, not a permanent restriction of this skill.

- **GitBook:** For output formatting, navigation repair, or publication acceptance, read [references/gitbook-maintenance.md](references/gitbook-maintenance.md). Apply its renderer-specific guidance only to GitBook output.
- **Other targets:** Do not assume GitBook's anchor, hierarchy, path, or rendering behavior applies. Establish that target's build/navigation/acceptance requirements; add a focused target reference only when a concrete target is introduced. Do not create speculative target implementations. If the target is unclear and materially affects the work, clarify it before target-specific edits.

### New-manual compatibility pilot

When starting a new manual or major-version translation (for example, PostgreSQL 19), explicitly prompt the user to run a small publishing-compatibility pilot before bulk translation. Check for an existing pilot for that version and publishing setup; do not silently carry forward another version's acceptance or repeat a still-applicable pilot for every batch. For GitBook, read and follow the new-manual pilot in [references/gitbook-maintenance.md](references/gitbook-maintenance.md). For another target, establish an equivalent target-specific pilot without imposing GitBook markup rules. If publication access or authorization is unavailable, report that rendering acceptance is pending and agree on the next step rather than treating local checks as a pass or proceeding silently to bulk work. This prompt does not authorize creating a test space, submitting externally, pushing, or changing publication settings.

## Shared translation and preservation rules

- Use the official `/docs/<major>/` manual as the technical authority. Record the minor-version baseline and retrieval date in the work report. A page copied from `/current/` or an older manual is not evidence of target-version correctness.
- Preserve the source's conditions, exceptions, warnings, tables, syntax, examples, and cross-references. Existing fluent Chinese may still describe obsolete behavior. Check version-sensitive claims before reusing them.
- Prefer existing local relative Markdown links for translated targets; use version-pinned official links for untranslated targets. Preserve existing paths unless restructuring is requested. Update the publishing target's navigation manifests, page headings, and affected cross-references together when adding or renumbering sections.
- Preserve frontmatter, structured callouts, HTML tables, images, anchor IDs, and code fences according to the selected publishing target. Inspect adjacent pages for their actual markup conventions; do not flatten these structures while polishing prose.
- Keep SQL keywords, API identifiers, parameter names, object names, and executable examples exact. Explain them in Chinese prose without translating identifiers.
- Preserve original code verbatim, including apparent source errors. Explain a verified source defect in a Traditional Chinese translator's note outside the code block; do not silently repair protected code or describe an unverified suspicion as a confirmed erratum. Follow the project's applicable rulings when review requirements conflict with this preservation rule.
- An English heading, a Markdown file, or a Chinese introduction does not establish translation completion. Distinguish missing pages, title-only leaf pages, navigation containers, untranslated prose, mixed translation, and translated content requiring version review. A missing SUMMARY entry may be existing content that needs relocation rather than a new translation.
- Runtime verification must use the target major version; a locally available version cannot establish another major version's semantics. Documentation-only work does not require database mutations.
- Run the project's applicable deterministic checks before submission. Investigate failures against actual content and accepted exceptions rather than declaring every lint finding a rejection or forcing blanket zero counts. A tool pass proves only the checks performed, not semantic approval; see the source-validation reference for counter limitations.
- For completion review, compare the touched sections with their matching official sections; verify numbering, examples, relative links, and preserved target-specific structures. Report exactly what remains untranslated or unverified.

## Translate imported English pages

These rules come from the first PostgreSQL 19 handoff (`plpython-event-trigger.md`, commit `328b465f`), which passed `agent_handoff.py validate`, review, and the scoped GitBook check recorded in [references/gitbook-maintenance.md](references/gitbook-maintenance.md). Recheck them when the import format or the structural checks change.

- **Link titles are protected.** The structural check compares the whole Markdown link target, including a quoted title such as `(../event-triggers/README.md "Chapter 38. Event Triggers")`. Translate only the visible link text; keep the destination and title byte-for-byte, including NBSPs. For fragment validation, compare only the destination fragment with the anchor ID.
- **Keep the measured heading ID after translating a heading.** An imported self-link such as `[#](#id-44.6.-event-trigger-functions)` targets the ID GitBook generated from the English heading, which no longer exists once the heading is translated. Keep the self-link and append an inline alias with that same ID on the heading line, for example `# 44.6. 事件觸發程序函式 [#](#id-44.6.-event-trigger-functions) <a href="#id-44.6.-event-trigger-functions" id="id-44.6.-event-trigger-functions"></a>`. Do not derive a new ID from the translated title when keeping an existing link. Verify the alias at its actual heading depth on GitBook after publication. A local anchor check confirms the ID is present in the Markdown.
- **NBSP in imported text.** Imported section numbers and captions use NBSP (for example after `44.6.` or in `Example 44.1.`). Match the source tolerantly when editing. In translated headings, captions, and link text, follow published neighbors and use ordinary spaces; leave NBSPs inside protected link titles and code unchanged.
- **Footer.** Replace the import marker `（英文原文，待翻譯；擷取日期：…）` with `（原文版本：<minor>；核對日期：<YYYY-MM-DD>）`, keeping the official link unchanged. The marker 英文原文，待翻譯 fails the structural check if left in place.
- Apply text edits by scripted, uniquely matched replacements of prose passages, so that code fences, HTML attributes, and anchors keep their original bytes. Record any heading-alias or other markup addition in `self_review` for the reviewer.

## Align an existing translation with a new major version

Use this for pages marked 待核對 during a major-version update. Keep the existing translation style and scope edits to confirmed source changes.

- Compare the corresponding sections in the official HTML of both versions. Use the matching SGML or source data to verify ambiguous changes. Include command synopses, code and terminal examples, and generated tables for error codes, keywords, or SQL feature support. Check the rendered values of version entities such as `&version;` and `&majorversion;` in banners, startup files, upgrade commands, and example paths. Preserve references that intentionally describe an older version.
- Match changed section, table, figure, example, and footnote numbers to their targets in the new version. Use stable IDs when available and check the heading and surrounding context when IDs move. Update both ends of a footnote and verify the link target when its number changes.
- When a section is added, moved, or removed, check the existing parent, chapter, part, and site navigation that lists it. Keep the official order and hierarchy. Propose a location for a new subsection if the translation is split across pages. Apply the measured target rules in [GitBook maintenance](references/gitbook-maintenance.md) to changed links and retain source IDs where applicable.
- Preserve conditions, exceptions, and their scope. Read the full paragraph or table cell before deciding that a condition is missing. Keep source paragraph boundaries where the markup supports them. Record any necessary formatting change in `self_review`.
- For a suspected upstream error, use [source validation](references/source-validation.md). Recheck existing translator's notes against the new version and remove notes for errors that the new release corrected.
- In `self_review`, record the source and version, the applicable changes, and any supported exceptions for code, generated content, numbering, or links. Include removed source IDs and their replacements when those IDs were used by readers or references.
