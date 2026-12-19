# Portaalid

Info ja uudiste portaalid - mida ise loome

See repo on Maikeni portaalide avalik keskus: siin on portaalide
arhitektuuriplaan ja keskregister (`portals.json`), millest genereeritakse
ühine pealeht ja portaalide ristlingid.

## Kuidas süsteem on üles ehitatud

- Iga portaal saab oma repo ja oma aadressi; teemad ei segune.
- Samast sisust tehakse kaks avalikku versiooni: GitHub Pages
  (staatiline peegel) ja Vercel (elavam versioon lisavõimalustega).
- Sisu algallikas on üks; versioonid võivad erineda funktsioonide,
  mitte faktide poolest.
- Iga portaali avalikuks tegemine on eraldi otsus. Tundlikud teemad
  ilmuvad ainult üldise kokkuvõttena või jäävad avalikust kihist välja.

Täpsem plaan: [ARHITEKTUURIPLAAN.md](ARHITEKTUURIPLAAN.md)
Register: [portals.json](portals.json)
