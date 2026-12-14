# AGENTS.md — Andersen Visuals

## 1. Projekt og arbejdsform

Dette repository (`andersen-visuals`) indeholder Vanja Andersens individuelle portfolio til 1. semesterprøven på multimediedesigneruddannelsen, Zealand. Portfolioen er en personlig faglig præsentation, ikke en virksomheds hjemmeside. Vanja ejer ikke Gullev Designs.

Formålet er at gøre det tydeligt, hvem Vanja er, hvad hun kan, hvordan hun arbejder, og hvilken værdi hun kan skabe. Primært fokus: grafisk design og digital markedsføring (herunder SoMe); webdesign er en supplerende kompetence. Målgruppen er især praktikansvarlige og ejere af små virksomheder, gerne 1–3 medarbejdere. Personaen Thomas er hypotetisk. Den ønskede handling er kontakt om praktik.

Skriv til Vanja på dansk. Forklar faglige og tekniske valg enkelt, konkret og på 1.-semesterniveau. AI er et værktøj, ikke en erstatning for Vanjas egne beslutninger og forståelse. Hun skal kunne forklare koden ved eksamen.

## 2. Obligatoriske eksamenskrav

Kilde: Zealands `1. semestereksamen.pdf`, afsnittene Opgave og projektramme, Krav til proces og Aflevering. Disse krav har forrang for tekniske forslag nedenfor.

- Lever et fungerende, responsivt website, som kan uploades til eget webhotel.
- Forside med tydelig call-to-action, mindst tre selvudviklede projekter, Om mig, uddannelse og relevant erfaring samt tydelig kontaktmulighed.
- Hver case skal kort vise udfordring, målgruppe og formål, egen rolle, vigtige procesdele, resultat og læring eller forbedringsmuligheder. Beskriv igangværende arbejde ærligt.
- Byg videre på målgruppe, professionel retning, research, koncept, værditilbud, persona, scenarie, user journey, moodboard, style tile og high-fidelity Figma-prototype.
- Brug AI som værktøj til at omsætte Figma til kode, undervisningens metoder og GitHub til versionsstyring. Vanja skal kunne forstå og forklare HTML og CSS.
- Test med mindst én relevant bruger: forstår brugeren profilen, finder vedkommende projekterne, og kan vedkommende se kontaktmuligheden? Tilpas løsningen efter testen. Egen prototypetest er ikke en erstatning.
- Synopsis: PDF, A4 højformat, maks. 4.800 tegn inklusive mellemrum (2 normalsider; ét tegn pr. billede). Forside, indholdsfortegnelse, litteraturliste, bilagsliste og bilag er undtaget. Forside med fuldt navn og links til Figma, GitHub, portfolio og evt. andre digitale produkter. Punktvis disposition, ingen problemformulering. Relevant pensum i litteraturlisten; underviserslides er ikke selvstændigt pensum. Modeller skal være selvdesignede. Kontrollér alle links og adgang inden aflevering.
- Aflevering: 21. december 2026 kl. 12.00 i Wiseflow. Intern arbejdsfrist 18. december. Den mundtlige prøve er 13.–14. januar 2027.

## 3. Figma er designgrundlaget

Designet er godkendt af Vanja. Brug Figma MCP til at læse de faktiske frames, tekster, mål, assets, farver, typografi og prototypeforbindelser før implementering. Hent screenshots som visuel reference, ikke som erstatning for rigtig HTML. Hvis MCP ikke virker, stop den berørte implementering, forklar problemet, og bed om den konkrete eksport eller reference. Gæt ikke designet.

Figma-fil: https://www.figma.com/design/WNP9xhYD92MaDYG0yjTXQg/Untitled

| Side | Desktop node-id | Mobil node-id | Foreslået HTML-fil |
|---|---|---|---|
| Forside | 16-52 | 76-717 | index.html |
| Mine projekter | 16-158 | 76-794 | projekter.html |
| JQ Steel | 16-215 | 76-853 | jq-steel.html |
| Bord4 | 16-279 | 76-907 | bord4.html |
| Pangea Park Falster | 16-343 | 76-961 | pangea-park.html |
| Gullev Designs | 56-417 | 76-1015 | gullev-designs.html |
| Om mig | 16-407 | 76-1069 | om-mig.html |
| 9nI | 70-321 | 76-1119 | 9ni.html |

