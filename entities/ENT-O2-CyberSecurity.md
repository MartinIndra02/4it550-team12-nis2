# ENT-O2-CyberSecurity — O2 Czech Republic / O2 Security Expert Center

**Kategorie hráče:** Telekomunikační operátor, poskytovatel cloudu, síťové bezpečnosti a komerčního SOC (MSSP)  
**Relevantní KIQ:** `KIQ3`, `KIQ4`  
**Datum aktualizace:** `2026-12-03`

---

## Ověřená fakta (se zdroji)

### Vlastnická struktura a finanční síla (2024–2025)
- **Vlastník:** **O2 Czech Republic a.s.** (IČO: 60193336) je ze **100 % vlastněna skupinou PPF**. Při strategické transakci, v níž skupina *e&* (Emirates Telecommunication Group) vstoupila do *PPF Telecom Group* (vznik *e& PPF Telecom Group* pro Slovensko, Maďarsko, Bulharsko a Srbsko), **byla česká aktiva O2 Czech Republic a CETIN Czechia z transakce explicitně vyjmuta** a zůstala plně pod kontrolou PPF [PPF, `https://www.ppf.eu/en/press-release/ppf-closes-a-major-transaction-and-forms-a-partnership-with-e-a-global-technology`].
- **Finanční výsledky (celá společnost):**
  - *Rok 2024:* Tržby mateřské O2 Czech Republic a.s. dosáhly cca **35,8 mld. Kč**.
  - *Rok 2025:* Konsolidované výnosy vzrostly meziročně o cca 6,9 % na **39 659 mil. Kč** (téměř 40 mld. Kč), čistý zisk dosáhl **6 065 mil. Kč** [Kurzy.cz, `https://zpravy.kurzy.cz/860905-o2-jako-cesky-stroj-na-penize-za-rok-2025-dalsi-vyrazny-zisk-a-miliardy-pro-ppf/`].
  - Samostatné tržby čistě za divizi kybernetické bezpečnosti / O2 SEC nejsou v otevřených zdrojích veřejně publikovány.

### Infrastruktura, SOC kapacity a provozní model (ověřeno z nezávislého auditu BDO)
Zdroj: `raw/O2-Czech-Republic-SOC-3-Report.pdf` (BDO Consulting s.r.o., SOC 3 Report za období 1. 12. 2023 – 30. 11. 2024, výrok *Unqualified* ze dne 20. 1. 2025; kanonická URL: `https://www.o2.cz/podnikatele-a-firmy/-a215523?field=data`):
- **Subdodavatelská architektura ve skupině PPF:**
  - **CETIN a.s.** (sesterská společnost) vlastní a provozuje ne-IT infrastrukturu a fyzickou bezpečnost dvou datových center v Praze (**DC Chodov** a **DC Stodůlky**), certifikovaných na úrovni **TIER/RATE III**.
  - **O2 IT services s.r.o.** (dceřiná společnost) zajišťuje provoz hardwaru, virtualizační platformy pro O2 Cloud a Service Desk.
  - Samotné bezpečnostní služby (O2 Security a O2 SEC) jsou provozovány přímo zaměstnanci **O2 Czech Republic a.s.**
- **Provozní model rolí v O2 Security Expert Center (O2 SEC):**
  - **L1 Security Operator:** Režim **24/7** — nepřetržitý dohled, vyhodnocování alertů a bezpečnostních událostí z monitorovacích systémů.
  - **L2 Security Analyst:** Režim **8/5 se standby pohotovostí mimo pracovní dobu** — hloubková analýza na základě zjištění L1, reporting a komunikace se zákazníky.
  - **L3 Security Architect:** Režim **8/5 s možností standby pohotovosti** — komunikace s dodavateli, onboarding klientů a technická podpora dalším týmům.
  - Přesný počet zaměstnanců (headcount) v O2 SEC není ve zprávě ani v otevřených zdrojích veřejně publikován.
- **Technologické portfolio a partneři v rozsahu auditu:**
  - *O2 Security:* NGFW Advanced/Premium (geograficky redundantní, TIER III), **O2 AntiDDoS** (integrovaný přímo na úrovni ISP hraničních routerů s BGP přesměrováním a NetFlow analýzou), O2 Antispam; pro rezidenty a SMB navíc síťová ochrana *O2 Security* bez instalace do koncových zařízení.
  - *O2 Security Expert Center (O2 SEC):* Multitenantní prostředí v HA active-active clusteru, sběrné kolektory v DMZ klienta, **O2 Log Management (LM)**, **O2 SIEM**, detekce síťových anomálií, ticketovací systém.
  - *Klíčoví certifikovaní technologičtí partneři uvedení v auditu:* **VMware, Veeam Software, Fortinet**.
  - *Vzdělávání pro NIS2:* O2 dále rozvíjí vzdělávací platformu **O2 Cyber Academy** (phishingové simulace a školení lidského faktoru).

