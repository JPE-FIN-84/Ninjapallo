# Koripallo-Ninja – jatko-ohje

Tämä zip sisältää koko projektin. Ota aina uusin zip talteen ja jatka siitä.

## Uuden keskustelun aloitus

1. Avaa uusi keskustelu Claude-projektissa "Koripallo-Ninja"
   (tai tavallinen keskustelu, jos projektia ei ole).
2. Liitä viestiin tämä zip.
3. Kirjoita esimerkiksi:

   > Jatketaan projektia liitteen zipistä. Lue JATKO-OHJE.md ja TILANNE.md ja tee seuraava työpaketti.

## Keskustelun lopetus

Kirjoita lopuksi:

> Lopetetaan tältä erää. Tee uusi zip.

Claude päivittää TILANNE.md:n ja palauttaa yhden uuden zipin. Tallenna se ja poista vanha.

## Ohjeet Claudelle (lue ensin)

- Pura zip, ja lue TILANNE.md ja SUUNNITELMA.md ennen kuin teet mitään.
- Toimi OSAAMINEN.md:n rooleissa ja käy niiden tarkistuslistat läpi ennen palautusta.
- Tee yksi työpaketti kerrallaan. Vastaa suomeksi ja lyhyesti.
- Peli on yksi tiedosto `index.html` (JavaScript + Canvas + MediaPipe CDN:stä), ei asennuksia.
- Kun käyttäjä lopettaa, tai kun työpaketti on valmis:
  1. Päivitä TILANNE.md: mitä tehtiin, mikä on seuraavaksi ja mitkä ongelmat ovat avoinna.
  2. Lisää rivi MUUTOSLOKI.md:hen (päivä + lyhyt kuvaus).
  3. Palauta AINA yksi zip `koripallo-ninja-vX.zip`, jonka versionumero kasvaa yhdellä
     ja joka sisältää kaikki tiedostot, myös tämän ohjeen.
- Älä jätä mitään pelkästään keskusteluun. Kaiken jatkoon tarvittavan pitää olla zipissä.

## Pelin testaus puhelimella (GitHub Pages)

Puhelimen kamera toimii vain https-osoitteessa olevalla sivulla.
1. Avaa github.com ja luo julkinen repositorio `koripallo-ninja`.
2. Valitse Add file → Upload files ja lataa `index.html`.
3. Valitse Settings → Pages, Branch: main, ja tallenna.
4. Avaa osoite https://TUNNUS.github.io/koripallo-ninja/ ja lisää se kotivalikkoon.
5. Uuden version tullessa lataa uusi index.html vanhan päälle. Osoite pysyy samana.

## Pelin testaus kannettavalla

1. Avaa `index.html` Chromessa kannettavalla. Kamera vaatii luvan.
   Jos kamera ei käynnisty suoraan tiedostosta, aja kansiossa
   `python3 -m http.server` ja avaa osoite http://localhost:8000/index.html
2. Kytke kannettava telkkariin HDMI:llä ja paina F11 (koko näyttö).
3. Seiso 2–3 metrin päässä niin, että koko keho näkyy.
4. Kirjoita kaikki huomiot yhteen numeroituun viestiin.
