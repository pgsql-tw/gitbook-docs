# Version-neutral project tools

Use `python scripts/pg_project.py` before interpreting project paths. It reports the target PostgreSQL major version and selected translation root; `--relative` prints just the relative root for shell wrappers. Resolve `<translation-root>` for current work against this result. Follow the recorded paths for historical evidence.

- The neutral root is `outputs/pg-translation`. Set `"translation_root": "outputs/pg-translation"` in `pg-project.json` to select it explicitly while retaining historical folders. The configuration is independent of `major`. Active checklists, claims, inboxes, and publisher locks share the selected root. When changing it, check for active work and reconcile it before switching. Without an explicit selection, a single legacy root is supported and multiple candidate roots still require reconciliation.
- The target major normally comes from a numeric Git branch such as `18` or `19`. For read-only tools on another branch, an explicit `pg-project.json` containing `{"major": 19}` identifies the target. A conflicting numeric branch/configuration is an error. Publishing still requires the numeric target-version branch; configuration does not authorize publishing from a feature branch.
- Use separate checkouts and translation state for separate manual versions. Do not reuse another major's source snapshot, queue approval, or rendered acceptance. The pipeline rejects a cached official source URL pinned to a different major.
- Submission URLs must use `https://www.postgresql.org/docs/<major>/`; redirects outside that prefix are rejected. A generic `pg` name does not remove version validation or turn historical evidence from one version into proof for another.
- Commit subjects use `文件(pg)：…`. Source provenance, major/minor labels, official URLs, historical commit messages, and manual-specific rulings retain their actual version information.
- The maintained skill lives in `.agents/skills/postgresql-tw-translation` inside the project. Do not depend on a collaborator's absolute home-directory skill path.

The naming change does not authorize moving or rewriting archived submissions, nested Git repositories, other agents' status files, public manual routes, or historical audit scripts. Those artifacts remain in their recorded locations and keep their original source and version. New reusable code and newly generated state use the neutral naming convention.

## Close out a major version

- When the checklist reaches zero, reconcile its page paths with the manual entries in `SUMMARY.md`. Account for intentional exceptions such as a separate project introduction. Report unexpected missing files or list entries and duplicate checklist paths. Check the official source links against the configured major and verify that the active review inbox is empty.
- Treat checklist completion and public acceptance as distinct milestones. Reconcile the recorded batch verdicts and unresolved cases with the final published revision. Verify the last batch and any updated introduction on the publishing target, and report the actual scope of earlier rendering samples. Update the introduction to reflect the verified translation status when it describes project progress.
