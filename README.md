# Yeshivat HaHakshava website

A simple brochure website built with [Jekyll](https://jekyllrb.com/) and hosted free on GitHub Pages. Every change saved to the `main` branch goes live on its own within a minute or two.

## Where the words live

| To change...                          | Edit this file              |
|---------------------------------------|-----------------------------|
| The About page (home page)            | `index.md`                  |
| The teachers listed under Who Teaches | `_data/teachers.yml`        |
| The Mission Statement page            | `mission.md`                |
| The Learning Opportunities page       | `learning.md`               |
| The Contact page                      | `contact.md`                |
| Site title, tagline, contact email    | `_config.yml`               |
| The menu at the top                   | `_data/navigation.yml`      |
| Colours and fonts                     | `assets/css/style.css` (top of the file) |

Pages are written in Markdown: plain text, with `## ` in front of a section heading, a blank line between paragraphs, `*italics*`, `**bold**` and `[link text](https://example.com)`. Leave the block between the two `---` lines at the top of each page alone, apart from the `title:`.

## Three ways to make a change

1. **Ask Claude.** With Claude connected to GitHub and this repository, just say what you want, for example "Add a new teacher, Rav X from Y" or "Change the contact email". Claude edits the files and saves the change. The `CLAUDE.md` file tells Claude how this site is organized.
2. **On github.com.** Open the file, click the pencil icon, make the change, and click **Commit changes**.
3. **On your computer** (for developers). Install Ruby, then run `bundle install` and `bundle exec jekyll serve` and open http://localhost:4000.

## Adding a new page

1. Create a file such as `events.md` with this at the top:
   ```
   ---
   layout: default
   title: Events
   permalink: /events/
   ---
   ```
   and write the page content below it.
2. Add it to the menu in `_data/navigation.yml`:
   ```
   - title: Events
     url: /events/
   ```

## Hosting

GitHub Pages is set up under **Settings → Pages** to build from the `main` branch, root folder. A custom domain can be added on that same settings page.