### Oficiální ceníkové ceny SOC / SIEM / Log Managementu
Zdroj: `raw/O2-Cenik-Security-Expert-Center.pdf` (účinný od 2. 2. 2022; kanonická URL: `https://www.o2.cz/-a360539?field=data&_linka=a1344643`):

| Služba | Parametr / modelace | Měsíční ceníková cena (CZK) |
|---|---|---|
| **O2 SEC** (plný 24/7/365 dohled + LM + SIEM + reporting) | 500 EPS | 240 000 Kč |
| **O2 SEC** | 1 000 EPS | 300 000 Kč |
| **O2 SEC** | 5 000 EPS | 840 000 Kč |
| **O2 SEC** | 10 000 EPS | 1 520 000 Kč |
| **O2 SIEM** (vyhodnocování událostí, bez 24/7 SOC týmu) | 500 – 10 000 EPS | 153 000 – 969 000 Kč |
| **O2 LM** (úložiště logů & log management) | 50 – 1 000 GB/den | 51 000 – 323 000 Kč |

*(Pozn.: Ceník z roku 2022 odkazuje na původní vyhlášku č. 82/2018 Sb. a představuje veřejný řádový benchmark ceníkových cen před případnými individuálními slevami či valorizací.)*

### Certifikace a nezávislé audity
- **SOC 3 / SOC 2 (AICPA Trust Services Criteria):** Nezávislý audit BDO Consulting s.r.o. (Security, Availability, Confidentiality, Processing Integrity, Privacy), výrok *Unqualified* (`raw/O2-Czech-Republic-SOC-3-Report.pdf`).
- **ISO normy (v rozsahu integrovaného systému řízení):** **ISO/IEC 27001** (doplněno o **ISO/IEC 27017** a **ISO/IEC 27018** pro cloud a ochranu PII), **ISO/IEC 20000-1** (ITSM), **ISO 22301** (BCMS) [`raw/O2-Czech-Republic-SOC-3-Report.pdf`].

---

## Analytické hodnocení (pozice na trhu, nabídka pro NIS2)

- **Telco výhoda (konektivita + AntiDDoS + masová B2B báze):** O2 těží z unikátní synergie s infrastrukturou **CETIN** (TIER III datová centra, peering NIX a Tier-1 tranzit). Schopnost provádět mitigaci DDoS útoků přímo na úrovni páteřních hraničních routerů (BGP) a nabízet síťovou ochranu *O2 Security* bez agentů dává O2 distribuční a infrastrukturní výhodu, kterou nezávislí systémoví integrátoři nemohou replikovat.
- **Vhodnost pro NIS2 (nižší vs. vyšší režim):**
  - Pro střední firmy (a subjekty v nižším režimu regulace) představuje modulární struktura (**O2 LM -> O2 SIEM -> O2 SEC** + O2 Cyber Academy) srozumitelnou cestu k splnění technických povinností (sběr a uchovávání logů, detekce událostí, školení) pod jednou fakturou s konektivitou a cloudem.
  - Ekonomický údaj z ceníku (240 000 Kč/měs., tj. ~2,88 mil. Kč/rok za nejnižší publikovanou modelaci plného O2 SEC) však ukazuje, že **plnohodnotný 24/7 enterprise SOC je pro menší regulované subjekty finančně velmi náročný** — to vysvětluje, proč velká část trhu v roce 2026 sahá po dílčích modulech (samotný Log Management, řízený NGFW/AntiDDoS nebo lehčí EDR/MDR balíčky).
- **Provozní realita SOC (L1 vs. L2/L3):** Fakt z auditu BDO, že v O2 SEC drží nepřetržitou 24/7 směnu pouze operátoři **L1**, zatímco **L2 a L3 fungují v režimu 8/5 + standby**, je důležitým analytickým zjištěním pro KIQ3 — ukazuje standardní optimalizaci nedostatkových seniorních lidských zdrojů na českém trhu.
- **Omezení vůči integrátorům:** O2 je silná v perimetrové, síťové, cloudové a dohledové vrstvě, ale méně přirozeně pokrývá hlubokou heterogenní systémovou integraci komplexních on-premise podnikových či průmyslových (OT) prostředí, kde mají náskok Aricoma, ANECT, Corpus Solutions či Soitron.
