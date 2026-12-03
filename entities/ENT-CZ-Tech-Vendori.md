# Profil segmentu: Český produktový klastr (Brno / Praha) a globální technologičtí dodavatelé v ČR

- **Kategorie:** Technologičtí dodavatelé kybernetické bezpečnosti (lokální výrobci + globální vendori v českém distribučním kanálu)
- **Geografická těžiště v ČR:** Brno (NDR, DNS security, DLP, anti-fraud) a Praha (SIEM/log management, obchodní a distribuční centrály)
- **Relevantní KIQ:** `KIQ3`, `KIQ4`
- **Zdroje:** `sources/SRC-CZ-Tech-Vendors-Ekosystem.md`

---

## Ověřená fakta (se zdroji)

### 1. Český produktový ekosystém (Brno a Praha)

1. **Whalebone (Brno — DNS Security / Protective DNS):**
   - **Produkty a NIS2:** Specializuje se na ochranu na úrovni DNS pro telekomunikační operátory (*Whalebone Peacemaker* — lokální rekurzivní DNS resolver pro ISP), podniky (*Whalebone Immunity*) a veřejný sektor / kritickou infrastrukturu (*DNS4GOV*).
   - **Projekt EU DNS4EU:** Konsorcium 13 partnerů vedené Whalebone oficiálně spustilo veřejnou evropskou DNS službu **DNS4EU dne 9. června 2025** jako GDPR-kompatibilní evropskou alternativu k mimoevropským resolverům; služba aktivně blokuje desítky milionů hrozeb denně *(zdroj: [joindns4.eu](https://joindns4.eu/learn/dns4eu-momentum-whalebone-dns4gov-for-critical-infrastructure))*.
   - **Velikost a financování:** Na začátku roku **2025** získal Whalebone investici **Series B ve výši 13,35 mil. EUR** (cca 334,5 mil. Kč, lead investor Unbound) *(zdroj: [Vestbee](https://www.vestbee.com/insights/articles/whalebone-secures-13-35-m))*. K roku 2026 spolupracuje s téměř 100 mobilními operátory a chrání síťový dosah přes 1,6 mld. uživatelů globálně *(zdroj: Whalebone)*.

2. **Flowmon — Progress Software (Brno — NDR / Síťová viditelnost):**
   - **Původ a vlastnictví:** Univerzitní spin-off z brněnského prostředí (VUT, MUNI, CESNET). V listopadu 2020 koupen americkou společností Kemp Technologies, v **listopadu 2021** převzat v rámci akvizice Kempu americkou korporací **Progress Software**.
   - **R&D v Brně a reference:** V Brně nadále funguje klíčové R&D centrum s více než **100 specialisty** *(zdroj: Lupa.cz / Progress)*. Flowmon NDR využívá přímo **NÚKIB** pro dohled a detekci anomálií v národní infrastruktuře *(zdroj: [Progress Case Study NÚKIB](https://www.progress.com/cs/nasi-zakaznici/nukib))*.
   - **NIS2 relevance:** Pasivní analýza síťových toků (NetFlow/IPFIX) a AI detekce anomálií, laterálního pohybu a C2 komunikace bez nutnosti agentů na koncových zařízeních; dodává forenzní důkazní stopu pro hlášení incidentů dle nZKB.

3. **GREYCORTEX (Brno — NDR pro IT a OT/SCADA):**
   - **Produkt:** Platforma **Mendel** využívající strojové učení pro monitoring síťového provozu a detekci hrozeb nejen v podnikových IT sítích, ale i v průmyslových **OT/SCADA** sítích *(zdroj: [greycortex.com/mendel](https://www.greycortex.com/mendel))*.
   - **Zázemí a distribuce:** Součást portfolia investiční divize **Y Soft Ventures** (Brno); na českém trhu úzce spolupracuje s velkými systémovými integrátory (např. skupina ICZ) a působí i mezinárodně (včetně pobočky v Japonsku).

4. **Safetica (Brno / Praha / USA — DLP a ochrana před vnitřními hrozbami):**
   - **Produkt:** Softwarová platforma pro prevenci úniku dat (DLP – Data Loss Prevention) a řízení rizik vnitřních hrozeb (insider threat) s využitím AI.
   - **Tržby a investice:** Za rok **2024** dosáhly tržby přibližně **400 mil. Kč** (+25 % meziročně). Na začátku roku **2025** získala investici **4 mil. USD** (cca 90–100 mil. Kč, v čele s fondem Impulse Capital) na expanzi v Severní Americe a AI inovace; vývojová základna zůstává v ČR *(zdroj: [Safetica tisková zpráva](https://safetica.com/cs/zdroje/tiskove/safetica-zajistuje-investici-4musd-pro-urychleni-expanze-v-usa-a-inovaci-v-ai), E15)*.

5. **TeskaLabs (Praha — LogMan.io SIEM a Log Management):**
   - **Identifikace:** V ČR působí jako *TESKALABS LTD, odštěpný závod* (IČO `07957157`, Praha 10) s vazbou na *LogMan.io Cybersecurity s.r.o.* (IČO `17342694`) *(zdroj: ARES / Kurzy.cz)*.
   - **Produkt a zákazníci:** Vysoce výkonná platforma **LogMan.io** (sběr logů a SIEM plně vyvinutý v EU bez závislosti na mimoevropských cloudech). Mezi veřejně dohledatelné reference v ČR patří nemocnice (např. IKEM) a pražské městské části (včetně projektů z NPO) *(zdroj: [TeskaLabs](https://www.teskalabs.com/cs/company/), Hlídač státu)*.

6. **ThreatMark (Brno — Anti-fraud a behaviorální biometrie):**
   - **Zaměření:** Detekce finančních podvodů a ochrana digitální identity pro banky a fintech (behaviorální biometrie, AI).
   - **Ekonomický profil:** Odhadovaný roční obrat přesahuje **100 mil. Kč**; po restrukturalizaci dosáhla firma na konci roku **2024** provozního bodu zvratu (*break-even*) a v roce 2025 čerpala další růstové financování *(zdroj: [CzechCrunch](https://cc.cz/sazka-na-reditele-z-usa-nevysla-threatmark-propustil-tretinu-lidi-ozdraveni-trvalo-dva-roky/))*.

### 2. Globální technologičtí dodavatelé dominantní na českém trhu (kontext)

- **Klíčové značky na trhu ČR:**
  - **Microsoft (Defender XDR, Microsoft Sentinel, Entra ID):** dominantní v organizacích využívajících Microsoft 365 / Azure (přirozená volba pro SIEM/EDR v cloud-first a hybridních firmách).
  - **Perimetrová a síťová bezpečnost (NGFW / SASE):** **Fortinet**, **Palo Alto Networks**, **Cisco** (Cisco Security).
  - **Enterprise EDR/XDR a SIEM:** **CrowdStrike** (Falcon), **SentinelOne**, **Splunk** (nyní součást Cisco).
- **Distribuční a integrační model v ČR:** Globální dodavatelé v ČR jen výjimečně prodávají napřímo koncovým zákazníkům (vyjma top enterprise účtů). Trh obsluhují přes dvoustupňový kanál **Value-Added Distributorů (VAD)** a lokálních systémových integrátorů / MSSP:
  - **Exclusive Networks** (silné portfolio pro Palo Alto Networks, CrowdStrike, Fortinet a další bezpečnostní vendory),
  - **ALEF Group** (tradiční klíčový VAD pro Cisco včetně Cisco Security, autorizovaná školení ALEF Training),
  - **Arrow ECS** (široké enterprise, cloudové a bezpečnostní portfolio, Microsoft CSP, demo laboratoře),
  - **DNS a.s.** (český VAD pro infrastrukturu, bezpečnost a Microsoft/cloudové licence),
  - **Clico** (regionální specializovaný bezpečnostní distributor, např. Palo Alto Networks).

---

## Analytické hodnocení (pozice na trhu, nabídka pro NIS2)

- **Asymetrická struktura technologické vrstvy v ČR:**
  1. **Světová špička v úzkých nikách (brněnský klastr):** Česká republika (a zejména Brno díky vazbě na MUNI, VUT a CESNET) vygenerovala globálně konkurenceschopné technologické lídry v segmentech **NDR** (Flowmon, GREYCORTEX), **DNS security** (Whalebone / DNS4EU), **DLP** (Safetica) a **bankovního anti-fraudu** (ThreatMark). Tyto produkty mají pro povinné subjekty podle nZKB/NIS2 vysokou přidanou hodnotu díky lokální podpoře, znalosti české legislativy a souladu s evropskou digitální suverenitou.
  2. **Strukturální závislost na globálních vendorech v jádrových vrstvách:** Naopak v klíčových a rozpočtově nejnáročnějších vrstvách architektury NIS2 — **perimetrové firewally (NGFW)**, **podnikové SIEM/SOAR platformy** a **enterprise EDR/IAM** — zůstává český trh silně závislý na amerických a globálních korporacích (Microsoft, Fortinet, Palo Alto Networks, Cisco, CrowdStrike, Splunk). Lokální alternativy v SIEM (TeskaLabs LogMan.io) pokrývají spíše specifický segment veřejného sektoru a organizací s důrazem na EU suverenitu.
- **Dopad na hodnotový řetězec KIQ3:** Pro většinu českých firem a institucí regulovaných zákonem č. 264/2025 Sb. nepředstavují lokální technologičtí dodavatelé „jediné kompletní řešení NIS2“, ale **vysoce specializované stavební bloky** (např. Flowmon/GREYCORTEX pro detekci v OT/IT sítích, Whalebone pro DNS ochranu, Safetica pro ochranu dat), které do výsledné architektury integrují lokální integrátoři a MSSP společně s globálními technologiemi dodávanými přes VAD distributory (ALEF, Exclusive Networks, Arrow, DNS a.s.).
- **Riziko pro český trh:** Úspěšné české technologické firmy často směřují k zahraniční akvizici (Flowmon → Kemp → Progress) nebo relokaci obchodního sídla kvůli globální expanzi (Safetica v USA, globální telco fokus Whalebone), což sice potvrzuje technologickou kvalitu, ale snižuje jejich obchodní zaměření čistě na menší český SMB trh.
