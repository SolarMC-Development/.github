# Teams, adgang og projektstandard

## Ansvar og adgang

Organisationsejere administrerer medlemskab, sikkerhed, økonomi og overordnede indstillinger. Ejerskab tildeles kun til personer, der reelt skal have fuld kontrol.

| Team | Ansvar | Rolle pr. relevant kodearkiv |
| --- | --- | --- |
| Vedligeholdere | Teknisk ansvar, kodegennemgang og udgivelser | Maintain |
| Udviklere | Udvikling, test og dokumentation | Write |
| Kvalitetssikring | Fejlrapporter, test og prioritering af forslag | Triage |

Medlemmer får som udgangspunkt **ingen automatisk adgang** til private kodearkiver. En ejer tildeler adgang gennem det relevante team og kun til de projekter, personen arbejder på. Teammedlemskab giver ikke automatisk adgang til alle organisationens kodearkiver. Teamroller giver heller ikke server- eller produktionsadgang.

Teams er synlige for organisationens medlemmer og kan nævnes i samtaler. Teamstruktur og kodearkivadgang administreres af ejere. Ved fratrædelse fjernes medlemskab og øvrige relevante adgangsveje.

## Nye projekter

1. Aftal formål, ansvarlig vedligeholder og synlighed med en ejer. Brug private kodearkiver til intern kode og konfiguration; hemmeligheder opbevares særskilt.
2. Brug et kort og beskrivende navn, standardgrenen `main` samt en dansk beskrivelse.
3. Tilføj README med formål, krav, lokal opsætning, bygge- og testkommandoer samt understøttede versioner.
4. Tildel nødvendige teams roller efter tabellen. Undgå direkte personadgang, hvor teams er tilstrækkelige.
5. Vælg licens bevidst for projektet. Offentlig synlighed betyder ikke automatisk fri genbrug.
6. Tilføj projektspecifik `.gitignore`, eventuel `CODEOWNERS`, afhængighedsopdateringer og relevante test. Disse arves ikke automatisk fra dette arkiv.
7. Begræns automatiseringens adgang til det nødvendige. Brug GitHub Secrets til nødvendige hemmeligheder, og giv ikke ukendt kode adgang til dem.
8. Brug pull requests og kodegennemgang. Beskyt standardgrenen, hvor abonnementet understøtter det.

## Gratisplanens grænser

Organisationen skal forblive på GitHub Free. Aktiver ikke betalingsfunktioner, prøveabonnementer eller forbrugsbaserede tilkøb uden en særskilt beslutning fra en ejer.

GitHub Free understøtter beskyttede grene i offentlige kodearkiver. Håndhævet grenbeskyttelse i private organisationsarkiver kræver en betalt plan. I private gratisarkiver skal teamet derfor følge den aftalte proces for pull requests og kodegennemgang, men den er ikke teknisk håndhævet af en grenregel.

GitHub Actions, lager og andre tjenester kan have forbrugsgrænser. En ejer skal kontrollere budgetter og holde eventuelt betalt ekstraforbrug blokeret. Automatisering opsættes først, når den giver konkret værdi for projektet.

Kilder: [Beskyttede grene](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Fælles vejledningsfiler](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
