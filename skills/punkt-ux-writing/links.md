# Links

Source: [Merking av lenker](https://punkt.oslo.kommune.no/latest/god-praksis/merking-av-lenker/). Component props are in [link.md](../punkt-components/link.md).

## Link text

- **Describe where the link goes.** It must make sense on its own, because screen-reader users often browse a list of links.
- Front-load the important words, especially in lists and menus.
- Keep it as short as possible.
- Don't use "klikk her", "gå til", "les mer" or the word "lenke". Screen readers already say "lenke".
- Never use a raw URL as link text.
- Don't give links to different destinations the same text on one page.
- A heading can work as link text, as in clickable cards and link cards.

| Avoid | Write |
| ----- | ----- |
| "Les mer" | "Les mer om skolefritidsordningen" or just "Skolefritidsordningen (SFO)" |
| "Klikk her for å søke" | "Søk om plass i SFO" |
| "https://www.skatteetaten.no/…" | "Skattekort for 2027 (skatteetaten.no)" |

## External links

- Name the destination in the text or in parentheses: "(skatteetaten.no)".
- Don't use the external-link icon. Users read it in different ways, and it's ambiguous. State the destination in text instead.
- Skip the marking when the context already makes the destination clear.

## New tabs

- Links open in the same tab by default.
- Open a new tab only if the user could be logged out or lose unsaved work. Then say so in the text: "(åpnes i ny fane)". Screen readers don't reliably announce `target="_blank"`.

## Files

- State the file type, and the size for large files: "Årsrapport 2025 (PDF, 4 MB)".
- If the link downloads the file, use the `download` attribute with a filename that shows the type, and say "Last ned" in the text.

## Language

From English content to Norwegian content, add "(in Norwegian)".

## Link or button?

Links navigate. Buttons act. Never use a link to save or submit. See [choosing components](../punkt-ux-design/choosing-components.md).
