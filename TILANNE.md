# Tilanne

Versio: v4 (12.12.2026)

Testausympäristö: käyttäjä testaa puhelimella (iPhone).
GitHub-repositorio: JPE-FIN-84/Ninjapallo (julkinen, haara main). Claude vie uudet versiot sinne
(add_repo push-oikeudella, kopioi kansion tiedostot ja tekee git pushin).
Pelin osoite: https://jpe-fin-84.github.io/Ninjapallo/ (Pages otetaan käyttöön kohdassa Settings → Pages; Claude ei voi tehdä sitä API:n kautta).
Seuraavaan versioon tulevat kosketusnapit asetuksille (H/M/D) ja pystyruudun asettelu.

Valmis:
- Suunnitelma, työpaketit, jatko-ohje ja osaamisroolit.
- TP0 (koodi valmis, odottaa testausta): index.html
  - Kameran valinta, kamerakuva taustana (peilikuva).
  - MediaPipe Pose (lite-malli, GPU ja varalla CPU), luuranko kuvan päällä.
  - Ranteet merkitty: LEIKKAUS (sininen) ja POMPUTUS (oranssi), jäljet 300 ms.
  - One Euro -suodatin ranteille, ranteiden nopeus.
  - Ohjeet pelaajalle: "Jalat eivät näy – peruuta taaksepäin" jne.
  - Mittarit: piirto- ja tunnistus-FPS, mallin aika per kuva.
  - Näppäimet: F koko näyttö, H vaihda kädet, M peilikuva, D mittarit.

Seuraavaksi:
1. Käyttäjä testaa TP0:n kannettavalla ja telkkarissa ja kertoo:
   - tunnistus-FPS ja mallin ms-arvo mittareista
   - laahaako ranteen jälki selvästi kättä heiluttaessa (viive silmämääräisesti)
   - osuvatko LEIKKAUS ja POMPUTUS oikeisiin käsiin (jos väärin päin, MediaPipen vasen/oikea pitää kääntää koodissa)
   - leikkaavan käden nopeus tavallisessa liikkeessä ja nopeassa viillossa (tästä tulee TP1:n nopeusraja)
2. TP1: hedelmät, viiltojen tunnistus ja osumat.

Avoimet kysymykset:
- Kumpi käsi leikkaa? Oletus on oikea, ja sen voi vaihtaa H:lla.
- Kannettavan oma kamera vai USB-webkamera?

Tiedostot:
- JATKO-OHJE.md – miten jatketaan (lue ensin)
- SUUNNITELMA.md – suunnitelma ja työpaketit
- OSAAMINEN.md – roolit ja tarkistuslistat
- TILANNE.md – tämä tiedosto
- MUUTOSLOKI.md – historia
- index.html – peli
