# Snapshot 2026-12-19 — Vaimse tervise portaal

- Portaal: `vaimse-tervise-portaal`
- Versioon: 2026-12-19 (esimene snapshot, aste enne järgmisi suuri muudatusi)
- Paketi versioon/commit registris: 015d5959dbb3e7172eb903ed797c52e9c73da5f4
- Elav aadress snapshoti tegemisel: https://vaimse-tervise-portaal.vercel.app
- Allikas: `MaikenEration/Portaalid/vaimse-tervise-portaal` commit `5f9dab681399a9b7681f1c88b7d49360a16e85a9`
- Mis muutus: sisu ei muudetud; praegune pakett kopeeriti täpselt (failide suurused ja Git blob-räsid kontrollitud) alamversiooniks `versioonid/vaimse-tervise-portaal/2026-12-19/`, Maikeni heakskiidul 2026-12-19.
- Failid: README.md, data.json, index.html, vercel.json

---

## Algne paketi README

# Vaimse tervise portaal

Reklaamivaba eestikeelne vaimse tervise portaal: kontrollitud leiud, algallikad,
täpsed süvalingid, eraldi kuupäevad, kontekst, märksõnad ja tõenduse piirid.
See ei ole diagnoos ega individuaalne ravisoovitus.

- `index.html` — portaali leht (otsing, ringide filter, kronoloogiline sorteerimine)
- `data.json` — sama andmestik masinloetavalt; GitHubi ja Verceli versioon
  kasutavad sama data, Vercelis võivad olla lisafunktsioonid
- Abi Eestis: 112 (eluoht), 116 006 (kriisinõustamine), 116 123 (hingehoiu
  telefon, iga päev 10.00–00.00), 1220 (perearsti nõuandetelefon),
  116 111 (lasteabi) — kontrollitud 19.12.2026, https://enesetunne.ee/millised-on-abivoimalused/
- Keskus ja arhitektuuriplaan: https://github.com/MaikenEration/Portaalid

Sisu algallikas on vaimse tervise portaali baas/register Muse'is; see pakett on
selle kontrollitud avalik väljavõte (2026-12-19, 1640 kirjet). Uuendused tulevad
pakettidena toimetaja kontrolli kaudu, dedupe-märgitult. URL-e ei oletata
kunagi; 13 taastamata linki ja puuduvad autorid on ausalt märgitud.