Åbn en frame ved at tilføje `?node-id=<id>` til Figma-filens URL. Styleboard: `7-2`; typografisk style tile: `5-23`; wireframe-siden: `12-43`; moodboard: `9-2`. Desktop er designet ved 1440 px, mobil ved 390 px. Det er referencebredder, ikke faste sidebredder.

- Bevar godkendt tekst, layout, rækkefølge, billedkomposition og navigationsstruktur. Forsiden har hero med 9nI, fire udvalgte hovedcases, Om mig og fælles kontaktfooter. Projektoversigten har alle fem projekter. Kontakt er en tydelig CTA/footer, ikke nødvendigvis en særskilt side.
- 9nI er et igangværende projekt; logoudkastet er designet i Canva og mockuppen er AI-genereret. Projektet er ikke drevet af AI. Bevar den forklaring.
- Brug det endelige Andersen Visuals-logo med botaniske detaljer, ikke det gamle VA-monogram, selv hvis en ældre styleboard-skitse viser det.
- Bevar den forskudte projektkomposition på desktop og én kolonne på mobil. Brug de faktiske mobile frames, ikke en tilfældig nedskalering. Mobilens menupunkter er synlige i den godkendte prototype.
- Ingen større designændringer, nye sektioner eller ændrede tekster uden Vanjas godkendelse. Mindre tekniske tilpasninger til responsivitet og tilgængelighed skal forklares.

## 4. Visuel identitet

Primær palette (CSS custom properties):

| Rolle | Hex |
|---|---|
| Taupe | #BFA59A |
| Pudderrosa | #F2DBD5 |
| Blåviolet | #8187BF |
| Lavendel | #D8C4F2 |
| Dyb lilla | #211340 |
| Lys neutral baggrund | #F7F2ED |

Typografi: Kalnia Medium til overskrifter; Kedebideri Regular til brødtekst og Medium til relevante UI-elementer. Brug korrekte fontfiler/vægte fra lovlig kilde. Kontrollér størrelser mod Figma; style tile-arbejdsstørrelser (desktop/mobil): hero 80/44, H1 56/36, H2 40/28, H3 28/22, brødtekst 18/16 px. Hvis de godkendte frames afviger, følg frames og dokumentér afvigelsen. Brug passende fallback-fonte.

Kundespecifikke accentfarver (visuelt afledte arbejdsnuancer, ikke nødvendigvis officielle brandkoder):

| Projekt | Primær | Sekundær |
|---|---|---|
| JQ Steel | #0B4295 | #D52029 |
| Bord4 | #C4A45E | #24211F |
| Pangea Park Falster | #626B3B | #F2CB80 |
| Gullev Designs | #FFB51B | #101C30 |
| 9nI | #8E7963 | #BFAE99 |

Brug botaniske stregtegninger, bølger, cirkler, organiske former og overlappende farvefelter som i Figma. Dekoration må ikke konkurrere med projekterne eller blokere links. Genbrug de originale SVG-elementer, hvor muligt. Bevar kundernes visuelle identitet i deres arbejde.

## 5. Teknisk tilgang (projektets egne regler)

Skolens krav er forståelig HTML/CSS og GitHub; følgende er vores valgte, enkle implementering, ikke yderligere officielle eksamenskrav.

- Brug almindelig semantisk HTML5, CSS og kun nødvendig vanilla JavaScript. Ingen React, Vue, Tailwind, Bootstrap, Laravel, WordPress, Elementor, PHP-backend, npm-build eller andre frameworks uden særskilt godkendelse.
- Lav statiske HTML-sider, som fungerer direkte på et almindeligt webhotel, også i en undermappe. Brug relative interne links og asset-stier; ingen lokale maskinstier eller afhængighed af Figma MCP ved runtime.
- Brug `header`, `nav`, `main`, `section`, `article`, `footer` efter betydning. Ét meningsfuldt H1 pr. side og logisk overskriftshierarki. Links til navigation, knapper til handlinger. Sæt `lang="da"`, UTF-8 og viewport.
- Brug fælles CSS med custom properties til farver, typografi og relevante afstande. Brug CSS Grid/Flexbox, flexible bredder, max-width og få indholdsbaserede media queries. Undgå absolut positionering af hele layoutet; dekorative elementer kan positioneres separat. Undgå faste højder der klipper tekst, og vandret scroll.
- Skriv korte, forståelige CSS-klasser, konsistent navngivning, indrykning og danske kommentarer ved ikke-oplagte løsninger. Ingen minificeret, genereret eller unødvendigt kompleks kode. Undgå inline styles og dubleret CSS.
- Fælles navigation/footer skal være konsistente på alle statiske sider. Undgå JS-injiceret navigation som nødvendig for at bruge siden.
- Implementér kun diskrete animationer efter godkendelse, f.eks. hover eller dekorativ bevægelse. Ingen scroll-effekter der skjuler indhold. Respektér `prefers-reduced-motion`.
- Alle kontaktlinks skal fungere: `mailto:vanja.ander@gmail.com` og `tel:+4525599993`. Vis telefonnummeret som 25 59 99 93. Ingen opdigtede sociale links, kontaktformularer eller eksterne tjenester.
- Om mig: uddannet detailassistent med speciale i personligt salg, markedsføringsøkonom og nu studerende på multimediedesign på Zealand. Erfaring fra freelanceprojekter og tidligere fastansættelse som SoMe Manager og grafisk designer hos Pangea Park Falster. Tilføj ikke uoplyste årstal eller resultater.

