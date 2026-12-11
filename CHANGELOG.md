# Changelog

## 0.1.2

- When the project names a system-wide ERD, data-model.md copies the tables it uses from that file (names, attributes, constraint notes, relationship labels) and draws only stored tables. API responses and screen state go in field tables. A rewrite in progress also maps each table to the one that holds it today.
- The rule that draws a client's settings, drafts and caches as entities now applies only to apps with no database of their own; a web app's trial drew its browser state and an API response as entities.
- analyze flags a renamed core table, a dropped constraint note, and non-stored shapes drawn as entities.

## 0.1.1

- The Screens heading stays `## Screens` in a plan written in another language, with the translation after it, so that the screen-flow mock finds the table.

## 0.1.0

- First release: diagram rules appended to `speckit.plan` and a diagram pass appended to `speckit.analyze`.
