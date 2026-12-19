# Kõigi portaalide arhitektuuriplaan: GitHub + Vercel

Koostatud: 2026-12-19
Seis (uuendatud 2026-12-19): Vercel on ühendatud. GitHub on ühendatud kontoga
**MaikenEration** (https://github.com/MaikenEration), repovalik on tehtud ja
lugemisl ligipääs repole `Portaalid` on kontrollitud. Maiken valis keskuseks
olemasoleva avaliku repo `Portaalid`.
Kontol on juba 5 avalikku repot: `MaikenEration`, `Portaalid`, `Maiken`, `Info`,
`Uudis`. Kasutajasaidi repot `MaikenEration.github.io` veel ei ole. Midagi uut ei
ole avalikuks tehtud. Iga portaali avalikuks tegemine vajab Maikeni eraldi heakskiitu.

## 1. Lühivastus

Jah, kõik portaalid saab panna korraga kolme kihti:

1. **Muse töökiht** — timerid, baasid, uurimine ja toimetamine jäävad siia.
2. **GitHub lähtekiht** — iga portaali avalikuks sobiv sisu ja kood oma repos,
   koos versiooniajalooga.
3. **Avalik esitluskiht** — samast repodest kaks versiooni:
   - GitHub Pages: stabiilne staatiline peegel/arhiiv;
   - Vercel: elavam versioon lisavõimalustega (otsing, API, vormid, preview-d).

Kõiki ühendab üks **keskregister** (`portals.json`), millest genereeritakse
ühine pealeht ja iga portaali ristlingid mõlemas suunas: teistele portaalidele,
GitHubi versioonile ja Verceli versioonile.

Põhireegel: **sisu algallikas on üks**. GitHubi ja Verceli versioon võivad
erineda funktsioonide poolest, mitte faktide poolest. Iga avalik leht näitab
versiooni ja uuendamise aega.

## 2. Inventuur 2026-12-19 seisuga

Muse'is on 23 ruumi. Neist 22 kuuluvad portaalide süsteemi;
`two-doors-prototype` on eraldi prototüüp ja jääb sellest plaanist välja.
Teismeliste meedial on baas ja timerid olemas, aga oma portaaliruumi veel ei ole.

### A. Keskus (2)

| Ruum | Roll | Avalikustamise vaikesoovitus |
|---|---|---|
| `atlaste-atlas` | Ühine kaart/index kõigile teemadele | Avalik kandidaat |
| `atlaste-portaal` | Elav koondportaal, teemade ühendaja | Avalik kandidaat |

Rollide jaotus, et need ei dubleeriks: atlas = staatiline kaart ja teejuht,
portaal = elav voog ja uued leiud.

### B. Üksteist teemat (16 ruumi)

| Teema | Ruum(id) | Avalikustamise vaikesoovitus |
|---|---|---|
| Armastus | `armastuse-kaardistus`, `armastuse-portaal` | Avalik kandidaat |
| Lilled | `lillede-visuaalne-kaart` | Avalik kandidaat, hea piloot |
| Naiste uuenemine | `naiste-uuenemise-kaardistus`, `naiste-uuenemise-portaal` | Avalik kandidaat |
| Taimetoit | `eesti-talvise-taimetoidu-mega-atlas` | Avalik kandidaat |
| Füüsiline tervis | `fuusilise-tervise-ja-treeningu-kaardistus` | Avalik kandidaat |
| Vaimne tervis | `vaimse-tervise-kaardistus`, `vaimse-tervise-portaal` | Avalik hariv sisu; isiklikku infot mitte |
| Vaimne intellekt | `vaimse-intellekti-kaardistus`, `vaimse-intellekti-portaal` | Avalik kandidaat |
| Teadvus ja perspektiiv | `teadvuse-ja-perspektiivi-kaardistus` | Avalik kandidaat |
| Intiimsus ja rahuldus | `intiimsuse-ja-rahulduse-kaardistus` | Ainult üldine kokkuvõte, kuni Maiken otsustab teisiti |
| Ilu ja välimus | `ilu-ja-valimuse-kaardistus`, `ilu-ja-valimuse-portaal` | Avalik kandidaat |
| Patriootlikkus ja riiklus | `patriootlikkuse-ja-riikluse-kaardistus` | Avalik kandidaat |

### C. Meediaportaalid (4 olemas + 1 tulevane)

| Ruum | Avalikustamise vaikesoovitus |
|---|---|
| `laste-meedia-portaal` | Avalik kokkuvõte; alaealisi ei identifitseerita ega profileerita |
| `meeste-meedia-portaal` | Avalik kandidaat |
| `naiste-meedia-portaal` | Avalik kandidaat |
| `eakate-meedia-portaal` | Avalik kandidaat |
| Teismeliste meedia (portaal veel loomata) | Avalik kokkuvõte; alaealiste reeglid nagu laste puhul |

Kokku esimeses laines: **22 olemasolevat ruumi + 1 ühine pealeht**.
Hiljem lisandub teismeliste portaal 23. ruumina.

## 3. Repo- ja projektimudel

Valik: **üks repo iga olemasoleva ruumi kohta**, repo nimi = ruumi slug.
Nii on eksport 1:1, teemad ei segune ja iga portaali saab eraldi avalikustada,
peita või tagasi võtta. Kaardistuse ja portaali paarid (nt armastus) lingivad
teineteist registri kaudu; hiljem võib iga teema saada oma maandumislehe.

Lisaks kaks keskset repod:

- `MaikenEration.github.io` — avalik pealeht (veel loomata) (GitHubi ainus kasutaja-/organisatsioonisait
  konto kohta) koos kõigi avalike portaalide kaartidega.
- `Portaalid` — olemasolev avalik keskuse repo (Maikeni valik 2026-12-19):
  avalik keskregister, arhitektuuriplaan ja portaalide tutvustus. Sisemised
  märkmed, tundlikud otsused ja puhastamata andmed siia ei lähe.

Aadressid konto MaikenEration järgi (tekivad alles pärast repode loomist ja
Pagesi/Verceli sisselülitamist; enne seda neid ei oletata olemasolevaks):

- Pealeht: `https://maikeneration.github.io/`
- GitHubi versioon: `https://maikeneration.github.io/armastuse-portaal/`
- Verceli versioon: täpne aadress selgub projekti loomisel
- Lähtekood: `https://github.com/MaikenEration/armastuse-portaal`

Keskus on olemasolev avalik repo `Portaalid`
(https://github.com/MaikenEration/Portaalid) Maikeni otsusega 2026-12-19.
Avalikku reposse pannakse ainult puhastuskontrolli läbinud register ja plaan;
sisemised märkmed jäävad Muse'i töökihti.

Vercelis saab iga repo oma projekti: 22 portaali + pealeht = **23 projekti**,
tasuta Hobby piiri 200 sees hõlpsasti.

## 4. Piirid, mis tegelikult loevad

### GitHub Pages

- 1 kasutaja-/organisatsioonisait konto kohta; projektisaite piiramatult,
  kuid 1 sait repo kohta. Seega 22+ portaali on võimalik.
- Avaldatud sait kuni 1 GB; repo soovituslik piir 1 GB.
- Pehme piir 100 GB andmemahtu kuus ja 10 buildi tunnis
  (oma GitHub Actionsi töövoo puhul buildipiir ei kehti samamoodi).
- Tasuta plaanil peab Pagesi repo olema avalik ja sait on alati avalik.
- Ainult staatiline sisu: serveri-API-t, vormide töötlemist ega andmebaasi ei ole.

Allikas: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits

### Vercel Hobby (tasuta)

- Kuni 200 projekti ja 50 domeeni projekti kohta.
- 100 deploymenti ööpäevas kogu konto peale (libisev 24 h aken).
- Ainult isiklikuks/mitteäriliseks kasutuseks.
- Lisavõimalused: serverifunktsioonid/API, preview-deploymentid iga muudatuse
  kohta, keskkonnamuutujad, hiljem oma domeen.

Arvutus uuendamise kohta: kui kõik 23 projekti uuenevad 3 korda päevas,
on see 69 deploymenti — piiri sees. Iga tund kõiki uuendada ei saa
(23 × 24 = 552), seega avalik kiht uuendatakse pakettidena 2–3 korda päevas
või andmed laetakse eraldi JSON-failist ilma uue deploymentita.
Sisemised timerid töötavad edasi oma rütmis; avalik peegel ei pea iga
tunnise leiuga kohe kaasa liikuma.

## 5. Keskregister ja ristlinkimine

Keskne fail `portals.json` (mustand on selle plaani kõrval failis
`portals-registry.draft.json`). Iga kirje väljad:

- `id`, `name`, `group` (keskus / teema / meedia), `space_slug`
- `repo` ja `repo_url`
- `github_pages_url`, `vercel_url` (täidetakse pärast loomist, ei oletata)
- `visibility`: `public` / `summary-only` / `private` / `undecided`
- `status`: `planned` / `pilot` / `live` / `paused`
- `version`, `updated_at`, `zulip_channel` (kui on)

Sellest registrist genereeritakse automaatselt:

1. avalik pealeht kõigi `public` portaalide kaartidega;
2. iga portaali päis/jalus: „Teised portaalid“, „GitHubi versioon“,
   „Verceli versioon“, versioon ja uuendamise aeg;
3. Zulipi teavituslingid iga teema oma kanalisse, dedupe-märgituna.

Nii ei parandata linke kunagi 22 kohas käsitsi: muudetakse registrit ja
lehed ehitatakse uuesti. `private` ja `summary-only` portaalid pealehele
ei ilmu või ilmuvad ainult üldise kirjeldusega, vastavalt Maikeni otsusele.

## 6. Andmevoog ja uuendamine

```text
Muse timerid ja baasid (iga teema oma baasis, teemad ei segune)
        |
        v
Toimetaja pakett (kvaliteedi- ja privaatsuskontroll)
        |
        v
Eksport portaali reposse (Markdown/JSON + staatiline build)
        |
        +--> GitHub Pages (staatiline peegel)
        +--> Vercel (elavam versioon samast commitist)
        |
        v
Keskregistri uuendus (versioon, aeg, aadressid)
        |
        v
Zulip: valitud leiud iga teema oma kanalisse
```

Iga avaldatud kirje säilitab kehtiva linkimisreegli: algallikas, autor/kanal,
täpne süvalink, eraldi kuupäevad (avaldamine, kogumine, portaali lisamine,
uuendus), kontekst, märksõnad/sünonüümid/hashtagid, tõenduse tugevus ja piirid
ning lingi staatus. URL-e ei oletata; taastamata lingid märgitakse ausalt.

## 7. Privaatsus, turve ja sisu reeglid

- Avalik repo tähendab, et **kogu sisu ja ajalugu on avalik**. Enne esimest
  pushi käib iga repo läbi puhastuse: ei paroole, võtmeid, isikuandmeid,
  erakirju ega sisemisi märkmeid.
- Intiimsuse portaal: ainult üldine kokkuvõte, kuni Maiken otsustab teisiti.
- Laste ja teismeliste meedia: alaealisi ei identifitseerita ega profileerita;
  autoribaas ainult avalike täiskasvanute/organisatsioonide kohta;
  tundlikud juhtumid ainult anonüümselt/koondina.
- Vaimne tervis ja teised terviseteemad: hariv sisu, mitte isiklikud andmed
  ega diagnoosid.
- Autoriõigus: avalik kiht sisaldab kokkuvõtteid, tsitaate mõistlikus mahus
  ja süvalinke originaalidele, mitte teiste artiklite täiskoopiaid.
- Kontod loob ja ühendab konto omanik ise ühe korra (GitHub → Vercel OAuth,
  ainult valitud repod). Paroole ega API-võtmeid käsitsi ei kopeerita.
  Marigold töötab pärast seda antud loa piires: loob repod/projektid,
  deployb, lingib ja uuendab.

## 8. Teostuse etapid

### Etapp 0 — otsused (Maiken)
- ~~GitHubi kasutajanimi ja Verceli konto~~ — tehtud 2026-12-19: GitHub
  MaikenEration, Vercel ühendatud, repovalik tehtud ja ligipääs kontrollitud.
- ~~Keskuse repo valik~~ — Maiken valis 2026-12-19 olemasoleva avaliku repo
  `Portaalid`.
- Millised portaalid lähevad avalikuks, millised jäävad kokkuvõtteks/privaatseks.
- Pilootportaali valik (soovitus: `lillede-visuaalne-kaart`).

### Etapp 1 — piloot ühe portaaliga
- Üks repo, GitHub Pages + Vercel projekt, keskregister, ristlingid.
- Kontroll: uuendusvoog baasist avalike lehtedeni, versioonimärge,
  lingikontroll, mobiilivaade, tagasivõtmise võimalus.
- Piloot on valmis, kui üks uus leid jõuab mõlemale avalikule lehele
  ilma käsitsi kopeerimiseta ja aadressid on registris õiged.

### Etapp 2 — keskus
- Avalik pealeht `MaikenEration.github.io`; keskus on repo `Portaalid`.
- `atlaste-atlas` ja `atlaste-portaal` avalike versioonidena.

### Etapp 3 — teemaportaalid lainetena
- Esmalt üheruumilised teemad (lilled, taimetoit, füüsiline tervis,
  teadvus, patriootlikkus), siis paarid (armastus, naiste uuenemine,
  vaimne tervis, vaimne intellekt, ilu).
- Intiimsus ainult üldise kokkuvõttena või jääb avalikust kihist välja.

### Etapp 4 — meediaportaalid
- Laste, meeste, naiste ja eakate portaalid; teismeliste portaal luuakse
  enne selle avalikustamist.
- Avalik kiht näitab kokkuvõtteid ja allikakaarte; sisemised baasid
  ja tunnitöö jäävad Muse'i.

### Etapp 5 — automaatika ja rütm
- Avaliku kihi paketuuendus 2–3 korda päevas (deploymentipiiri sees),
  öörahu 23–07 nagu praegu, suured hoiatused eraldi.
- Iganädalane linkide ja registri audit; katkised lingid märgitakse,
  mitte ei oletata uut aadressi.

### Etapp 6 — hilisemad võimalused
- Oma domeen ja alamdomeenid portaalidele (nt `lilled.<domeen>`).
- Verceli lisafunktsioonid: ühtne otsing, vormid, API teistele agentidele.
- Server/andmebaas ainult siis, kui staatiline mudel enam ei piisa.

## 9. Mida see plaan ei tee

- Ei loo kontosid Maikeni nimel ega nõustu tema eest tingimustega.
- Ei avalikusta ühtegi portaali ilma eraldi heakskiiduta.
- Ei vii sisemisi baase, timereid ega tundlikke andmeid avalikku reposse.
- Ei sega teemasid: iga portaal, repo, kanal ja baas jääb oma teema juurde;
  keskregister hoiab ainult aadresse ja olekut, mitte teemade sisu.

## Keskregistri ühe kirjutaja reegel (2026-12-19)

Maiken kinnitas 2026-12-19: `portals.json` keskregistrit uuendatakse ainult
kaugseisu (GitHubi Portaalid repo praegune `portals.json`) värskelt lugedes
ja oma muudatust sellega ühendades. Kohaliku vana koopia pealt kogu faili
ülekirjutamine on keelatud, sest see kustutab teiste lõimede kirjed.
Pärast pushi loetakse register tagasi ja kontrollitakse, et ükski elus
portaal ei kadunud.
