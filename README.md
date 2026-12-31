# Skindet Bedrager

Dansk selskabsquiz: **Sexlegetøj eller køkkenredskab?**

Hold læser en anmeldelse, gætter om produktet er sexlegetøj eller et køkkenredskab, og først derefter afsløres svaret. Quizzen er en selvstændig HTML-fil uden eksterne afhængigheder og er lavet til nytårsaften og andre selskaber med voksne.

**Spil den her:** https://achilzes.github.io/Skindet-Bedrager/

## Sådan spilles det

1. På forsiden vælger man antal hold (2–8) og trykker start.
2. Quizzen har 25 spørgsmål (14 sexlegetøj og 11 køkkenredskaber). Hvert spørgsmål er en anmeldelse med 1–5 stjerner.
3. Holdene gætter. Et tryk på kortet afslører svaret: kategori, produktnavn, produktbillede og en kort beskrivelse. Et nyt tryk vender kortet tilbage.
4. Spilleder giver point til de hold, der gættede rigtigt, med knapperne under kortet. Flere hold kan få point i samme runde.
5. Efter spørgsmål 25 vises den endelige stilling og vinderskærmen.

På computer kan man bruge piletasterne til at gå frem og tilbage mellem spørgsmål. Escape lukker pointtavlen og wildcard-kortet.

## Point

- Et rigtigt svar giver **1 point** pr. hold.
- Point tildeles med knappen **+** ud for hvert hold under svaret. Knapperne er låst, mens point-animationen kører (ca. 2,4 sekunder).
- Point kan ikke gå under 0.

### Comeback-token

- Et hold, der ligger **5 point eller mere bag føreren**, kan bruge sin comeback-token.
- Tokenen giver **2 point i stedet for 1** og vises som knappen *COMEBACK-TOKEN · +2* ved holdet.
- Hvert hold har **én token pr. spil**.
- I pointtavlen viser hvert hold en status: *FØRER*, *DELER FØRING*, *COMEBACK KLAR*, *TOKEN BRUGT* eller *TOKEN LÅST*.

### Wildcards

Der er tre wildcard-kort, og hvert kort kan kun bruges **én gang pr. spil**.

| Kort | Effekt |
|---|---|
| DOBBELT OP | Det første hold, der får point på næste spørgsmål, får 2 point i stedet for 1. |
| COMEBACK-CHANCE | Et hold på sidstepladsen får 3 point på næste spørgsmål. Effekten gælder én gang. |
| ALLE MOD ALLE | På næste spørgsmål får alle hold med et rigtigt svar 2 point. |

Reglerne for wildcards:

- Man trækker et tilfældigt kort fra de kort, der ikke er brugt endnu.
- Kortet gælder altid for **det næste spørgsmål**.
- Der kan kun være ét wildcard aktivt ad gangen.
- Man kan ikke trække et wildcard på det sidste spørgsmål.
- Går man forbi det spørgsmål, kortet gælder for, uden at det er brugt, forsvinder effekten, og kortet kan ikke trækkes igen.

## Pointtavlen

Pointtavlen åbnes fra scorelinjen og bruges til at:

- omdøbe hold (op til 24 tegn),
- ændre antal hold (2–8) – spillet beder om bekræftelse, hvis hold med navne eller point fjernes,
- rette point med + og − (− kan kun bruges, når holdet har point),
- **nulstille point**: alle point sættes til 0, mens holdnavne og antal hold bevares,
- **genstarte quizzen**: starter forfra ved spørgsmål 1, nulstiller point, tokens og wildcards og bevarer holdnavne og antal hold.

Bemærk: + i pointtavlen følger de samme regler som knapperne under svaret, så et aktivt wildcard virker også her.

## Vinderskærmen

Efter det sidste spørgsmål trykker man på *SE DEN ENDELIGE STILLING*. Skærmen er lavet som en femstjernet anmeldelse (*5 ud af 5 stjerner · Nytårsaftenens dom*) og afsløres i tre trin: stjerner, citatet med vinderen og til sidst stillingen og knapperne.

- **Vinder:** *"Hård start, våd afslutning. [Hold] leverede. Kan varmt anbefales. 🍆💦"*.
- **Uafgjort:** Er flere hold på samme point i toppen, vises i stedet en tekst om, at ingen kan kåres uden en skål først.
- **Stilling:** Alle hold vises med point. Holdene i toppen er grønne, de øvrige er rosa.
- **Stemning:** Der falder sne og nytårskonfetti bag teksten, og et konfettiudbrud markerer vinderen. Animationen slås fra, hvis enheden har *Reducer bevægelse* slået til.
- **Knapper:** *Se sidste spørgsmål* lukker skærmen. *Spil igen* genstarter quizzen.

## Autolagring

Point, holdnavne, antal hold, brugte tokens og wildcards gemmes løbende i browserens lokale lagring (`localStorage`). Opdaterer man siden eller lukker fanen, fortsætter spillet, hvor man slap. Lagringen er knyttet til den enkelte browser og enhed.

## Teknik og mobil

- Hele quizzen er **én fil**: `index.html` (ca. 1,5 MB, billeder er indlejret). Den kræver ingen internetforbindelse, ingen biblioteker og ingen server.
- Bygget til mobil med særskilt forside, plads til iPhones notch og hjemmeknap (safe areas), store knapper, kompakt scorelinje og et liggende layout. Desktop-versionen er holdt adskilt.
- Quizzen er testet med automatiske tests i en browseremulering. Den er endnu ikke afprøvet på en fysisk iPhone.

## Versioner

- **V24** er den godkendte stabile desktop-reference.
- **V27** er den store vinderafsløring (desktop).
- **V28** tilføjer mobilversionen: mobilforside, safe areas, større knapper, kompakt scorelinje og liggende layout.
- **V29** har nye anmeldelsestekster til spørgsmål 4, 6, 11, 13 og 20.
- **V30** gør point-animationen ca. en tredjedel kortere (ca. 3,5 til ca. 2,4 sekunder).
- **V31** har en ny vinderskærm i anmeldelsesstil.
- **V32** lægger knapperne på vinderskærmen ved siden af hinanden på mobil.
- **V33** har det nye vindercitat med 🍆💦 samt sne og nytårskonfetti. `index.html` er denne version.

V25 er bevidst udeladt, og V26 er en rollback-kopi af V24. Se `docs/CHANGELOG.md` og `docs/PROJECT_DECISIONS.md` for historik og beslutninger.

## Projektstruktur

- `index.html` – quizzen (V33).
- `docs/CHANGELOG.md` – versionshistorik.
- `docs/PROJECT_DECISIONS.md` – godkendte beslutninger og arbejdsregler.

Ældre versioner (fx V27) ligger endnu ikke i dette repository.

## Designprincipper

- Minimalistisk, varm råhvid identitet, der går igen på forside, quiz og vinderskærm.
- Ingen emojis i brugerfladen. Eneste undtagelse er 🍆💦 i vindercitatet fra V33, som er ejerens eget valg.
- Spørgsmål, produktbilleder, produktinformation, wildcards og autolagring bevares, medmindre andet aftales.
