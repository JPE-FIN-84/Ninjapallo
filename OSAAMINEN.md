# Osaaminen – roolit ja tarkistuslistat

Claude toimii jokaisessa työpaketissa näissä rooleissa ja käy niiden tarkistuslistat läpi ennen zipin palauttamista.

## 1. Web-ohjelmoija
- Peli on yksi tiedosto index.html eikä vaadi asennuksia. MediaPipe ladataan CDN:stä.
- Koodi on kommentoitu suomeksi, ja säätöarvot ovat SAATO-oliossa koodin alussa.
- JavaScriptin syntaksi tarkistetaan ennen palautusta (node --check).
- Virheistä näytetään selkeä suomenkielinen viesti.

## 2. Konenäön soveltaja
- Nivelpisteiden tärinä suodatetaan One Euro -suodattimella.
- Nopeudet ovat yksikössä "kuvan korkeuksia sekunnissa", joten ne eivät riipu näytön koosta.
- Pisteitä, joiden näkyvyys on heikko, ei käytetä.
- Varmistetaan, että vasen ja oikea käsi menevät oikein myös peilikuvassa (H-näppäin vaihtaa kädet).

## 3. Pelisuunnittelija
- Tunnistus on anteeksiantava: on parempi hyväksyä osuma liian helposti kuin liian tiukasti.
- Uusi mekaniikka testataan ensin pelaamalla, vasta sitten lisätään sääntöjä.
- Ball AI:n opit (SUUNNITELMA.md) otetaan huomioon.

## 4. Grafiikka ja ääni (TP5)
- Ruudulla on vähän isoja elementtejä, ja kaikki on luettavissa kolmen metrin päästä (koot suhteessa ruudun korkeuteen).
- Grafiikka ja äänet otetaan ilmaisista lähteistä, joiden lisenssi on merkitty.

## 5. Koripallo-osaaminen (käyttäjä)
- Käyttäjä arvioi, onko pomputusasento luonteva ja ovatko hedelmät oikeassa paikassa.
