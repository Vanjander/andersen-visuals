# Testlog

## 14. december 2026 – Navigation og kontaktfooter

- **Figma:** Desktop- og mobilforside, styleboard, navigation, footer og prototypelinks blev aflæst via MCP. Figma viser synlige menulinks på mobil og footerdekoration på desktop.
- **Lokal server:** HTTP 200 for `index.html`, CSS-filen, logoet, begge SVG'er og alle tre fontfiler. Alle otte svar indeholdt data.
- **Links:** Kontaktankeret matcher footerens id. `mailto:` og `tel:` blev kontrolleret i HTML. Navigationslinks til projekter og Om mig kan først afprøves, når siderne findes.
- **Kontrast:** Beregnet til 10,63:1 for dyb lilla mod lavendel og 12,88:1 for pudderrosa mod dyb lilla. Beregningen gælder de to farvepar.
- **Afventer:** Visuel sammenligning ved 320, 390, 768, 1024 og 1440 px, tastaturtest, zoom, åbning af kontaktapps og kontrol i en anden browser. Chrome DevTools kunne ikke starte, og browserkontrollen blev ikke gennemført. Der er heller ikke gennemført brugertest eller upload.

## 14. december 2026 – Forsidens indhold

- **Designreference:** Læste desktopframe `16:52` og mobilframe `76:717` via Figma MCP med screenshots, mål, tekst, billedlag og prototypelinks.
- **Statisk HTML-kontrol:** Én H1 og de to H2'er i hovedindholdet, fire projektkort, unikke id'er og eksisterende mål for `aria-labelledby`. Kontrollerede 16 tekster mod Figma og kontrollerede, at HTML-elementerne er korrekt indlejret.
- **Assets:** 35 lokalt refererede grafik- og fontfiler fandtes og var ikke tomme. Filformater, billedmål, alt-attributter og `loading` blev kontrolleret. Ingen midlertidige Figma-adresser bruges i HTML eller CSS.
- **Links:** De syv undersideruter i hovedindholdet svarer til de aftalte filnavne. Siderne er endnu ikke oprettet, så klik til dem kan først testes senere.
- **Afventer visuel kontrol:** Vanja tester selv siden i browseren. Tjek især 390 og 1440 px mod Figma, mellembredder og 320 px for layoutet, samt fokusmarkering, zoom og kontaktlinks. Ingen browser eller lokal server blev startet til denne opgave.

## 14. december 2026 – Projektoversigt

- Aflæste `16:158` og `76:794` i Figma. Statisk kontrol bekræftede korrekt indlejret HTML, fem projektkort i godkendt rækkefølge, 24 eksisterende billedreferencer, aktiv navigation og fælles footer. Manuel visuel kontrol og klik til kommende undersider afventer.

## 14. december 2026 – JQ Steel

- Aflæste `16:215` og `76:853` i Figma. Statisk kontrol bekræftede HTML-strukturen, 16 lokale billedreferencer, begge links tilbage til `projekter.html` og den fælles footer. Visuel kontrol ved mobil- og desktopbredder afventer.

## 14. december 2026 – Tre projektsider

- Desktop- og mobilframes viste samme caseindhold. Statisk kontrol bekræftede 49 tekstelementer, 48 lokale billedreferencer på tværs af siderne, gyldig elementindlejring, fælles navigation og footer samt to returlinks pr. side. Manuel visuel kontrol afventer.

## 14. december 2026 – 9nI og Om mig

- Aflæste de fire godkendte frames. Statisk kontrol bekræftede 39 tekstelementer, 24 lokale billedreferencer og korrekt HTML-indlejring på de to sider. På tværs af alle otte sider blev 71 interne links, ankre og CSS-referencer kontrolleret. Ingen browsertest kørt.
