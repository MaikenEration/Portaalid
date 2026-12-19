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
