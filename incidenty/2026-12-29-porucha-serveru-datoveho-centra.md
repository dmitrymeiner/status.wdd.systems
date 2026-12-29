---
nazev: Výpadek e-mailu kvůli poruše u poskytovatele datového centra
zacatek: 2026-12-29 12:05
konec: 2026-12-29 12:17
sluzby: email
---

V datovém centru v Norimberku selhal fyzický server našeho poskytovatele infrastruktury Hetzner, na kterém běží náš poštovní server ([hlášení Hetzneru](https://status.hetzner.com/incident/95014f93-905b-4079-923d-6ee48bfcb187), porucha 12:05–12:15). Poštovní server byl po tu dobu nedostupný a po odstranění poruchy znovu nastartoval.

- **Co nefungovalo:** přístup ke schránkám (poštovní programy i webmail), odesílání a příjem e-mailů.
- **Co fungovalo:** weby, DNS, ovládací panel a zálohy. Běží na jiných serverech a výpadek se jich netýkal.
- **Příchozí pošta:** odesílající servery doručení samy opakují, zprávy z doby výpadku by proto měly dorazit se zpožděním.
- **Odchozí pošta:** pokud se vám v té době nepodařilo e-mail odeslat, pošlete ho prosím znovu.
- **Naměřená nedostupnost:** schránky 10 min 35 s, odesílání 11 min 41 s. Měříme zvenku jednou za minutu, server sám znovu běžel od 12:15:48.
- **Do dostupnosti podle SLA se výpadek započítává.** Měsíční garance 99,5 % zůstává dodržená.

Poruchu odstranil Hetzner, její příčinu nezveřejnil. Po obnovení provozu jsme server zkontrolovali: všechny poštovní služby běží, fronta je prázdná a chyby disku jsme v záznamech nenašli.
