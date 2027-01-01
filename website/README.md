# Website of EVcore

The website of the company and the product: <https://evcore.co/>. It is
SvelteKit in strict TypeScript, built to static files. The documentation of each
product stays in the repository of that product.

## Work on it

It needs the Node version of `.nvmrc`. Start it with live reload:

```sh
cd website
npm ci
npm run dev
```

| Command                                     | What it does                                                             |
| ------------------------------------------- | ------------------------------------------------------------------------ |
| `npm run lint && npm run check && npm test` | Lint, check the types, and load each page in a browser                   |
| `npm run picture`                           | Take the picture of a shared link again, after a change of the home page |

A merge to `main` that changes `website/` publishes it on GitHub Pages.

The pictures of the product are in `static/screens/`. To take them again after a
change of a screen, clone [evcore](https://github.com/evcorehq/evcore) next to
this repository. Then run this in its folder `frontend/`:

```sh
npm ci
npm run screenshots
cp screens/*.png ../../.github/website/static/screens/
```

## Rules

- **It says what works today and what comes next**, so keep it true.
- **The pages are HTML and CSS.** The menus are popovers of the browser.
  The only scripts are `static/analytics.js` and `static/menu.js`, which closes
  a menu after a link to a section of the same page.
- **Its pictures come from the real screens**, with sample data.
- **It measures a visit only after the visitor accepts.** Before that, and after
  a refusal, it loads nothing from another host and sets no cookie, as the cookie
  guide of the Spanish data protection agency (AEPD) asks. So a visitor who
  refuses is not counted. Consent for advertising is always denied.
- **It counts only on `evcore.co`**, so a copy on another host does not.
- **It says what is missing.** A feature that does not work yet is on the page
  Roadmap only, or the text says that it comes later.

Google Analytics counts the pages, the scrolls, the downloads and the links to
other sites by itself. The site also sends these events, and the page Privacy
names what they hold:

| Event          | Parameters                            | When                                                 |
| -------------- | ------------------------------------- | ---------------------------------------------------- |
| `click_link`   | `link_text`, `link_url`, `link_place` | The visitor follows a link                           |
| `open_github`  | The same                              | The link goes to a repository of EVCore              |
| `open_menu`    | `menu_name`                           | A menu of the header opens                           |
| `read_section` | `section_name`                        | The title of a section is on the screen for a second |
| `copy_code`    | `code_text`, the first line           | The visitor copies code                              |

`open_github` and `copy_code` are key events in the property. A new parameter
needs a custom dimension there.
