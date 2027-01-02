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

omp's yes/no card questions also get shorter cards, because Tern's 400px minimum pushed the answer buttons out of small windows and phone screens. Cards are smallest in windows up to 960px wide or 760px tall, and a question that is still too long scrolls.

omp's question forms take at most 40% of the window height (up to 60% in low windows), so you can read and scroll the chat behind them. The questions scroll inside the form, and **Cancel** and **Submit** stay visible on phones too.

## Limitations

This targets agent chat surfaces, not terminal grid text. A phone gets these styles from the computer it is connected to, so install the plugin on every computer you connect to. The font rule needs Apple SD Gothic Neo on the device that draws the chat. [window.luau](window.luau) is the entry point Tern requires; all styling lives in CSS.

## License

[MIT](LICENSE)
