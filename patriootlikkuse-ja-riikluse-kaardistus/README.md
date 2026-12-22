# Patriootlikkuse ja riikluse kaardistus

Elav eestikeelne portaal patriootlikkuse ja riikluse teemal: ringid inimesest ja igapäevaelust kultuuri, riigi ja institutsioonide, liitude ning inimkonna/planeedi/tulevikuni; ajalugu, fundament, kultuur, meediakanalite kaart, uudised ja leiud.

- Keskus: https://github.com/MaikenEration/Portaalid
- Andmed: `data.json` (1786 avalikku kirjet, 5267 süvalinki; sisemised worker-märkmed välja jäetud, register säilitab täisajaloo), metaandmed `portal.json`
- Uuendatud: 2026-12-22
- Zulip: #patriootlikkus-ja-riiklus (Maikeni organisatsioon)

## Allikareegel

Iga kirje juures on alglugu (originaalpealkiri, autor/organisatsioon, kanal), täpne süvalink URL-ina, eraldi kuupäevad (avaldamine, kogumine, portaali lisamine), kontekst/lisalingid ja lingi staatus. URL-e ei oletata kunagi; taastamata link on staatuses nähtav ja auditi järjekorras. Baas on tõe allikas, see repo on avalik staatiline peegel; Verceli versioon kasutab sama andmesisu elavama esitusega.

## Sisu piirid

Neutraal, allikatele omistatud käsitlus. Empiirika, normatiivne argument, ajalugu ja spekulatsioon on eristatud; tõenduse piirid on kirjete juures. Reklaamivaba.

## Parandused

- 2026-12-22: batch-uuendus registri snapshotist 2026-12-22 08:54 EET (2004 registririda; 216 sisemist worker-/öö-/valvemärget avalikust alamhulgast välja jäetud ainult ekspordist, sh 2 varasemat kontrollmärget, mis 2026-12-19 paketis olid). Kaks täpset duplikaadipaari (mustand + toimetaja versioon) liidetud üheks kirje mustandi kontekst säilitades. Lingistaatus kanooniline nelja väärtusega: otsingutaseme kontroll ja taastamata algloo märge loevad „kontrollitud osaliselt“ alla. Näidisloo taastamata süvalingi kohatäide on kirje kontekstis sõnaselgelt märgitud. Üks isiklik kontakt-e-post avalikust paketist eemaldatud.
- 2026-12-19: avalik alamhulk puhastatud — 97 sisemist worker-märget (sh kohaliku failitee viited) eemaldatud ainult ekspordist, mitte registrist; mitu süvalinki real eraldatud `urls`-loendisse (enne üks katkine href). Staatus `taastamata` (8 kirjet) tähendab, et alglugu süvalink on auditi järjekorras, kuigi lisalingid võivad kirje juures olemas olla.
