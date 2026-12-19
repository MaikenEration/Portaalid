# Portaalide versioonisüsteem: snapshot enne suurt muudatust

Kehtestatud: 2026-12-19, Maikeni korraldus.
Põhimõte: suurte veebiloogika muudatuste eel jääb täis HTML koopia serveris
ligipääsetava alamversioonina alles, et näha suuremaid astmeid ja mis enne
oli — juhuks kui otsustatakse, kas uus meeldib või pööratakse tagasi.

## 1. Millal snapshot on kohustuslik

Snapshot tehakse ENNE iga suurt muudatust, näiteks:
- lehe struktuuri, navigatsiooni või disainisüsteemi muutus;
- uue tehnoloogia/kihi lisamine (nt interaktiivne kiht, chat, app);
- andmemudeli või data.json kuju muutus;
- portaali ühendamine teiste lehtedega või ümber suunamine;
- iga muudatus, mille tagasipööramine ilma koopiata oleks raske.

Väikesed sisuuuendused (uued leiud, parandused) snapshoti ei vaja — need
käivad tavalise pakettuuenduse ja GitHubi ajaloo kaudu.

## 2. Mida snapshot sisaldab

- `index.html` — täis HTML koopia koos inline stiilide/skriptidega;
- `data.json` — andmed samal hetkel;
- `README.md` — versioon, kuupäev, mis muutus, miks, kes kinnitas;
- vajadusel pildid/assetid, mida leht kasutab.
Snapshot on staatiline ja töötab ilma elava portaali loogikata.

## 3. Kus snapshot elab (serveris ligipääsetav alamtee)

- GitHub: `MaikenEration/Portaalid` alamkaust
  `versioonid/<portaal>/<AAAA-KK-PP>/` (nt
  `versioonid/atlaste-portaal/2026-12-19/`).
- Vercel: sama pakett alamteel `/v/<AAAA-KK-PP>/` portaali enda aadressil,
  kui deploy seda toetab; muidu GitHubi alamkaust on ligipääsetav versioon.
- Versiooninumber: kuupäev + vajadusel järjekorranumber samal päeval
  (`2026-12-19`, `2026-12-19.2`) ja portaali versioonimärge registris.

## 4. Võrdlusvaade astmete kaupa

- Iga portaali jaluses/päises link „Versioonid“ viib indeksile, kus
  versioonid on kronoloogiliselt astmetena: kuupäev, mis muutus, link
  snapshotile ja link praegusele.
- Võrdlus: vana ja uus avatakse kõrvuti (kaks vahelehte või
  võrdlusvaade), erinevused loetletakse README-s, mitte ei arvata.
- Suuremad astmed märgitakse eraldi (nt „enne interaktiivset kihti“,
  „enne uut disaini“), et areng oleks nähtav ka hiljem.

## 5. Tagasipööramine

1. Vali snapshot indeksist (kuupäev/versioon).
2. Kopeeri snapshoti `index.html` + `data.json` portaali paketti tagasi
   (või suuna deploy snapshoti commitile).
3. Push GitHubi ja deploy Vercelisse tavalise paketivoo kaudu,
   loe tagasi ja kontrolli avalik avanemine.
4. Märgi registrisse versioon ja tagasipööramise põhjus; snapshot jääb
   alles, seda ei kustutata.

## 6. Kinnitamine

- Snapshoti tegemine ei vaja eraldi heakskiitu — see on kaitse.
- Snapshoti avalikuks panemine järgib portaali enda avalikustamise
  heakskiitu; uue portaali esmaavaldamine vajab Maikeni heakskiitu.
- Tagasipööramise otsustab Maiken; Marigold valmistab võrdluse ette.

## 7. Esimene snapshot-indeks (2026-12-19)

Allikas: värske remote `portals.json` (MaikenEration/Portaalid),
24 kirjet, 13 elavat. Esimesed snapshotid kopeeriti GitHubi
2026-12-19 Maikeni heakskiidul (allikas commit
`5f9dab681399a9b7681f1c88b7d49360a16e85a9`, failide suurused ja
Git blob-räsid kontrollitud).

