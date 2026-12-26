# Skindet Bedrager

Dansk selskabsquiz: **Sexlegetøj eller køkkenredskab?**

Dette repository er projektets versions- og kildekodelager. Projektet er udviklet som en selvstændig HTML-quiz med holdstyring, point, wildcard-kort og en afsluttende vinderpræsentation.

## Versioner og beslutninger

- **v24** er den godkendte stabile desktop-reference.
- **v27** er den seneste arbejdsversion med en stor vinderafsløring.
- **v25** er bevidst udeladt.
- **v26** er en rollback-kopi af v24 og udelades for at undgå dubletter.
- Mobiludvikling skal holdes adskilt fra desktop-versionen, så den godkendte weboplevelse ikke ændres.

## Projektstruktur

- `releases/` – historiske versioner.
- `docs/CHANGELOG.md` – versionshistorik.
- `docs/PROJECT_DECISIONS.md` – godkendte beslutninger og arbejdsregler.

## Vigtig status

Repository er oprettet og dokumentationsgrundlaget er lagt ind. Selve HTML-kildefilerne skal stadig overføres fra den lokale projektpakke, før quizzen kan køres direkte fra dette repository.
