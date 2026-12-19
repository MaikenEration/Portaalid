# Snapshot 2026-12-19 — Ilu ja välimuse portaal

- Portaal: `ilu-ja-valimuse-portaal`
- Versioon: 2026-12-19 (esimene snapshot, aste enne järgmisi suuri muudatusi)
- Paketi versioon/commit registris: fa1e20f9d69db8ef5e2810e3ca43ac91d572bf09
- Elav aadress snapshoti tegemisel: https://ilu-ja-valimuse-portaal.vercel.app
- Allikas: `MaikenEration/Portaalid/ilu-ja-valimuse-portaal` commit `5f9dab681399a9b7681f1c88b7d49360a16e85a9`
- Mis muutus: sisu ei muudetud; praegune pakett kopeeriti täpselt (failide suurused ja Git blob-räsid kontrollitud) alamversiooniks `versioonid/ilu-ja-valimuse-portaal/2026-12-19/`, Maikeni heakskiidul 2026-12-19.
- Failid: README.md, data.json, index.html, vercel.json

---

## Algne paketi README

# Ilu ja välimuse portaal

Reklaamivaba eestikeelne ilu ja välimuse portaal: kontrollitud leiud,
algallikad, täpsed süvalingid, eraldi kuupäevad, kontekst, märksõnad ja
tõenduse piirid.

- `index.html` — portaali leht (otsing, ringi- ja liigifilter, kronoloogiline sorteerimine)
- `data.json` — sama andmestik masinloetavalt; GitHubi ja Verceli versioon
  kasutavad sama data, Vercelis võivad olla lisafunktsioonid
- Keskus ja arhitektuuriplaan: https://github.com/MaikenEration/Portaalid

Sisu algallikas on ilu ja välimuse portaali baas/register Muse'is; see pakett
on selle kontrollitud avalik väljavõte (v0.1, 2026-12-19): portaali 300 uusimat
postitust (id 191–490), 790 allikat ja 35 allikakanalit. Vanemad postitused
jäävad esialgu ainult portaali baasi ja lisatakse järgmistes pakettides.
Avaldatud Maikeni heakskiidul 2026-12-19. Uuendused tulevad pakettidena
toimetaja kontrolli kaudu, dedupe-märgitult. URL-e ei oletata kunagi;
taastamata lingid ja kuupäevad märgitakse ausalt.
