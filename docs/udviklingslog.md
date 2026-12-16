# Udviklingslog

## 14. december 2026 – Grundopsætning

- **Gennemført:** Vanja bad om en `.gitignore` og en kort `README.md`. Codex oprettede begge filer efter projektets retningslinjer.
- **Begrundelse:** `.gitignore` holder lokale indstillinger, midlertidige filer og følsom konfiguration ude af Git. `README.md` beskriver portfolioens formål og den planlagte teknik.
- **Test:** `git check-ignore` gav det forventede resultat for 16 stier. Kontrollen dækkede både filer, der skal ignoreres, og filer, der skal kunne spores, herunder `AGENTS.md` og web-assets. Git-status viste `.idea/` som ignoreret.
- **Åbent:** Implementering og browsertest af websitet afventer en særskilt opgave.

## 14. december 2026 – Fælles stilarter, navigation og kontakt

- **Gennemført:** Vanja bad om at begynde med fælles designvariabler, typografi, navigation og kontaktfooter. Codex aflæste de godkendte desktop- og mobilframes samt styleboardet via Figma MCP og omsatte dem til `index.html` og `css/style.css`. Logo, bølge og botanisk gren blev eksporteret fra Figma.
- **Begrundelse:** Den samme HTML bruges på begge skærmstørrelser. CSS Grid holder de fire links synlige på mobil, og Flexbox fordeler logo, menu og kontaktlink på bredere skærme. Kontaktlinket bruger `#kontakt`, så der ikke er behov for JavaScript. Footerens SVG'er vises på brede skærme og er skjult for hjælpemidler.
- **Designkontrol:** De godkendte forsideframes bruger forskellige neutrale baggrunde, `#F8F3EF` på desktop og `#F7F2ED` på mobil. Begge er bevaret. Footerens overskrift er 40 px på desktop og 28 px på mobil. Fontene hostes lokalt med licensfiler.
- **Test:** Den lokale server leverede HTML, CSS, alle tre fontfiler og alle tre grafikelementer med HTTP 200. Kontaktankeret og de to kontaktlinks er kontrolleret i HTML. Se `testlog.md` for resultater og begrænsninger.
- **Åbent:** Visuel kontrol i browser ved planlagte bredder samt tastatur- og zoomtest. Forsidens øvrige indhold, projektsider og Om mig afventer. De to navigationslinks til endnu ikke oprettede sider peger på de aftalte filnavne.

**Fontkilder til procesdokumentets kildeliste**

