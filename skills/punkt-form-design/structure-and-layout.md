# Structure & Layout

Sources: [17 tips for å lage et godt skjema](https://punkt.oslo.kommune.no/latest/god-praksis/skjemadesign/) and the [Skjema](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/maler/skjema-mal/) template.

## Before the first field

- **H1 that names the task**, for example "Søk om redusert foreldrebetaling", followed by a short ingress.
- **A blue messagebox** titled "Før du starter" or "Før du fyller ut", listing:
  - how long it takes, in steps or minutes ("5 steg, cirka 3–4 minutter")
  - what the user needs to have ready (documents, dates, IDs, account numbers)
  - who can apply (eligibility)
- If users may need to fetch documents along the way, let them save and come back later.

## Ask only what you need

- Question every field. Don't add "standard" fields just because they're nice to have.
- Don't ask for what you can work out or already have. A postnummer gives the poststed, and a fødselsnummer gives the birth date. Where possible, fetch data from public registers (Folkeregisteret, Altinn) instead of asking.
- Be careful with questions about gender. Use inclusive options, and only ask if you need to.
- Shorter forms are completed more often.

## Layout

- **One column.** Stack fields vertically and left-align them. Allowed exceptions from tablet up: postnummer + poststed on one row (3 + 9 columns), and country code + phone number.
- **About 500px wide.** Use `pkt-container--phablet` or `pkt-grid--phablet`, with fields at `pkt-cell--span12`. Sections may span 10 columns from tablet up.
- **Field width matches the expected input.** A phone number is about 8 digits wide, a postnummer 4 and a CVC 3. Use full width only for open text. On mobile, fields fill the screen.
- **Group related fields** under H2 section headings ("Informasjon om deg", "Om turen"). Use fieldset-based groups for related radios and checkboxes. Split long forms into steps.
- **Keep one input size.** Use `medium` except in dense expert tools, and don't mix sizes in one form.
- **Spacing:** gaps of `size-24` on mobile and `size-32` from tablet up between fields and blocks (`pkt-grid--gap-size-24 pkt-grid--gap-size-32-tablet-up`).

## Skeleton (React)

```tsx
<main className="pkt-container pkt-container--phablet">
  <h1 className="pkt-txt-36 pkt-txt-54--tablet-up">Påmelding til fjelltur</h1>
  <p className="pkt-txt-20-light pkt-txt-24-light--tablet-up mb-size-24">
    Det tar 3–4 minutter å melde seg på.
  </p>

  <PktMessagebox skin="blue" title="Før du fyller ut">…</PktMessagebox>

  <form noValidate onSubmit={handleSubmit} className="pkt-grid pkt-grid--gap-size-24 pkt-grid--gap-size-32-tablet-up mt-size-32">
    <section className="pkt-cell pkt-cell--span12">
      <h2 className="pkt-txt-26 pkt-txt-36--tablet-up mb-size-24">Informasjon om deg</h2>
      <PktTextinput id="fornavn" name="fornavn" label="Fornavn" autoComplete="given-name"
        hasError={!!errors.fornavn} errorMessage={errors.fornavn} />
      {/* … */}
    </section>

    <section className="pkt-cell pkt-cell--span12">
      <PktCheckbox id="samtykke" name="samtykke"
        label="Jeg samtykker til at Oslo kommune behandler opplysningene mine" />
    </section>

    {showSummary && (
      <div className="pkt-cell pkt-cell--span12" ref={summaryRef} tabIndex={-1}>
        <PktAlert skin="error" title="Vi mangler informasjon fra deg">…links to fields…</PktAlert>
      </div>
    )}

    <div className="pkt-cell pkt-cell--span12">
      <PktButton type="submit" fullWidthOnMobile>Send inn påmelding</PktButton>
    </div>
  </form>
</main>
```

The wrapper `div` around the alert gets focus after a failed submit (`summaryRef.current?.focus()`). Split each section into its own component in a real application.
