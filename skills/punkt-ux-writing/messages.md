# Messages

Sources: [Slik lager du gode feilmeldinger](https://punkt.oslo.kommune.no/latest/god-praksis/gode-feilmeldinger/) and the [404-side](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/maler/404-side/) template. Which component shows each message, and when, is in [UI States & Feedback](../punkt-ux-design/ui-states.md).

## Errors

A good error message is **specific, tailored and short**, and always says how to fix the problem. When and where to show errors is in [Validation & Error Messages](../punkt-form-design/validation-and-errors.md).

| Avoid | Write |
| ----- | ----- |
| "Ugyldig verdi" | "Skriv inn postnummeret med fire siffer, for eksempel 0150" |
| "Feltet er påkrevd" | "Skriv inn fornavnet ditt" |
| "Noe gikk galt" | "Vi fikk ikke lagret søknaden. Prøv igjen om noen minutter. Det du har fylt ut er tatt vare på." |
| "Feil format" | "Skriv datoen slik: 18.04.2026" |
| "Du har valgt feil" | "Velg hvordan du skal reise" |

- **User error:** be direct and helpful, without blame or apology. "Datoen må være etter 01.01.2026."
- **System error:** apologise briefly ("Beklager …"), say what to do next, and reassure the user that their data is safe if it is.
- Use plain language and active sentences. Suggest the correct value where you can, for example for misspellings.
- **Never:** "Noe gikk galt" on its own, "Ugyldig input", "Feil!", bare error codes, "Du har gjort en feil", or humour.
- **Error summary title:** "Vi mangler informasjon fra deg", as in the Skjema template.

## Success

Confirm what happened and what comes next.
- "Søknaden er sendt. Du får svar på e-post innen 3 uker."
- "Endringene er lagret."

## Warnings and service messages

Say what is affected, when, and what the user should do.
"Min side er utilgjengelig torsdag 10.12. kl. 18:00–22:00 på grunn av vedlikehold. Send inn søknaden før eller etter dette."

## Empty states

Say what's empty, why if that helps, and what the user can do.
- First use: "Du har ingen søknader ennå." + the button "Start ny søknad"
- No results: "Ingen treff på «parkering sone 3». Sjekk stavemåten eller fjern noen filtre."

## Loading

For waits over about 4 seconds, say what is loading: "Laster inn oversikt over søknader …"

## Confirming destructive actions

- The title is the question: "Vil du slette utkastet?"
- Explain the consequence: "Det du har fylt ut blir borte, og kan ikke hentes tilbake."
- The button repeats the verb: "Slett utkast". The secondary button is "Avbryt".

## Disabled or unavailable

Always explain why, and what the user can do: "Du kan endre søknaden fram til 15.01.2027. Etter det må du kontakte bydelen."

## 404

Write clearly and lightly; a light tone takes the edge off a broken link. A little playfulness is fine within Oslo kommune's branding and language profile. What the page must contain is in [Layout & Page Patterns](../punkt-ux-design/layout-and-page-patterns.md#not-found-404).
