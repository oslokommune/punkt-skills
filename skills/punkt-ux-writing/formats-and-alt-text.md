# Formats & Alt Text

Sources: [Slik skriver vi for nett](https://punkt.oslo.kommune.no/latest/god-praksis/slik-skriver-vi-for-nett/) and Språkrådet's writing rules.

## Formats (Norwegian)

| Type | Format | Example |
| ---- | ------ | ------- |
| Date | dd.mm.åååå | 18.04.2026 |
| Time | hh:mm with a colon | 15:30 |
| Time span | en dash, no spaces | 08:00–16:00 |
| Amount | space as thousands separator, comma for decimals, unit after | 12 500,50 kr |
| Phone | groups of two, mobile numbers too (Språkrådet's rule since 2019) | 21 80 21 80, 92 45 48 34 |
| Percentage | space before % | 25 % |

Write dates out in running text when that's clearer ("torsdag 10. desember"), and be consistent within a page.

## Alt text

- Describe what the image shows or means *in this context*.
- Don't start with "Bilde av" or "Foto av". Screen readers already announce that it's an image.
- Decorative images that add no information get an empty alt (`alt=""`).
- Complex images (charts, maps, diagrams) get a short alt text plus an explanation nearby in the text.
- Never put essential text inside an image.
- Icons inside buttons or links: either the visible text is enough and the icon is `aria-hidden`, or an icon-only control needs an accessible name that says what it does ("Lukk", "Slett vedlegg").

## Translation

- English uses Oxford English.
- Set `lang` on the page, and on any parts in another language.
- Translate Punkt's built-in strings with `setPktStrings()`. Keep placeholders such as `{min}`, and call `resetPktStrings()` before switching to a partly translated language. See [strings.md](../punkt-components/strings.md).
