# Chat Style for Tern

Make Korean headings and **bold text** stand out in [Tern](https://stencil.so/tern) agent chats on macOS. This CSS-only plugin uses Apple SD Gothic Neo for Korean and can tint bold text to match the current theme.

**Before**

<img src="images/before.png" width="416" alt="Korean deployment summary with little contrast between emphasis and body text">

**After** · Markdown colors set to **Theme**

<img src="images/after.png" width="416" alt="The same Korean heading in bold, with blue emphasis on 테스트를 통과 and 변경 사항 검토">

## Install

```sh
tern plugin install github.com/nahwan-kim/tern-chat-style
```

If you already cloned the repository, run `tern plugin link .` from its root **instead**.

## First use

1. In Tern, set **Markdown colors** to **Theme** for tinted emphasis.
2. Open an agent reply containing Korean Markdown. Here is the source for the comparison above:

```markdown
## 배포 결과

모든 **테스트를 통과**했습니다. 다음 단계는 **변경 사항 검토**입니다.
```

The font change works independently of the color setting. Choose **Plain** if you want the heavier Korean text without the tint.

## How it works

Geist has no Korean glyphs. The default fallback can leave Korean headings and bold text looking like regular body text. [chat.css](chat.css) puts Apple SD Gothic Neo directly after Geist in Tern's surface font stack, so Korean can use its SemiBold and Bold weights.

In Theme mode, bold text in **any language** mixes the theme's heading and body colors. The exact shade depends on your theme.

## Limitations

This targets macOS desktop surfaces, not terminal grid text. The phone apps do not load desktop plugins. [window.luau](window.luau) is the entry point Tern requires; all styling lives in CSS.

## License

[MIT](LICENSE)
