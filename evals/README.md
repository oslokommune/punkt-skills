# Evals for Punkt-skillsene

Hver skill i `skills/` har minst tre evals her. En eval er en case: en forespørsel slik en bruker ville skrevet den, og gradere som sjekker at riktig skill slo inn og at svaret er riktig. Evalsene kjøres med `claude plugin eval` og speiles til [oslokommune/punkt-skills](https://github.com/oslokommune/punkt-skills) som `evals/` sammen med skillsene.

## Kjøre evals

Krever Claude Code 2.1.269 eller nyere. Sjekk med `claude --version`, oppgrader med `claude update`.

```sh
npm run eval-skills                                                   # Alle caser, tre kjøringer med og uten skillsene
npm run eval-skills -- --tag punkt-form-design --runs 1 --ablation none   # Én skill, én kjøring
npm run eval-skills -- --case six-options --runs 1 --ablation none        # Én case
npm run eval-skills -- --runs 1 --ablation none -j 4 --max-cost-usd 20    # Alle caser én gang, fire om gangen, med kostnadstak
```

Alt etter `--` går videre til `claude plugin eval`. `claude plugin eval --help` viser alle valgene.

Hver kjøring er en ekte Claude-sesjon på din konto. Én runde med alle caser (`--runs 1 --ablation none`) koster noen få dollar. Hele suiten, med tre kjøringer per case og en kjøring uten skillsene til sammenligning, koster flere titalls dollar.

Kjør evalsene for en skill når du har endret description eller core rules i `SKILL.md`, og før en release av pluginen.

## Lese resultatet

Rapporten havner i `skills-evals/results/<tidspunkt>/report.html`, med rådata i `aggregate-result.json`. Mappen er gitignored.

- Hver case får en score fra 0 til 1, andelen gradere som passerte. Kommandoen avslutter med kode 1 hvis en case scorer under 1.
- **`skill-fired` feiler:** skillens description slår ikke inn på denne formuleringen. Fiks description i `SKILL.md`, ikke casen.
- **En `llm`-grader feiler, men svaret ser riktig ut:** dommeren er en liten modell (Haiku) som kan ta feil. Kjør casen igjen med `--judge-model sonnet`. Tar den fortsatt feil, stram inn rubrikken eller flytt faktasjekken til en `regex`-grader.
- **Uten `--ablation none`** kjøres hver case også uten skillsene. Rapporten viser da `WITH`, `W/OUT` og `Δ`, altså hva skillene tilfører. `skill-fired` teller ikke med i scoren i den modusen, siden den aldri kan passere uten skillsene.

## Struktur

```text
skills-evals/
├── <skill>/
│   └── <case>/
│       ├── prompt.md          # frontmatter: tag og grenser; brødtekst: forespørselen
│       └── graders/
│           ├── skill-fired.md # sjekker at skillen slo inn
│           └── <navn>.md      # sjekker svaret
├── negative/                  # caser der ingen Punkt-skill skal slå inn
└── results/                   # skrives av hver kjøring, gitignored
```

## Skrive en ny case

1. Lag en mappe `skills-evals/<skill>/<case-navn>/`.
2. Skriv `prompt.md`. Tag er skillnavnet, slik at `--tag` velger én skill:

   ```markdown
   ---
   description: 'Hva casen tester, for mennesker'
   tags: [punkt-form-design]
   max_turns: 15
   allowed_tools: [Read, Glob, Grep, Skill]
   ---

   In a Punkt form, users choose exactly one of six transport options. Which input component should I use?
   ```

3. Legg til `graders/skill-fired.md`. Bytt ut skillnavnet:

   ```markdown
   ---
   type: tool_used
   tool: Skill
   input_match: '"skill"\s*:\s*"(?:[\w-]+:)?(?:punkt-form-design)"'
   ---
   ```

4. Legg til én eller flere gradere for svaret. Bruk `regex` for eksakte fakta, og `llm` bare for vurderinger:

   ```markdown
   ---
   type: regex
   pattern: 'pkt-cell--span4-laptop-up'
   ---
   ```

   ```markdown
   ---
   type: llm
   ---

   PASS if it recommends Select because there are more than five options.
   FAIL if it recommends a radio group.
   ```

5. Kjør casen én gang: `npm run eval-skills -- --case <case-navn> --runs 1 --ablation none`.

### Regler for gode caser

- **Skriv som en bruker.** Ikke nevn skillen i prompten. Bland norsk og engelsk, slik brukerne gjør.
- **Test noe Claude ikke vet uten skillen.** Punkt-spesifikke fakta, valg og fallgruver. En case Claude klarer uten skillen sier ingenting om skillen.
- **Prompten må stå på egne ben.** Hver kjøring starter i en tom mappe uten monorepoet, `CLAUDE.md`, innstillingene dine eller andre plugins, og har bare lese-verktøyene. Dev-skillenes caser kan altså ikke lese kildekoden. Svaret graderes fra siste melding.
- **Fakta i `regex`, ikke i rubrikken.** En `regex` er gratis og gir samme svar hver gang. En `llm`-rubrikk skal ha konkrete PASS- og FAIL-vilkår og godta ulik ordlyd.
- **Avgrens forbud til selve koden.** `match: not_contains` på `required-tag` feiler et godt svar som advarer mot `required-tag`. Skriv heller `'<pkt-textinput[^>]*\brequired-tag\b'`.
- **Test en ny `regex` mot et riktig og et feil svar** før du kjører casen. Mønstrene er JavaScript-regex; bruk `flags: i` i stedet for `(?i)`.
- **Sjekk fakta mot kildekoden.** Graderne koder fakta. Når koden endrer seg, for eksempel et attributtnavn eller en fokusstil, oppdaterer du graderen i samme endring.

## Grader-typer

| Type        | Bruk                                              | Viktige felt                                                        |
| ----------- | ------------------------------------------------- | ------------------------------------------------------------------- |
| `tool_used` | At en skill slo inn, eller at den ikke gjorde det | `tool`, `input_match`, `min`, `max`, `arm: both` for negative caser |
| `regex`     | Eksakte fakta i svaret                            | `pattern`, `flags`, `match: not_contains`                           |
| `llm`       | Vurderinger som ikke lar seg matche               | Rubrikken i brødteksten                                             |

`tool_order`, `file_exists` og `baseline` finnes også. Hele formatet er beskrevet i [Test plugins with evals](https://code.claude.com/docs/en/plugin-evals.md).

## Hvordan det henger sammen

- `claude plugin eval` krever en plugin, og monorepoet er ingen plugin. [`scripts/eval-skills.mjs`](https://github.com/oslokommune/punkt/blob/main/scripts/eval-skills.mjs) lager derfor en midlertidig plugin med `.claude-plugin/plugin.json`, en kopi av `skills/` og denne mappen som `evals/`. Deretter kjører det `claude plugin eval` på den og skriver rapporten hit.
- [`skills-mirror.yaml`](https://github.com/oslokommune/punkt/blob/main/.github/workflows/skills-mirror.yaml) kopierer mappen, uten `results/`, til `evals/` i punkt-skills. Der virker `claude plugin eval .` direkte fra roten av en klone.
