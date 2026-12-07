# SRC-Sdilene-SOC-CR-hSOC-KOC — Veřejné a komunitní modely sdíleného SOC v ČR (CESNET hSOC a KOC Jihomoravského kraje)

- **Citační klíč:** `cesnet2026hsoc`, `jmk_koc`
- **Admiralty hodnocení:**
  - Portál iniciativy Hospital SOC sdružení CESNET (`hsoc.cesnet.cz`): **A2** (národní výzkumná e-infrastruktura CESNET, z. s. p. o. s přímou institucionální podporou MZČR; zveřejněné aktuální počty zapojených subjektů a harmonogram aktivit)
  - Portál Jihomoravského kraje (`kr-jihomoravsky.cz`): **A1** (oficiální tisková zpráva samosprávného kraje o provozu vlastního Kybernetického operačního centra)
- **Kanonické URL a datum přístupu (`2026-12-07`):**
  - CESNET Hospital SOC (hSOC): https://hsoc.cesnet.cz/
  - Jihomoravský kraj — Kybernetické operační centrum (KOC) pro krajské nemocnice: https://www.kr-jihomoravsky.cz/Default.aspx?ID=434484&TypeID=2
- **Relevantní KIQ:** **KIQ4** (primární — nekomerční/veřejné a sektorové modely sdíleného SOC pro nemocnice a krajské organizace), **KIQ2** (řešení personální bariéry ve zdravotnictví a veřejné správě)

---

## Ověřená fakta a klíčová čísla

### 1. Komunitní sektorový model: Hospital SOC (hSOC / CESNET)
- **Koncept a institucionální zakotvení:** Komunitní iniciativa a sdílená platforma pro poskytovatele zdravotních služeb koordinovaná sdružením **CESNET, z. s. p. o.** na základě společného memoranda a dopisu o podpoře **Ministerstva zdravotnictví ČR (MZČR)**.
- **Aktuální rozsah zapojení (ověřeno k prosinci 2026):**
  - **84 zapojených subjektů**
  - **218 zapojených osob**
  - **23 nemocnic přímo připojených do zabezpečené sítě `hSOC-VRF`** (v letech 2025–2026 nově zapojeny mj. Fakultní nemocnice Ostrava 12. 8. 2026, Pardubická nemocnice 24. 10. 2025, Ústav hematologie a krevní transfuze 13. 10. 2025, Vojenská nemocnice Brno 1. 10. 2025 a Psychiatrická nemocnice Bohnice 15. 4. 2025)
  - **30+ zorganizovaných workshopů a seminářů** (vč. tematických seminářů k zákonu č. 264/2025 Sb., dodavatelskému řetězci zdravotnické techniky 4. 11. 2026, hlášení incidentů 11. 11. 2026 a školení na monitorovací nástroje `exaFS` a `FTAS` 4. 12. 2026).
- **Struktura sdílení:** Pracovní skupiny pro manažery kybernetické bezpečnosti (`hSOC-MKB`) a technické týmy (`hSOC-TECH`), sdílení varování, bezpečnostních událostí a společných monitorovacích nástrojů.

### 2. Regionální veřejný model: Kybernetické operační centrum (KOC) Jihomoravského kraje
- **Vznik a rozšíření:** Krajský úřad Jihomoravského kraje zřídil **Kybernetické operační centrum (KOC)** již v roce **2016** jako jedno z prvních krajských dohledových center v ČR. Původně chránilo sítě krajského úřadu; po vlně útoků na české nemocnice bylo rozšířeno na **všechny krajské nemocnice, Zdravotnickou záchrannou službu JMK a další příspěvkové organizace kraje**.
- **Technický a provozní model:** KOC centrálně monitoruje pracovní stanice a servery připojených organizací pomocí technologií **EDR** (Endpoint Detection and Response) s možností **aktivní reakce** (okamžitá izolace podezřelé stanice či serveru od sítě proti šíření ransomwaru).
- **Ekonomický důvod sdílení:** Vedoucí oddělení KOC Aleš Staněk výslovně identifikuje nedostatek odborníků na trhu a rozpočtové limity jednotlivých příspěvkových organizací jako hlavní překážky, které centrální krajský tým překonává sdílením specialistů a technologií.

---

## Poznámky k omezením / možnému zkreslení zdroje
- Ani komunitní platforma `hSOC`, ani krajské `KOC` nezveřejňují přesný interní headcount analytiků ani detailní smluvní SLA srovnatelné s komerčními SOC 2/3 audity (např. O2 SEC). Oba příklady však prokazatelně dokládají, že ve veřejném a zdravotnickém sektoru v ČR vznikají životaschopné **sdílené (non-commercial / public) alternativy** ke komerčnímu 24/7 SOC.
- Tisková zpráva JMK o rozšíření KOC na nemocnice nenese na portálu explicitní datum vydání (obsahově spadá do období po útocích na nemocnice v Benešově a Brně, tedy po nástupu vedení kraje v letech 2020–2021).