## 6. Filer og mapper

Foreslået struktur (tilpas kun efter godkendelse):

```text
andersen-visuals/
  AGENTS.md
  README.md
  .gitignore
  index.html
  projekter.html
  om-mig.html
  jq-steel.html
  bord4.html
  pangea-park.html
  gullev-designs.html
  9ni.html
  css/
    style.css
  js/
    main.js          # kun hvis nødvendigt
  assets/
    images/
    svg/
    fonts/           # kun hvis lovlige lokale fontfiler anvendes
  docs/
    udviklingslog.md
    testlog.md
```

Brug små bogstaver, bindestreger og ASCII i filnavne. Organisér billeder efter projekt, hvis nødvendigt. Opret ikke tomme mapper/filer bare for at udfylde strukturen. README beskriver projektet, lokal visning og publicering. Dokumentationsfiler må ikke indeholde adgangskoder, private kundeoplysninger eller følsomme testdata. Upload kun webfiler til webhotellets offentlige mappe, ikke `.git`, `.idea`, interne logs eller konfigurationer.

## 7. Billeder og ophavsret

- Brug originale godkendte kundebilleder, mockups, portræt og grafiske elementer fra Figma eller Vanjas leverede filer. Offentliggørelsestilladelsen gælder skoleprojektet. Respektér øvrige licensvilkår.
- Ændr ikke logoer, tekst, mad, produkter eller design i kundematerialet. Beskær ikke vigtige detaljer. Bevar proportioner; brug `object-fit: contain` hvor det er nødvendigt. Ved mockups må perspektiv, lys, baggrund og skygger tilpasses uden at ændre originalgrafikken.
- Download/eksportér assets til lokale projektfiler. Brug ikke midlertidige Figma-URL'er som billedkilder på websitet. Brug ikke screenshots af komplette sider som website.
- Optimér billeder til web (WebP/JPEG/PNG/SVG efter behov), uden synligt kvalitetstab. Bevar gennemsigtighed og tekstlæsbarhed. Angiv billeddimensioner, og lazy-load billeder under folden; hero-billedet skal ikke lazy-loades.
- Mærk AI-genereret materiale korrekt, hvor det er relevant. Hvis en original mangler, dokumentér det og bed om den; generér ikke en falsk erstatning.

## 8. Tilgængelighed, responsivitet og test

Arbejd efter WCAG AA som projektets kvalitetsmål; påstå ikke fuld overholdelse uden faktisk test.

- Meningsfulde alt-tekster på informative billeder; `alt=""` på ren dekoration. Skjul dekorative SVG'er for hjælpemidler, hvor relevant.
- Sørg for tastaturnavigation, synlig fokusmarkering, logisk tab-rækkefølge, tilstrækkelig kontrast og tydelige linktekster. Hover må ikke være eneste signal. Tilstræb mindst 4,5:1 for normal tekst og 3:1 for stor tekst. Kontrollér de faktiske kombinationer, ikke kun paletten.
- Kontrollér ved ca. 320, 390, 768, 1024 og 1440 px samt relevante mellembredder. Tjek zoom, lange tekster, billeder, menu, CTA, kontakt og alle interne links. Kontrollér mindst Chrome og én anden browser, når muligt.
- Sammenlign desktop og mobil med Figma visuelt. Brug browserens DevTools og relevante lokale valideringsværktøjer. Dokumentér hvad der er kørt, hvad der er observeret, og hvad der ikke kunne testes. Opfind ikke testresultater eller målinger.
- Afprøv hjemmesiden via en lokal HTTP-server, hvis muligt. Test også efter upload og kontrollér eksterne adgangslinks til aflevering.
- Brugertest med relevant person planlægges og udføres af Vanja. Hjælp med opgaver, anonymiserede noter og rettelser efter hendes faktiske observationer. Egen funktionstest af Figma er allerede rapporteret som tilfredsstillende; ekstern brugertest er ikke dokumenteret gennemført.

