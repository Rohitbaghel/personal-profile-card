# Personal profile card

A responsive profile card for **Rohit Baghel**, Software Engineer at **AveFold**. It highlights React, TypeScript, and Node.js alongside a pixel-art landscape that changes from sunset to moonlight.

The entire page lives in [`index.html`](./index.html), including the CSS, vanilla JavaScript, and inline SVG artwork. It works offline without a build step or external dependencies.

## Open the card

Download or clone the repository, then open `index.html` in a browser.

To serve it locally with Python 3, run this command from the repository folder and visit [localhost:8000](http://localhost:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Try it

- **Switch themes.** The card follows your system theme until you choose one with the sun or moon button. When storage is available, it saves your choice in `localStorage` and applies it before the page appears on your next visit.
- **Copy the email address.** Choose **Copy email** to copy `rohit@rohitbaghel.in`. If the browser blocks clipboard access, the card reveals a read-only field for manual copying.
- **Use the keyboard.** Press `Tab` to move between controls and `Enter` or `Space` to activate a button. The card respects your device’s reduced-motion setting.

## Customize the card

Edit [`index.html`](./index.html) and refresh the browser to see your changes.

| To change | Edit |
| --- | --- |
| Name and role | The heading and paragraph in `<header>`, the page title, and the meta description |
| Email address | The text inside `<textarea id="email">` |
| Skill badges | The three list items and their SVG icons in `<ul class="skills">` |
| Colors and background glow | The CSS custom properties in `:root` and `[data-theme="dark"]` |
| Portrait and landscape | The inline SVGs with the `avatar` and `landscape` classes, including the portrait’s accessible label |