- The Kalnia Project Authors (2022), *Kalnia*, fontfil og OFL-licens. [Google Fonts](https://github.com/google/fonts/tree/main/ofl/kalnia)
- SIL Global og Adobe (2007–2025 og 2010–2024 ifølge licensfilen), *Kedebideri*, fontfiler og OFL-licens. [Google Fonts](https://github.com/google/fonts/tree/main/ofl/kedebideri)

## 14. december 2026 – Forsidens indhold

- **Gennemført:** Vanja bad om at færdiggøre forsiden efter de godkendte desktop- og mobilframes og bevare navigation og footer. Codex aflæste frames og prototypelinks via Figma MCP og tilføjede heroen med 9nI, alle fire udvalgte projekter og Om mig med portræt. Mockups, portræt og synlige SVG-elementer er lokale Figma-eksporter.
- **Begrundelse:** Sektionerne bruger semantisk HTML med én H1 og et `article` for hvert projekt. CSS Grid giver én kolonne på mobil, to forskudte projektkolonner på desktop og særskilte layout for hero og portræt. Farvefelter og pynt følger billedfladernes proportioner. Den godkendte overskrift er 56 px på reference-desktop og 36 px på reference-mobil, og projektoverskrifterne er 28 og 24 px.
- **Billeder:** Mockups vises med deres originale proportioner. Heroen indlæses straks, mens billeder længere nede bruger `loading="lazy"`. To eksporter havde JPEG-indhold og fik derfor filendelsen `.jpg` uden omkodning. 9nI-mockuppen er beskrevet som AI-genereret i billedets alt-tekst, og den godkendte mobiltekst beskriver identiteten som under udvikling.
- **Test:** Statisk kontrol af 35 lokale assets, 16 Figma-tekster, overskrifter, billedattributter og links. Se `testlog.md` for omfang og begrænsninger.
- **Åbent:** Vanja foretager den visuelle kontrol. Links til projekter og Om mig peger på de aftalte filnavne og kan først afprøves, når undersiderne er oprettet. De større originale PNG-filer kan vurderes for yderligere komprimering efter den visuelle kontrol.

## 14. december 2026 – Gullev Designs-kortet

- Vanja rettede kortets omgivende baggrund i Figma. Codex fjernede den hvide CSS-baggrund efter at have kontrolleret desktopkortet via MCP. Forskydningen og mockupkompositionen er bevaret.

## 14. december 2026 – Projektoversigt

- Vanja bad om alle fem projekter efter de godkendte desktop- og mobilframes. Codex genbrugte navigation, footer, kort, farvefelter og billeder. CSS Grid giver forskudte kort på desktop og én kolonne på mobil. 9nI vises som under udvikling. De fem kort og 24 billedreferencer er kontrolleret statisk. Visuel kontrol og tests af undersidelinks afventer.
- Efter Vanjas Figma-rettelse fjernede Codex den hvide baggrund under kortene for Pangea Park Falster og Gullev Designs. Kortene bruger nu samme transparente layoutcontainer som de øvrige kort.

## 14. december 2026 – JQ Steel

- Vanja bad om JQ Steel-siden efter de godkendte Figma-frames. Codex genbrugte navigation, footer og hovedmockup og hentede de originale detaljemockups og SVG'er. Fælles caseklasser styrer tekst, billedkomposition og Grid. Casens farver sættes med CSS-variabler. Visuel kontrol afventer.

## 14. december 2026 – Bord4, Pangea Park Falster og Gullev Designs

- Vanja bad om de tre cases efter de godkendte frames. Codex genbrugte JQ Steel-strukturen og samlede de fælles dekorationers placering i CSS. Casevariabler bevarer de enkelte projekters accentfarver og proportioner. Originale billeder, tekst, navigation og footer er kontrolleret statisk. Visuel kontrol afventer.

## 14. december 2026 – 9nI og Om mig

- Vanja bad om de sidste to undersider efter de godkendte Figma-frames. Codex genbrugte navigation, footer, hovedmockup og portræt og tilføjede det originale 9nI-logoudkast og sidernes særlige SVG'er. 9nI beskrives fortsat som under udvikling med et Canva-logoudkast og en AI-assisteret mockup. Om mig bruger Grid til kompetencerne. Visuel kontrol afventer.
## 14. december 2026 – Projektkategorier

- Vanja bad om at fjerne nummereringen foran projektkategorierne. Codex fjernede præfikserne i den fælles HTML for desktop og mobil. Kategoritekster og layout er bevaret.

## 16. december 2026 – Navigation og favicon

- Vanja godkendte en menu uden Forside-punkt. Codex genbrugte logoets forside-link, tilpassede menuafstandene efter Figma og tilføjede sticky header, ankerafstand og det eksporterede favicon på alle otte sider. Statisk kontrol bestod. Visuel kontrol afventer.

## 16. december 2026 – CSS-animationer

- Vanja bad om diskrete animationer. Codex tilføjede en kort fremtoning i forsidens hero, én rolig bevægelse i to botaniske elementer, et billedløft på projektkort og bløde farveskift. CSS bruger `prefers-reduced-motion` og ændrer ikke elementernes plads i layoutet.

- Efter Vanjas visuelle brugertest gjorde Codex heroens fade tydeligere, lod knappernes tekst og baggrund skifte farve og tilføjede animeret understregning til menuen. De tidligere kort- og greneffekter er bevaret. Genprøvning afventer.

- Efter Vanjas seneste visuelle test fjernede Codex heroens fade og knappernes overgange. Projektkortenes hover og menuens understregning er bevaret. CSS giver de eksisterende grene og cirkler forskellige rolige bevægelser inden for deres grafiske områder.

## 16. december 2026 – Fælles indhold på desktop og mobil

- Vanja bad om at afstemme de otte sidepar efter den opdaterede Figma-prototype. Codex gennemgik alle 16 frames, genbrugte desktopgrafikken og tilføjede de manglende mobile SVG-varianter med `picture` og fælles CSS. Footerens grene og bølger vises på begge bredder. Navigationen viser »Kontakt mig«, og billedet og teksten i 9nI-heroen linker til casesiden. Cirkler, grene og bølger bevæger sig i afgrænsede lag uden JavaScript.