## 9. Git og sikkerhed

Repository: https://github.com/Vanjander/andersen-visuals ; remote `origin`, branch `main`. Den lokale mappe er den klonede PhpStorm-projektmappe. Kontrollér `git status` før ændringer. Bevar eksisterende Git-konfiguration og andres arbejde.

- Opret `.gitignore` med mindst `.idea/`, `.env`, `.env.*` (undtag evt. en bevidst `.env.example` uden hemmeligheder), `node_modules/`, lokale cachefiler, OS-filer og private konfigurationsfiler. Ignorér ikke nødvendige web-assets eller AGENTS.md.
- Læs og vis relevante diffs. Arbejd i små logiske trin. Foreslå korte danske commitbeskeder, der beskriver ændringen, fx `Tilføj responsiv navigation og footer`.
- Commit og push kun efter Vanjas godkendelse eller udtrykkelig instruktion. Ingen force-push, reset --hard, sletning af brugerfiler, ændring af remote, ændring af synlighed eller upload uden godkendelse. Kontrollér faktisk push og adgang; en konfigureret remote er ikke bevis for autentificeret push.
- Ingen adgangskoder, tokens, API-nøgler eller loginoplysninger i kode, logs eller Git. Brug aldrig personlige adgangsdata fra chat eller skærmbilleder som konfiguration. Ændr ikke globale MCP-/Git-indstillinger uden instruktion.

## 10. Arbejdsgang for Codex

1. Læs AGENTS.md og eksisterende filer. Kontrollér Git-status og relevant Figma-frame. Giv en kort plan med berørte filer og eventuelle manglende assets.
2. Implementér én afgrænset opgave ad gangen; start med fælles designvariabler, navigation og footer, derefter forside, projektoversigt, cases og Om mig. Bevar tidligere godkendt arbejde.
3. Test ændringen og sammenlign med desktop- og mobilreferencer. Ret konkrete fejl inden næste trin. Hvis Figma eller en test ikke kan tilgås, sig det tydeligt.
4. Afslut med: ændrede filer, hvad der er lavet, kort forklaring af HTML/CSS/JS (inkl. relevante selectors, Grid/Flexbox og media queries), testresultater/begrænsninger, samt foreslået commitbesked. Gør det muligt for Vanja at gennemgå og forklare koden selv.
5. Opdatér den lokale udviklingslog med dato, opgave, AI's bidrag, Vanjas faktiske beslutninger, teknisk begrundelse, test og eventuelle åbne punkter. Markér forslag og gennemførte ændringer forskelligt. Log ikke hele chats eller hemmeligheder.
6. Giv et kort tekstafsnit på dansk i jeg-form til det eksterne procesdokument, uden at påstå at Vanja har udført noget, hun ikke har. Procesdokument: https://docs.google.com/document/d/1ujn_9zvWJa5m0feejJUZny7N2Kd2VwCxpRYcYfEAV7w/edit . Opdatér kun dokumentet direkte, hvis der er autoriseret adgang og det er ønsket. Ellers lever teksten til manuel indsættelse.
7. Ved nye faglige henvisninger: medtag kun reelt anvendte og verificerede kilder med forfatter, titel, år og relevante sidetal eller undervisningstema. Tilføj dem samtidig til kildelisten via procesdokumentet eller et konkret forslag til indsættelse. Opfind ikke kilder, sidetal eller undervisningskrav. Skeln mellem pensum, undervisningsslides og research.

## 11. Klar til aflevering når

Alle otte sider er implementeret og responsive, design og tekster matcher godkendt Figma, originale assets og fungerende links er på plads, kode kan forklares, faktiske tests og iterationer er dokumenteret, GitHub-historik er ajour, og hjemmesiden er uploadet og kontrolleret på webhotellet. Synopsis og adgang til afleveringslinks er særskilte opgaver. Markér intet som færdigt, før det faktisk er verificeret.
