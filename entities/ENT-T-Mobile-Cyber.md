# ENT-T-Mobile-Cyber — T-Mobile Czech Republic (T-Business / Deutsche Telekom)

**Kategorie hráče:** Telekomunikační operátor, poskytovatel cloudu (T-Cloud) a plnohodnotných MSSP / SOC služeb  
**Relevantní KIQ:** `KIQ3`, `KIQ4`  
**Datum aktualizace:** `2026-12-03`

---

## Ověřená fakta (se zdroji)

### Vlastnická struktura a finanční síla (2024–2025)
- **Vlastník:** **T-Mobile Czech Republic a.s.** (IČO: 64949681) je plně součástí mezinárodní telekomunikační skupiny **Deutsche Telekom AG** [Seznam Zprávy, `https://www.seznamzpravy.cz/clanek/ekonomika-firmy-t-mobile-loni-zvysil-cisty-zisk-o-tri-procenta-na-713-miliardy-korun-311399`].
- **Finanční výsledky (celá společnost):**
  - *Rok 2024:* Výnosy ze smluv se zákazníky vzrostly meziročně o 2,6 % na **33,18 mld. Kč**, konsolidovaný čistý zisk dosáhl **7,13 mld. Kč** (mateřské skupině vyplacena dividenda 6,72 mld. Kč) [Seznam Zprávy].
  - *Rok 2025:* Tuzemské tržby vzrostly o 2,5 % na **31,86 mld. Kč**, zisk před úroky a zdaněním (EBIT) vzrostl o 6,4 % na **13,54 mld. Kč**; operátor obsluhoval cca **6,64 mil. mobilních zákazníků** [ChannelTrends.cz, `https://www.channeltrends.cz/clanky/t-mobile-ma-za-sebou-pozitivni-rok-rostly-trzby-i-zisk/`].
  - Samostatné tržby čistě za divizi kybernetické bezpečnosti nejsou v otevřených zdrojích veřejně publikovány.

### SOC kapacity, technologie a bezpečnostní portfolio (T-Business)
- **Vlastní SOC (24/7):** T-Mobile Czech Republic provozuje v rámci divize **T-Business** vlastní bezpečnostní dohledové centrum **SOC v režimu 24/7** s garantovaným SLA a desítkami certifikovaných expertů (uváděné certifikace týmu: **CISSP, CISA, CISM, C|EH**), napojené na know-how a threat intelligence skupiny **Deutsche Telekom** [T-Business, `https://t-business.cz/cs/produkty/kyberneticka-bezpecnost/`]. Přesný počet zaměstnanců SOC není veřejně publikován.
- **Technologický stack SOC a MSSP:** Využití nástrojů **SIEM a SOAR** s vlastními detekčními pravidly, EDR platformy (uváděny **CrowdStrike Falcon**, **Microsoft Defender**), síťová DDoS ochrana a Web Application Firewall (WAF) [T-Mobile, `https://www.t-mobile.cz/podnikatele-firmy/kyberneticka-bezpecnost`].
- **Produktové balíčky pro SMB a enterprise:**
  - **Magenta Security Shield:** Modulární balíček pro střední a větší firmy zahrnující zabezpečení koncových zařízení, skenování zranitelností, ochranu e-mailu a bezpečný přístup k internetu [T-Mobile].
  - **Ofenzivní a auditní služby:** Penetrační testy (infrastruktury, webových a mobilních aplikací, HW, API), skenování zranitelností, analýzy zdrojového kódu a phishingové simulace [T-Business].
  - **NIS2 / ZoKB poradenství:** GAP analýzy, určování režimu regulace (nižší vs. vyšší režim), návrh a implementace procesů řízení rizik, nastavení hlášení incidentů a podpora bezpečnostních rolí typu CISO [T-Business].

### Cloudová bezpečnost, certifikace a eGovernment
- **Audit SOC 2 Type II pro T-Cloud:** Služby **T-Cloud VDC** a **T-Cloud Virtuální záloha** získaly nezávislou auditní zprávu **SOC 2 Type II** (audit provedla společnost **BDO Consulting**), potvrzující plnění standardů bezpečnosti, dostupnosti a soukromí [T-Press, `https://www.t-press.cz/tiskove-zpravy/-/releases/cloudove-sluzby-t-mobile-splnuji-nejvyssi-uroven-bezpecnosti--potvrzuje-to-audit-soc-2-type-ii/7612439`].
- **Veřejná správa (DIA):** Cloudové služby T-Mobile jsou registrovány v katalogu **Digitální a informační agentury (DIA)** pro využití ve veřejné správě ve **2. a 3. bezpečnostní úrovni**, v souladu s požadavky nového zákona o kybernetické bezpečnosti [T-Press].

---

## Analytické hodnocení (pozice na trhu, nabídka pro NIS2)

- **Pozice na trhu (přímý telco vyzyvatel O2):** T-Mobile (T-Business) tvoří spolu s O2 silný telco duopol v B2B kybernetické bezpečnosti. Oproti O2, které staví primárně na české infrastruktuře skupiny PPF/CETIN, využívá T-Mobile **nadnárodní zázemí Deutsche Telekom** (sdílený threat intelligence, mezinárodní standardy a produktová řada *Magenta Security*), což je silný argument zejména pro dceřiné firmy německých a mezinárodních korporací působících v ČR (automotive, strojírenství, logistika).
- **Produktizace pro střední firmy (SMB / mid-market pod NIS2):** Modulární nabídka **Magenta Security Shield** cílí přesně na „novou vlnu“ tisíců středních podniků, které nově spadly pod režim NIS2/ZoKB a nemohou si dovolit ani vlastní bezpečnostní tým, ani drahý zakázkový enterprise SOC. T-Mobile se tímto profiluje jako jednododavatelský MSSP (konektivita + cloud + endpoint/e-mail + dohled + NIS2 audit).
- **Konkurenceschopnost ve veřejné správě:** Registrace T-Cloudu u DIA pro 2. a 3. bezpečnostní úroveň spolu s nezávislým auditem **SOC 2 Type II** (od BDO) vyrovnává dřívější výhodu O2 v eGovernment cloudu a otevírá T-Mobilu prostor v zakázkách samospráv a státních organizací regulovaných novým zákonem.
- **Rizika a omezení:** Podobně jako u O2 zůstává v otevřených zdrojích netransparentní skutečná personální kapacita českého SOC a podíl kyberbezpečnosti na celkových tržbách. V oblasti komplexní on-premise integrace nestandardních průmyslových (OT/ICS) sítí zůstává těžiště spíše u specializovaných integrátorů (Aricoma, Soitron, Corpus Solutions, ANECT).
