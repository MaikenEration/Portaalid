# Snapshot 2026-12-19 — Intiimsuse ja rahulduse portaal

- Portaal: `intiimsuse-ja-rahulduse-kaardistus`
- Versioon: 2026-12-19 (esimene snapshot, aste enne järgmisi suuri muudatusi)
- Paketi versioon/commit registris: v0.2
- Elav aadress snapshoti tegemisel: https://intiimsuse-ja-rahulduse-kaardistus.vercel.app
- Allikas: `MaikenEration/Portaalid/intiimsuse-ja-rahulduse-kaardistus` commit `5f9dab681399a9b7681f1c88b7d49360a16e85a9`
- Mis muutus: sisu ei muudetud; praegune pakett kopeeriti täpselt (failide suurused ja Git blob-räsid kontrollitud) alamversiooniks `versioonid/intiimsuse-ja-rahulduse-kaardistus/2026-12-19/`, Maikeni heakskiidul 2026-12-19.
- Failid: README.md, data-1.json, data-2.json, data-3.json, data-4.json, data-5.json, data-6.json, data-7.json, data-8.json, data-9.json, data.json, index.html, vercel.json

---

## Algne paketi README

# Intiimsuse ja rahulduse portaal

Reklaamivaba eestikeelne elav portaal täiskasvanutele intiimsusest ja rahuldusest:
keha ja tervis, suhted ja kommunikatsioon, ajalugu ja fundament, kultuur ja
kirjandus, teadus ja tõendus, uudised, allikakaardid ning varjud ja turvalisus.
Lähedus eeldab vaba, teadlikku ja tagasivõetavat nõusolekut; portaal ei diagnoosi
ega asenda arsti, psühholoogi ega kriisiabi (112, ohvriabi 116 006).

- `index.html` — portaali leht: otsing, ringi ja hashtag'i filter,
  kronoloogiline sorteerimine mõlemat pidi
- `data.json` — sama andmestik masinloetavalt
- Keskus: https://github.com/MaikenEration/Portaalid

Seis 2026-12-19 15:49 Europe/Tallinn (avalik pakett v0.2): registri
snapshot'is 1031 kirjet, avalikus paketis **1029 kirjet** ja 1029 unikaalset
põhi-süvalinki, 2889 kontekstilingu esinemist (2324 unikaalset). Iga kirje
juures on alglugu, autor/organisatsioon, kanal, täpne süvalink URL-tekstina,
lisalingid kontekstiga, eraldi kuupäevad (allika avaldamine, kogumine, portaali
lisamine, uuendus), ring/sektsioon/perspektiiv, tõenduse tugevus ja piirid,
märksõnad, hashtagid, markerid ja lingi staatus.

Piirangud ja ausus: duplikaadid INT-082 ja INT-894 on ühendatud vastavalt
INT-386 ja INT-399 alla ega ilmu eraldi kirjetena; 30 kirjel on lingi staatus
märgitud taastamist vajavana; URL-e ei oletata kunagi ja kõiki välislinke ei ole
elavalt testitud. Sisu algallikas on portaali baas/register; see on selle
puhastatud avalik pakett — sisemisi töölogisid, mustandeid, auditijärjekordi,
saladusi ega isikuandmeid siin ei ole. GitHubi ja Verceli versioon kasutavad
sama andmestikku ja uuenevad partiidena.
