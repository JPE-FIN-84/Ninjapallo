# Tilanne

Versio: v5 (12.12.2026)

Testausympäristö: käyttäjä testaa puhelimella (iPhone).
GitHub-repositorio: JPE-FIN-84/Ninjapallo (julkinen, haara main). Claude vie uudet versiot sinne
(add_repo push-oikeudella, kopioi kansion tiedostot ja tekee git pushin).
Pelin osoite: https://jpe-fin-84.github.io/Ninjapallo/ (Pages otetaan käyttöön kohdassa Settings → Pages; Claude ei voi tehdä sitä API:n kautta).

Valmis:
- Suunnitelma, työpaketit, jatko-ohje ja osaamisroolit.
- TP0 (koodi valmis, mittaukset puuttuvat): kamera, MediaPipe Pose, luuranko, ranteiden jäljet, One Euro -suodatin, mittarit.
- TP1 (koodi valmis, odottaa testausta): index.html
  - Hedelmät (emojit) lentävät alhaalta lakipisteeseen olkapään ja lantion korkeudelle leikkaavan käden puolelle.
    Jos kehoa ei näy, lakipiste arvotaan ruudun keskiosaan.
  - Terä on kämmenen kohdalla: ranteesta jatketaan kyynärvarren suuntaan (SAATO.kadenJatke 0.35).
  - Leikkaus vain, kun leikkaavan käden nopeus on vähintään nopeusraja (oletus 0.8 kuvan korkeutta/s).
    Raja säädetään − / + -napeilla ja tallentuu selaimeen. Jälki muuttuu kirkkaan valkoiseksi, kun käsi leikkaa.
  - Osuma: viiltojana osuu hedelmään tai menee ohi enintään 35 % säteestä (anteeksiantava).
  - Halkeaminen: kaksi puolikasta lentää erilleen viiltoon nähden kohtisuoraan, ja mukana on mehuroiskeet.
  - Sormella tai hiirellä voi leikata ilman nopeusrajaa (testaukseen).
  - Laskurit: osumat ja ohi menneet. Mittareissa on huippunopeus 2 s:n ajalta ja leikkausraja.
  - Kosketusnapit: Kädet, Peili, Mittarit, Tauko, − Raja / Raja +, Koko näyttö (piilossa iPhonessa).
    Näppäimet: F, H, M, D, P, − ja +.
  - Pystyruutu: napit alareunassa, laskurit ja mittarit siirtyvät alemmas, ja tekstien koot lasketaan ruudun lyhyemmästä sivusta.
  - iPhone: video-elementti on DOMissa näkymättömänä (ei display:none) ja oletuksena on etukamera.
  - Testattu Chromessa tekoälymallin korvikkeella: ei virheitä vaaka- eikä pystyruudussa. Oikealla kameralla ei ole testattu.

Seuraavaksi:
1. Käyttäjä testaa v5:n (puhelin tai kannettava) ja kertoo numeroituna:
   - tunnistus-FPS ja mallin ms-arvo mittareista
   - nopeus tavallisessa liikkeessä ja huippu nopeassa viillossa → säädetään nopeusrajan oletus
   - leikkaako liian helposti tai liian vaikeasti, ja jääkö terä jälkeen kädestä
   - ovatko hedelmät sopivalla korkeudella ja oikealla puolella pomputusasennossa
   - osuvatko LEIKKAUS ja POMPUTUS oikeisiin käsiin
2. TP1:n korjaukset palautteen perusteella.
3. TP2: 60 s kierros, pisteet, combo, pommit, tasot.

Avoimet kysymykset:
- Kumpi käsi leikkaa? Oletus on oikea, ja sen voi vaihtaa H:lla tai Kädet-napilla.
- Kannettavan oma kamera vai USB-webkamera?
- Riittääkö puhelimen tunnistus-FPS nopeisiin viiltoihin? Jos ei, osumia voi ennustaa käden nopeudesta.

Tiedostot:
- JATKO-OHJE.md – miten jatketaan (lue ensin)
- SUUNNITELMA.md – suunnitelma ja työpaketit
- OSAAMINEN.md – roolit ja tarkistuslistat
- TILANNE.md – tämä tiedosto
- MUUTOSLOKI.md – historia
- index.html – peli
