# Ayigbe Biscuit

A calm [Obsidian](https://obsidian.md) theme: pale dough, toasted edges and a flick of ink.

It is named after Ayigbe biscuit, the crisp coconut and cassava biscuit made by the [Ewe people](https://en.wikipedia.org/wiki/Ewe_people) of Ghana. Each one has a sun pressed into the middle, and so does every task you finish.

![Ayigbe Biscuit in light mode](docs/light.png)

![Ayigbe Biscuit in dark mode](docs/dark.png)

- **One speckled sheet.** No borders around panels, so your notes are the only thing that stands out.
- **The sun.** It marks finished tasks and sits in the middle of every divider.
- **Easy to read.** Text and code colours are chosen for contrast in both light and dark.
- **Light.** One CSS file of about 18 KB. No fonts, images or scripts to download.

![Editing a note](docs/editing.png)

## Install

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/PhidLarkson/ayigbe-biscuit-obsidian-theme/releases/latest).
2. Put them in `<your vault>/.obsidian/themes/Ayigbe Biscuit/`.
3. In Obsidian, open **Settings → Appearance** and choose **Ayigbe Biscuit**.

It uses JetBrains Mono if you have it, then IBM Plex Mono or your system's monospace font. You can pick any font in the same settings page.

## Make it yours

Every colour is set once, at the top of `theme.css`. To change one without touching the theme, add a CSS snippet:

```css
.theme-light { --toast: #3a6080; }   /* links, buttons and suns */
body { --ink: none; --ink-page: none; }   /* no speckle */
```

Ideas and pull requests are welcome.

<p align="center"><img src="https://github.com/user-attachments/assets/af598c5c-0ebe-4114-b1bc-58350c37d125" width="360" alt="A pile of Ayigbe biscuits, each with a sun pressed into it"></p>

## License

[MIT](LICENSE)
