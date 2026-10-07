# Release roadmap

**Next release target: 1.5.0.** Intermediate rows track work; they are not separate release promises. Hosted verification is still pending.

| Version | Scope | Status |
| --- | --- | --- |
| 1.0.0 | First official release | Git tag exists |
| 1.1.0 | Modularization, test split, admin UX foundation | Git tag exists |
| 1.1.1 | Board deletion and stability | Implemented; tested locally |
| 1.1.2 | Deployment and security checks | Before release |
| 1.2.0 | User-centric board URLs | Implemented; tested locally |
| 1.2.1 | Documentation and wiki cleanup I | Documentation updated |
| 1.3.0 | Username search | Next; not implemented |
| 1.4.0 | Board settings: core persistence | Planned |
| 1.5.0 | Advanced controls and release checks | Release target |
| 1.6.0 | Admin permissions enforcement | Later |
| 1.7.0 | Widget library expansion I | Later |
| 1.8.0 | Widget library expansion II | Later |
| 1.9.0 | Insights I | Later |
| 1.9.5 | Cleanup checkpoint | Later |

A Git tag or pushed commit does not prove a hosted deployment or a published GitHub Release.

## 1.2.0 implementation notes

Owner-qualified URLs, legacy compatibility, reserved-name validation, and updated navigation are in place. Slugs stay globally unique; renames do not retain historical aliases. No schema migration is required.

See [Pages and editing](Pages-and-Editing), [API reference](API-Reference), [verification record](Testing), and [rollout/rollback](Deployment).

## 1.2.1 documentation notes

README, wiki, and Obsidian tracking now reflect the URL implementation and one-command Docker preview. Existing wiki page names remain so bookmarks work. Search, appearance persistence, permissions, and insights are still tracked as unfinished; keep their controls visible.

## Before 1.5.0

- Finish username search and board settings.
- Pass tests, production build, and the complete account/edit/settings/delete flow.
- Verify the hosted frontend, backend, and database together.
- Finish deployment checks and release notes before publishing.
