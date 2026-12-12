# Tilanne

Versio: v10 (12.12.2026)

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
- v6 (käyttäjän toive, osa TP2:ta aikaistettu):
  - Erä: aika käynnistyy ensimmäisestä leikatusta hedelmästä. Erän pituus on säädettävissä Aika − / + -napeilla
    tai näppäimillä 1 / 2 (15–300 s, askel 15 s, oletus 60 s), ja se tallentuu selaimeen.
    Viimeiset 10 s näkyvät punaisella. Lopuksi näkyvät tulokset (osumat, ohi ja käsihaasteet).
    Uuden erän voi aloittaa leikkaamalla hedelmän 3 s:n kuluttua, tai napilla Uusi erä / näppäimellä R.
  - Käsihaaste: erän aikana 12–20 s välein ilmoitus "LEIKKAA VASEMMALLA/OIKEALLA KÄDELLÄ – seuraavat 3" (nuoli puolelle).
    Käsi arvotaan. Haastehedelmät (keltainen rengas, V/O) lentävät ruudun reunalla sen käden puolella,
    vuorotellen ylhäällä ja alhaalla, jotta pelaaja joutuu liikkumaan. Ne leikkautuvat vain oikealla kädellä
    (ja sormella testatessa). Haasteen ajan LEIKKAUS- ja POMPUTUS-merkinnät vaihtavat kättä.
    Lopuksi näkyy "Käsihaaste 2/3".
  - Pitkät tekstit pienenevät automaattisesti, jotta ne eivät mene nappien päälle.
- v7: Pomputus-peli ja pallon tunnistus (osa TP3:a aikaistettu):
  - Pelimuoto vaihdetaan napilla Peli (näppäin G): Ninja tai Pomputus. Valinta tallentuu.
  - Pomputus: pomputa palloa kädeltä toiselle. Jokainen pomppu, jossa pallo vaihtaa kättä, antaa 1 pisteen.
    Aika käynnistyy ensimmäisestä vaihdosta. Erän pituudella on oma asetus (oletus 30 s, Aika − / +).
    Lopuksi näkyvät vaihdot, tahti (vaihtoa/s) ja ennätys. Ennätys tallentuu erän pituuden mukaan.
  - Tunnistus: Pallo (näppäin T vaihtaa): MediaPipe ObjectDetector, EfficientDet-Lite0 ja COCO-luokka "sports ball".
    Malli ladataan taustalla vasta Pomputus-pelissä. Pompun tunnistus: pallon pystyliikkeen ala- ja yläkohdat
    (hysteresis SAATO.palloAmp). Yläkohdassa käsi = lähin ranne (tai keskilinja), ja jos käsi vaihtui
    ja välissä oli alakohta, tulee piste. Kättä vaihtamaton pomppu näyttää tekstin "sama käsi".
  - Tunnistus: Kädet: pallon tilalla käytetään ranteiden alaspainalluksia. Vuorottelevat kädet = vaihto.
    Tämä on varakeino, jos pallo ei tunnistu (sitä voi huijata ilman palloa).
  - Mittareissa: pallomallin tila, kuinka monessa kuvassa pallo löytyy (%), mallin ms, pompuja ja vaihtoja.
  - Testattu korvikemalleilla (pallo puuttuu 15 %:sta kuvista): 2 vaihtoa/s laskettiin oikein molemmilla tunnistustavoilla.
- v8: Käyttäjän testissä pallon tunnistus (malli) ei toiminut. Käyttäjän koripallo on sininen, ja palloja on eri värisiä.
  - Uusi oletus Tunnistus: Väri. Kamerakuva pienennetään 160 px leveäksi, pallon värin (HSV-sävy ±18°) pikselit
    merkitään ja valitaan suurin pyöreähkö läiskä (täyttö ≥ 35 %, kuvasuhde ≤ 2,5). Lähellä edellistä
    paikkaa oleva läiskä saa etusijan. Ladattavaa mallia ei tarvita.
  - Väri opitaan napauttamalla palloa ruudulla (Pomputus-pelissä). Oletusväri on sininen (sävy 215°).
    Harmaata/valkoista/mustaa palloa ei voi opettaa (värikylläisyys < 0,2).
  - Mittareissa näkyy maski (valkoinen = pallon väriseksi tulkittu), sävy, löytyy-% ja ms.
  - Tunnistus-nappi kiertää: Väri → Malli → Kädet. Malli yrittää kolmea latausosoitetta (float16, int8, float32)
    ja näyttää virheen mittareissa.
  - Testattu tehdyllä videolla (sininen pallo ja sininen suorakulmio häiriönä): pallo löytyi 100 %:ssa kuvista,
    2,0 vaihtoa/s, ja värin opettaminen napauttamalla toimi.
- v9: Opeta pallo (nappi 🎓 Opeta pallo tai näppäin O; näkyy Pomputus-pelissä Väri-tunnistuksella):
  - Ruudun keskelle tulee ympyrä. Pelaajalla on 2,5 s aikaa tuoda pallo ympyrään, sitten 4 s pyöritystä.
  - Värikkäät pikselit kerätään ympyrästä ja taustarenkaasta (1,4–2 säteen etäisyydeltä) 36 sävylokeroon.
    Pallon lokero: vähintään 6 % ympyrän pikseleistä ja 1,5 kertaa yleisempi kuin taustassa, joten kädet
    ja vaatteet karsiutuvat. Vierekkäiset lokerot yhdistetään sävyalueiksi, ja kaksi suurinta otetaan
    mukaan (toinen vain, jos sen osuus on vähintään 25 % suurimmasta). Värikylläisyyden ja kirkkauden
    alarajat lasketaan alapään persentiileistä, jolloin myös varjopuoli tunnistetaan.
  - Pallon väri on nyt muotoa { alueet: [{h, w}], sMin, vMin }. v8:n asetus muunnetaan automaattisesti.
    Napautus opettaa edelleen yhden sävyn.
  - Testattu tehdyllä videolla (kaksivärinen pallo, varjostus, kädet sivuilla, punainen paita taustalla):
    opittiin sininen ja keltainen (ei ihoa eikä punaista), ja pallo löytyi pomputuksessa 98 %:ssa kuvista.
