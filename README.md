# Chat Style for Tern

A CSS-only [Tern](https://stencil.so/tern) plugin for agent chats:

- **Korean bold.** Tern draws chat prose in Geist, which has no Korean glyphs, and Korean fell back to a face
  that stayed regular, so `**bold**` text and headings in Korean looked plain. The plugin puts Apple SD Gothic
  Neo right after Geist in `--sans` on surface regions, so Korean takes its SemiBold and Bold cuts.
- **Bold in color.** With Markdown colors set to Theme, bold text takes a lighter shade of the theme's heading
  color (`--omp-mdHeading` mixed with the text color), in whatever theme is chosen.

The rules are in `chat.css`; `window.luau` is empty because Tern needs an entry to load a plugin.

## Install

```sh
tern plugin link .
```

macOS only (Apple SD Gothic Neo). The phone apps don't load it.

## License

MIT