| Portaal | URL | Pakett GitHubis | Versioon/commit | Uuendatud | Snapshot |
|---|---|---|---|---|---|
| Atlaste portaal (`atlaste-portaal`) | https://atlaste-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/atlaste-portaal | f19f26350e7bb812f32b62f4cbab3de3742d5fb6 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Lillede visuaalne kaart (`lillede-visuaalne-kaart`) | https://lillede-visuaalne-kaart.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/lillede-visuaalne-kaart | 0.1-piloot | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Füüsilise tervise ja treeningu kaardistus (`fuusilise-tervise-ja-treeningu-kaardistus`) | https://fuusilise-tervise-ja-treeningu-kaar.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/fuusilise-tervise-ja-treeningu-kaardistus | 1c3e5f7aaf09ab126e542bd53e020c092e0005c5 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Vaimse tervise portaal (`vaimse-tervise-portaal`) | https://vaimse-tervise-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/vaimse-tervise-portaal | 015d5959dbb3e7172eb903ed797c52e9c73da5f4 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Vaimse intellekti portaal (`vaimse-intellekti-portaal`) | https://vaimse-intellekti-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/vaimse-intellekti-portaal | 013c16270a6c8dbd24b028cc05f0b694171fb776 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Teadvuse ja perspektiivi kaardistus (`teadvuse-ja-perspektiivi-kaardistus`) | https://teadvuse-ja-perspektiivi-kaardistus.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/teadvuse-ja-perspektiivi-kaardistus | 0.2 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Intiimsuse ja rahulduse portaal (`intiimsuse-ja-rahulduse-kaardistus`) | https://intiimsuse-ja-rahulduse-kaardistus.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/intiimsuse-ja-rahulduse-kaardistus | v0.2 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Ilu ja välimuse portaal (`ilu-ja-valimuse-portaal`) | https://ilu-ja-valimuse-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/ilu-ja-valimuse-portaal | fa1e20f9d69db8ef5e2810e3ca43ac91d572bf09 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Patriootlikkuse ja riikluse kaardistus (`patriootlikkuse-ja-riikluse-kaardistus`) | https://patriootlikkuse-ja-riikluse-kaardis.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/patriootlikkuse-ja-riikluse-kaardistus | 8aba1514c971c5aa7984768519009a98e330ce04 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Laste meedia portaal (`laste-meedia-portaal`) | https://laste-meedia-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/laste-meedia-portaal | 033196389701d9efb568ee951c6cf866a8da8067 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Meeste meedia portaal (`meeste-meedia-portaal`) | https://meeste-meedia-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/meeste-meedia-portaal | 75e5fe6b12fa13edc338322d411cc3007a76052c | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Teismeliste meedia portaal (veel loomata) (`teismeliste-meedia-portaal`) | https://teismeliste-meedia-portaal.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/teismeliste-meedia | c20955cf3b6b4feb469a625436b4d12b2efeb8bf | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
| Margus/Markus nimeuuring (`margus-markus-nimeuuring`) | https://margus-markus-nimeuuring.vercel.app | https://github.com/MaikenEration/Portaalid/tree/main/margus-markus-nimeuuring | 096deb4223c5367dbdcbf8b5cd27a0a755752062 | 2026-12-19 | snapshot tehtud 2026-12-19 (`versioonid/<portaal>/2026-12-19/`) |
Märkused:
- Teismeliste portaali aadress registris on
  https://teismeliste-meedia-portaal.vercel.app, varasem kontrollitud
  aadress oli https://teismeliste-meedia-portaal-maikeneration.vercel.app —
  lõplik aadress vajab auditi, URL-e ei oletata.
- Vaimse tervise ja vaimse intellekti URL-id on registris olemas
  (vaimse-tervise-portaal.vercel.app, vaimse-intellekti-portaal.vercel.app),
  varasem „täitmata“ märge on aegunud.
- Esimesed snapshotid on tehtud kõigile 13 elavale portaalile
  `versioonid/<portaal>/2026-12-19/` alla. Erandid: teismeliste pakett
  sisaldab ainult index.html + README (data.json paketis puudub);
  margus-markus-nimeuuring sisaldab lisaks uuringu .md ja audio teksti;
  fuusilise pakett sisaldab `data/` alamkausta registrifailiga.

## 8. Ettepanek GitHubi panekuks

1. Lisa repo juurde `VERSIOONID.md` (see fail) ja kaust `versioonid/`.
2. Iga elava portaali esimene snapshot alamkausta kuupäevaga 2026-12-19.
3. Portaali jalusesse link „Versioonid“.
4. Registrisse (`portals.json`) uus väli `versions_url` iga portaali kohta,
   ühe kirjutaja reegliga: värske remote lugemine + ühendamine + tagasilugemine.
