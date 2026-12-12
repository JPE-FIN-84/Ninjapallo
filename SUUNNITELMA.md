# Koripallo-Ninja – suunnitelma

Selainpeli: Fruit Ninja + koripallon pomputus. Toinen käsi pomputtaa ja toinen leikkaa hedelmiä.
Laitteisto: kannettava ja webkamera (mieluiten laajakulmainen USB-kamera telkkarin päällä), kuva telkkariin HDMI:llä.
Tekniikka: JavaScript, Canvas, MediaPipe Pose (CDN).

## Opit Ball AI:n vastaavasta pelistä

- Pelaajan kamerakuva on pelin taustana, jotta kohdistaminen on helppoa.
- Koko keho seurataan (luuranko), jotta tiedetään, kumpi käsi pomputtaa ja kumpi leikkaa.
- Hedelmät ilmestyvät matalalle käden ulottuville, jolloin pelaaja pysyy pomputusasennossa.
- Kierros kestää noin 60 s, ja tasoja seuraa palkki.
- Ruudulla on vähän isoja lukuja (aika, pisteet, taso), koska sitä katsotaan kolmen metrin päästä.
- Kamera on edessä matalalla ja koko pelaaja näkyy kuvassa.
- Pomputuksen tunnistus vaatii hyvän valaistuksen, siistin taustan ja tavallisen värisen pallon.

## Työpaketit

| TP | Sisältö | Arvio |
|----|---------|-------|
| TP0 | Kamera, MediaPipe Pose ja luuranko kuvan päälle, FPS- ja viivemittaus | 1–2 iltaa |
| TP1 | Leikkaus: ranteen jälki, nopeusraja, hedelmien lentoradat, osumat, halkeaminen | 2–3 iltaa |
| TP2 | Pelisilmukka: 60 s kierros (tehty v6:ssa, säädettävä), käsihaasteet (tehty v6:ssa), pisteet, combo, pommit, tasot | 2 iltaa |
| TP3 | Pomputuksen tunnistus: pallon tunnistus ja ranteen rytmi (tehty v7:ssä, Pomputus-peli), vaihtoehtona mikrofoni; Ninja-pelissä kerroin nollautuu, kun pomputus katkeaa | 2–4 iltaa |
| TP4 | Kalibrointi: etäisyysohje, kätisyyden valinta, peilikuva, valaistuksen tarkistus | 1–2 iltaa |
| TP5 | Grafiikka ja ääni (itch.io / OpenGameArt) | avoin |
| TP6 | Testaus eri valaistuksessa, eri etäisyyksiltä ja eri pelaajilla | jatkuva |

Järjestys: TP0 → TP1 → TP2 (pelattava versio) → TP3 → TP4 → TP5.

## Tarvittava osaaminen

1. Web-ohjelmointi (JS, Canvas, getUserMedia) – Claude kirjoittaa koodin.
2. Konenäön soveltaminen: nivelpisteiden suodatus, nopeudet, koordinaattimuunnokset.
3. Pelisuunnittelu: tahti, vaikeutus, anteeksiantava tunnistus.
4. Grafiikka ja ääni (valmiit paketit).
5. Koripallo-osaaminen (käyttäjä): oikea pomputus ja luontevat käden paikat.
