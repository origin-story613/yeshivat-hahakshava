# Notes for Claude

This is the brochure website of Yeshivat HaHakshava, built with Jekyll and served by GitHub Pages (classic build from `main`, root folder). The people who maintain it are not developers, so keep changes small and the structure simple.

- Page text lives in the Markdown files at the root (`index.md`, `mission.md`, `learning.md`, `contact.md`). Teachers are in `_data/teachers.yml`, the menu in `_data/navigation.yml`, and site-wide settings such as the contact email in `_config.yml`.
- Use only plugins and themes that GitHub Pages supports natively. Do not add a GitHub Actions build.
- Use `relative_url` for internal links, since the site may be served from a sub-path until a custom domain is set.
- Keep the yeshiva's wording and transliterations (e.g. "halakhah", "semikhah", "talmidim vatikim") exactly as given unless asked to change them.
- When adding a page, also add it to `_data/navigation.yml` and update the table in `README.md`.
- Commits to `main` publish immediately. For anything larger than a text edit, open a pull request instead.
