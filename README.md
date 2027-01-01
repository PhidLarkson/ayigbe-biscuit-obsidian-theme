# Jali

An [Obsidian](https://obsidian.md) theme with paper by day, deep blue by night, and one warm light.

A jali is a pierced screen from South Asian and Islamic architecture. It doesn't block light, it shapes it. This theme follows the design of [JALI](https://github.com/PhidLarkson), my research lab working on language, sight and distance.

![Jali in light mode](docs/light.png)

![Jali in dark mode](docs/dark.png)

- **Ink speckle.** Every note opens with a small printed landscape: a sun over the day, a moon over the night. It scrolls away as you write, and no text ever sits on it.
- **Waves, not rules.** Dividers, tables and quotes are drawn as waves. The page meets the sidebar in a cloud edge.
- **Small openings.** Bullets are stars. A finished task is a braille dot, pressed in ink.
- **Made for our languages.** Headings are in Gentium and text is in Noto Sans, both with the letters for Twi, Ewe and Ga: ɛ ɔ ŋ ɖ ƒ ɣ ʋ.
- **Light.** One file of about 150 KB, with the fonts and pictures inside. Nothing is downloaded while you use it.

![Writing in Jali](docs/writing.png)

## Install

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/PhidLarkson/jali-obsidian-theme/releases/latest).
2. Put them in `<your vault>/.obsidian/themes/Jali/`.
3. In Obsidian, open **Settings → Appearance** and choose **Jali**.

If you've set your own fonts there, they are used for your text. Clear them to see the theme's.

## Make it yours

Every colour is set once, at the top of `theme.css`. To change something without touching the theme, add a CSS snippet:

```css
body { --header: 0px; }              /* hide the picture */
.theme-light { --light: #d5daf5; }   /* a cooler highlight */
```

This theme used to be called Ayigbe Biscuit. That version is still in the [2.0.0 release](https://github.com/PhidLarkson/jali-obsidian-theme/releases/tag/2.0.0).

## License

The theme is [MIT](LICENSE). The fonts inside it are under the [SIL Open Font License](OFL.txt).
