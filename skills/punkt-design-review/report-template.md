# Report Template

Write the report in the user's language. The template is in Norwegian because most Punkt teams work in Norwegian; translate the headings if the user writes in English.

## Severity

| Level | Meaning |
| ----- | ------- |
| **Kritisk** | Blocks a task or excludes users: WCAG A/AA failure, keyboard trap, unlabelled field, data loss |
| **Høy** | Causes errors or serious confusion: wrong component, misleading text, missing error handling, disabled submit |
| **Middels** | Inconsistent with Punkt or adds friction: custom styling, off-scale spacing, weak hierarchy, vague text |
| **Lav** | Polish |

## Template

```markdown
## Designgjennomgang: <side eller komponent>

**Formål og hovedoppgave:** …
**Sjekket:** 360 / 768 / 1024 / 1280 px, 200 % zoom, tastatur, axe, (VoiceOver)

### Oppsummering
2–4 setninger: helhetsinntrykk og de tre viktigste tingene å fikse.

### Funn
| # | Alvorlighet | Område | Funn | Hvorfor det betyr noe | Forslag (Punkt) |
|---|---|---|---|---|---|
| 1 | Kritisk | UU | «Send inn» er deaktivert til skjemaet er gyldig | Brukere får ikke vite hva som mangler, og tastaturbrukere når ikke knappen | Hold knappen aktiv, valider ved innsending og vis feiloppsummering |
| 2 | Middels | Visuelt | Knappene er høyrejustert | Vanskeligere å finne for brukere med forstørrelse | Venstrejuster, rekkefølge primær → sekundær |

### Det som fungerer bra
- …

### Ikke verifisert
- (for eksempel VoiceOver på iOS, brukertest)
```

## Rules

- Sort findings by severity, with the most important first.
- Make each finding concrete: name the element and point to the code location or screenshot.
- Mark anything you couldn't check as *not verified* rather than passing it.
- Keep the report short enough to act on. Group repeated issues into one finding.