- v10: Käyttäjän testissä väri ja muoto eivät toimineet riittävän hyvin. Käyttäjän linjaus: muodon tunnistus
  (pallon muoto osuu käteen ja siitä toiseen) on saatava toimimaan.
  - Tunnistus "Malli" on nyt nimeltään "Muoto", ja se on oletus (vanhat asetukset siirretään kerran, asetukset.versio = 10).
  - Rajaus: mallille annetaan vain neliö pelaajan ympäriltä (olkapäistä lattiaan, leveys ranteiden ja olkapäiden
    mukaan + 1,2 olkaleveyttä) skaalattuna 320 × 320:een. Pallo on mallille noin 2 kertaa isompi kuin koko
    kuvasta. Rajaus leikataan kuvan sisään (Safari).
  - Malli palauttaa enintään 3 havaintoa, varmuusraja on 0,15, ja edellisen pallon lähellä oleva havainto saa etusijan.
  - Mallin tila ja latausvirhe näkyvät aina ruudulla. Mittareissa näkyvät rajaus katkoviivana, mallin näkymä
    (mitä malli "näkee"), varmuus, löytyy-% ja ms.
  - Testattu korvikemallilla, joka etsii sinisen ympyrän rajauskuvasta: rajaus ja koordinaattimuunnos oikein,
    2,0 vaihtoa/s, sininen suorakulmio jäi rajauksen ulkopuolelle. Oikeaa EfficientDet-mallia ei ole voitu ajaa
    Clauden ympäristössä (storage.googleapis.com estetty).

Seuraavaksi:
1. Käyttäjä testaa v5:n (puhelin tai kannettava) ja kertoo numeroituna:
   - tunnistus-FPS ja mallin ms-arvo mittareista
   - nopeus tavallisessa liikkeessä ja huippu nopeassa viillossa → säädetään nopeusrajan oletus
   - leikkaako liian helposti tai liian vaikeasti, ja jääkö terä jälkeen kädestä
   - ovatko hedelmät sopivalla korkeudella ja oikealla puolella pomputusasennossa
   - osuvatko LEIKKAUS ja POMPUTUS oikeisiin käsiin
   - käsihaasteet: onko tahti sopiva, ovatko reunahedelmät liian kaukana, huomaako ilmoituksen
   - Opeta pallo: tuliko "Pallo opittu ✓" ja montako väriä, löytyykö pallo sen jälkeen paremmin kuin napautuksella
   - Pomputus (Väri): löytyykö pallo napautuksen jälkeen (prosentti mittareista ja maski), tarttuuko seuranta
     samanvärisiin vaatteisiin tai taustaan, toimiiko hämärässä
   - Pomputus (Muoto): tuleeko ruudulle "Pallomalli ei latautunut" (mikä teksti), "löytyy"-%, varmuus ja ms
     mittareista, ja näkyykö pallo mittarien alla olevassa mallin näkymässä, laskeeko vaihdot oikein, kuinka paljon puhelin hidastuu
     (tunnistus-FPS) kahdella mallilla, ja toimiiko Kädet-tunnistus paremmin vai huonommin
2. TP1:n, v6:n ja v7:n korjaukset palautteen perusteella.
3. TP2 (loput): pisteet, combo, pommit, tasot; käsihaasteesta lisäpisteet.

Avoimet kysymykset:
- Kumpi käsi leikkaa? Oletus on oikea, ja sen voi vaihtaa H:lla tai Kädet-napilla.
- Kannettavan oma kamera vai USB-webkamera?
- Riittääkö puhelimen tunnistus-FPS nopeisiin viiltoihin? Jos ei, osumia voi ennustaa käden nopeudesta.
- Miksi Malli ei toiminut iPhonessa (lataus vai tunnistus)? v10 näyttää sen ruudulla ja mittareissa.
  Jos malli latautuu mutta löytää pallon huonosti, seuraavat vaihtoehdot ovat:
  1) EfficientDet-Lite2 (448 px, tarkempi mutta hitaampi), 2) ennustus (pallon rata) aukkojen täyttöön,
  3) muodon ja käsien yhdistäminen: pallo + ranne samaan aikaan alhaalla = pomppu.
  Liike-epäterävyys on todennäköisesti suurin ongelma: hyvä valo ja 60 fps auttavat.
- Toimiiko opetus oikealla kameralla ja valaistuksella? Jos pallo jää liian pieneksi, ympyrää (SAATO.opetusSade)
  voi pienentää tai opetusaikaa pidentää.

Tiedostot:
- JATKO-OHJE.md – miten jatketaan (lue ensin)
- SUUNNITELMA.md – suunnitelma ja työpaketit
- OSAAMINEN.md – roolit ja tarkistuslistat
- TILANNE.md – tämä tiedosto
- MUUTOSLOKI.md – historia
- index.html – peli
