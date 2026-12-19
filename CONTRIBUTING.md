# Work on the documentation

You can edit a page right on GitHub: click **Edit this page** at the end of the page. For bigger changes, it helps to see the result on your own computer first.

## See your changes

You need [Node.js](https://nodejs.org/) 20 or newer.

```bash
npm install
npm start
```

This builds the documentation with [Retype](https://retype.com/), the program that also makes the website, and opens it in your browser. When you save a page, the browser shows the change.

To open no browser, for example on a server or in a script, use `npm start -- --no-open`. You can choose another port with `--port 5001`.

## Check it before you open a pull request

```bash
npm run build
```

The end of the output shows errors and warnings, for example when a link leads to a page or a heading that does not exist. Retype still succeeds if there are only warnings, so please read them.

The result is in the `.retype` folder. Do not commit it. The website builds itself after your pull request is merged.

## Good to know

* Every page is a Markdown file. The lines between `---` at its top set its icon, its address and its place in the menu.
* Put pictures into the `static` folder and link them with `/static/…`.
* Link to other pages with their file, for example `/Usage/worldinfo.md`. If the page moves, Retype tells you which links are broken.
* Add `templating: false` at the top of a page that shows macros like `{{user}}`. Otherwise Retype tries to fill them in.
