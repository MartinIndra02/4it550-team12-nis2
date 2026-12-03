# KIQ3 — Struktura nabídky na českém trhu bezpečnostních služeb a klíčoví hráči

**Otázka:** Jak vypadá struktura nabídky na českém trhu bezpečnostních služeb a kdo jsou klíčoví dodavatelé/hráči na trhu?

**Odpovědný člen:** Martin Indra (`indm01@vse.cz`)  
**Stav zpracování:** Zpracováno a ověřeno z primárních zdrojů (datum verifikace: `2026-12-03`)

---

## Executive Summary (BLUF — hlavní závěry)

1. **Regulatorní šok vytvořil masivní, ale strukturálně nerovnoměrný trh:** Nabytím účinnosti nového zákona o kybernetické bezpečnosti (**zákon č. 264/2025 Sb.**, od **1. 11. 2025**) narostl počet regulovaných subjektů z historických stovek na **přes 6 000 organizací** (včetně 205 ORP). Poptávka se tak skokově rozšířila do soukromého mid-marketu a samospráv (205 ORP), které na trhu narážejí na ostrý nesoulad mezi cenou zakázkových služeb a vlastními rozpočty.
2. **Pětivrstvá nabídka s jasnou dělbou rolí (nikdo nepokryje NIS2 „od A do Z“ sám pro všechny segmenty):** Český trh se dělí na (1) Big 4 a špičkové advokátní kanceláře (GRC/právo/audit pro enterprise a holdingy), (2) specializované GRC a public-sector hráče v čele s **GORDIC**, (3) telco operátory **O2** a **T-Mobile** (síťová ochrana, SOC 2/3 cloud, SMB balíčky), (4) systémové integrátory a komerční MSSP/SOC (**Aricoma**, **ANECT**, **Corpus Solutions**, **Soitron**, **ALEF**, **Alintrust**), (5) technologické výrobce — kde má ČR **světově konkurenceschopný brněnský/český klastr ve specializovaných nikách** (DNS: **Whalebone**, NDR: **Progress Flowmon**, **GREYCORTEX**, DLP: **Safetica**, SIEM: **TeskaLabs**, endpoint/MDR: **ESET**), ale zůstává **strukturálně závislá na globálních vendorech** v jádrové infrastruktuře (NGFW, podnikový SIEM/SOAR, IAM: Microsoft, Fortinet, Palo Alto, Cisco, CrowdStrike).
3. **Bifurkace konsolidace trhu (2023–2026):** Na jedné straně roste kapitálově silný národní integrátor **Aricoma (KKCG)** (absorpce AUTOCONT a AEC, další akvizice 2024–2026, tržby >12 mld. Kč) a čistí specialisté bez dluhové zátěže (**Corpus Solutions** rekordních >528 mil. Kč v 2025; **ESET ČR** >836 mil. Kč v 2025, +33 % YoY). Na druhé straně selhal dluhově financovaný konsolidační model IT větve skupiny **Thein** — kyberbezpečnostní divize *Thein Security* musela být k 1. 2. 2026 stabilizována a přejmenována na **Alintrust** pod fondem J&T.
4. **Tvrdé kapacitní a cenové úzké hrdlo v 24/7 SOC:** **59 %** českých organizací řeší nedostatek vlastních odborníků outsourcingem (NÚKIB 2026), přičemž v EU chybí 299 tis. specialistů (ENISA 2026). Primární data však dokazují napjaté kapacity i u samotných dodavatelů: jádro **Aricoma ACDC** má 21 specialistů (8 L1 / 8 L2 / 5 L3) a audit BDO u **O2 SEC** dokládá režim 24/7 pouze na L1 (L2/L3 v režimu 8/5 + standby). Ceník O2 SEC od **240 000 Kč/měs.** (~2,88 mil. Kč/rok) činí zakázkový enterprise SOC pro většinu firem v nižším režimu nedostupným — trh se proto nutně posouvá k produktizovaným **MDR/XDR službám** (ESET MDR, Aricoma MDR, T-Mobile Magenta Security Shield) a GRC nástrojům (GORDIC CSA).

---

## Ověřená fakta (se zdroji)

### 1. Makroekonomický rámec poptávky a nákladů v ČR
- **Legislativní stav (k prosinci 2026):** Zákon č. 264/2025 Sb., o kybernetické bezpečnosti nabyl účinnosti **1. 11. 2025** (prováděcí vyhlášky č. 334/2025 Sb. a 408–410/2025 Sb., Portál NÚKIB). Prvotní 60denní lhůta k ohlášení skončila 31. 12. 2025; dvě nařízení vlády k prověřování dodavatelského řetězce zůstávala dle NÚKIB v září 2026 v meziresortním připomínkovém řízení → [SRC-NUKIB-Zprava-KB-CR.md](../sources/SRC-NUKIB-Zprava-KB-CR.md), `raw/NUKIB-Zprava-o-stavu-KB-CR-2025.pdf`.
- **Velikost regulované báze:** NÚKIB předpokládá **přes 6 000 povinných subjektů** (včetně **205 ORP**) → [SRC-RIA-nZKB-Dopady.md](../sources/SRC-RIA-nZKB-Dopady.md), [SRC-NUKIB-Zprava-KB-CR.md](../sources/SRC-NUKIB-Zprava-KB-CR.md).
- **Rozpočty a náklady implementace:**
  - V RIA k nZKB NÚKIB odmítl vyčíslit jedno agregátní číslo pro soukromý sektor kvůli rozptylu; uvádí historický benchmark **6,0–11,5 mil. Kč/subjekt** a makroekonomickou škodu výpadku strategických služeb **1,42–4,62 mld. Kč/den** (7,1–23,1 mld. Kč za 5 dní) → `raw/PSP-Tisk759-RIA-nZKB-2024.pdf`.
  - Podle empirických rozhovorů s českými dodavateli (Bartůňková, 2025) se reálné náklady implementace NIS2 pohybují od **50 tis. Kč do desítek mil. Kč** (minimum pro „papírový“ soulad cca **800 tis. Kč**), při délce projektu **3–12 měsíců** → [SRC-VSKP-NIS2-Trh-CR.md](../sources/SRC-VSKP-NIS2-Trh-CR.md), `raw/VSKP-96381-Bartunkova-2025-NIS2-trh-CR.pdf`.
  - V ČR hlásilo **51 %** organizací růst rozpočtu na KB za rok 2025, ale **46 %** jej stále hodnotilo jako nedostatečný (NÚKIB, 2026). Podle komentáře PwC ČR plánuje navýšit cyber investice jen **42 %** českých firem (vs. **60 %** globálně) → [SRC-PwC-Cyber-CZ.md](../sources/SRC-PwC-Cyber-CZ.md).
  - V EU tvoří výdaje na KB **9 % IT rozpočtu** (medián 1,5 mil. EUR u převážně velkých firem), pro **70 %** organizací je compliance hlavním investičním driverem a deficit odborníků dosáhl **299 000 specialistů** (2024, +9 % YoY) → [SRC-ENISA-Cybersecurity-Market.md](../sources/SRC-ENISA-Cybersecurity-Market.md), `raw/ENISA-NIS-Investments-2025-Main-Report.pdf`.
- **Outsourcing jako primární reakce na deficit rolí:** V ČR řeší nedostatek odborníků **outsourcingem 59 % organizací** (nejčastější strategie; 2024: 55 %, 2023: 74 %). Pět nejdeficitnějších rolí v ČR: (1) architekti KB, (2) bezpečnostní dohled SIEM, (3) správci sítí, (4) správci serverů, (5) auditoři KB → [SRC-NUKIB-Zprava-KB-CR.md](../sources/SRC-NUKIB-Zprava-KB-CR.md).

### 2. Segmentace nabídky na českém trhu KB
V souladu s oborovou taxonomií (Bartůňková, 2025, str. 49–50) a empirickou mapou dodavatelů v `entities/` tvoří český trh **5 funkčních vrstev** zastřešených institucionálním pilířem:

| Vrstva / Segment | Hlavní předmět nabídky pro NIS2 (nZKB) | Klíčoví ověření hráči v ČR | Profil v `entities/` |
|---|---|---|---|
| **1. Big 4 a právní/GRC elita** | GAP analýzy, právní výklad působnosti v holdingech, odpovědnost statutárů, ISMS, audity, dodavatelské smlouvy, přeshraniční NIS2+DORA | **PwC ČR, Deloitte ČR, EY ČR, KPMG ČR**; advokátní kanceláře **HAVEL & PARTNERS, ROWAN LEGAL**; mid-market **BDO, Grant Thornton** | [ENT-Big4-GRC-CR.md](../entities/ENT-Big4-GRC-CR.md), [ENT-Gordic-GRC-Public.md](../entities/ENT-Gordic-GRC-Public.md) |
| **2. Public-sector & produktizované GRC** | Webové GRC nástroje pro evidenci aktiv, analýzu rizik a dokumentaci pro samosprávy, obce (ORP) a státní instituce | **GORDIC** (nástroj CSA / CSA 2.0 navázaný na GINIS; 3letý průměr tržeb 769 mil. Kč, 217 zam.) | [ENT-Gordic-GRC-Public.md](../entities/ENT-Gordic-GRC-Public.md) |
| **3. Telco operátoři (síť + SOC + cloud)** | Síťová AntiDDoS ochrana, SOC 2/3 certifikovaný cloud, komerční SOC, produktizované SMB balíčky | **O2 Czech Republic** (O2 SEC, tržby 39,66 mld. Kč), **T-Mobile ČR** (T-Cloud v katalogu DIA, Magenta Security Shield, tržby 31,86 mld. Kč) | [ENT-O2-CyberSecurity.md](../entities/ENT-O2-CyberSecurity.md), [ENT-T-Mobile-Cyber.md](../entities/ENT-T-Mobile-Cyber.md) |
| **4. Systémoví integrátoři & komerční MSSP/SOC** | Návrh/implementace SIEM/SOAR, NGFW, IAM, OT/ICS bezpečnosti, 24/7 SOC/MDR dohled, CSIRT incident response | **Aricoma** (KKCG, >12 mld. Kč, ACDC), **ANECT** (SOC ANECT), **Corpus Solutions** (>528 mil. Kč), **Soitron** (void SOC, SK matka 63,1 mil. EUR), **ALEF NULA** (~2 mld. Kč), **ComSource**, **Alintrust** (ex-Thein Security, J&T) | [ENT-Aricoma.md](../entities/ENT-Aricoma.md), [ENT-Integratori-MSSP-CR.md](../entities/ENT-Integratori-MSSP-CR.md) |
| **5. Technologičtí dodavatelé (CZ klastr vs. globální)** | Produktové vrstvy: Endpoint/XDR/MDR, NDR (síťová detekce), DNS security, DLP, SIEM; globální NGFW/SIEM/IAM přes VAD kanál | **Regionální/CZ:** **ESET ČR** (>836 mil. Kč), **Whalebone** (DNS4EU, Series B 13,35 mil. EUR), **Progress Flowmon**, **GREYCORTEX**, **Safetica** (~400 mil. Kč), **TeskaLabs** (LogMan.io), **ThreatMark**. **Globální:** Microsoft, Fortinet, Palo Alto, Cisco, CrowdStrike (přes Exclusive Networks, ALEF, Arrow ECS, DNS a.s.) | [ENT-ESET-CR.md](../entities/ENT-ESET-CR.md), [ENT-CZ-Tech-Vendori.md](../entities/ENT-CZ-Tech-Vendori.md) |
| **Institucionální pilíř (tvorba standardů)** | Regulace, dohled, národní CSIRT, bezplatné metodiky a předtržní podpora (EDIH) | **NÚKIB / GovCERT.CZ** (vyšší režim; 385 zam., výdaje 691 mil. Kč), **CSIRT.CZ / CZ.NIC** (nižší režim), **CyberSecurity Hub (Brno)** | [ENT-NUKIB-CSIRT-CSH.md](../entities/ENT-NUKIB-CSIRT-CSH.md) |

### 3. Srovnávací matice vybraných klíčových hráčů (ověřená data k 2025/2026)

| Hráč | Segment | Ověřená velikost / tržby (rok) | Klíčová NIS2 kompetence / diferenciátor | Ověřený primární zdroj |
|---|---|---|---|---|
| **Aricoma (KKCG)** | Integrátor / MSSP | Skupina >12 mld. Kč, ~2 300 zam. | Absorpce AUTOCONT + AEC; ACDC (8 L1 / 8 L2 / 5 L3-CSIRT), akreditace Trusted Introducer, MDR nad Cynet360 | `raw/Aricoma-Cyber-Defense-Center-PL.pdf`, Lupa.cz, KKCG |
| **O2 Czech Republic** | Telco / MSSP | Celkem 39,66 mld. Kč (2025), 100 % PPF | O2 SEC (ceník 240 tis.–1,52 mil. Kč/měs.), BDO SOC 3 audit (Unqualified, 2025), L1 24/7 + L2/L3 8/5 standby, CETIN Tier III DC | `raw/O2-Cenik-Security-Expert-Center.pdf`, `raw/O2-Czech-Republic-SOC-3-Report.pdf` |
| **T-Mobile ČR** | Telco / MSSP | Tuzemské tržby 31,86 mld. Kč (2025) | SOC 2 Type II audit (BDO, 2025), T-Cloud v katalogu DIA (2.–3. úroveň), Magenta Security Shield pro SMB | T-Press, ChannelTrends |
| **Corpus Solutions** | Nezávislý MSSP/integrátor | >528 mil. Kč (2025; 305 mil. Kč služby) | Rekordní organický růst čistého českého specialisty na síťovou/enterprise KB bez dluhové konsolidace | Výroční zpráva 2025 (`corpus.cz`) |
| **ESET software (ČR)** | Regionální vendor / MDR | >836 mil. Kč v ČR (2025; +33 % vs. 626 mil. v 2024) | Dominantní endpoint v ČR; akcelerace SMB (+40 %) a Enterprise (~+50 %) díky přechodu na XDR a 24/7 **ESET MDR** | Kurzy.cz / TZ ESET 2026, `raw/ESET-Threat-Report-H1-2026.pdf` |
| **GORDIC** | Public GRC | 769 mil. Kč (3letý průměr, Forbes 2026), 217 zam. | Dominantní báze GINIS ve veřejné správě; produktizované GRC **CSA / CSA 2.0** pro úřady a 205 ORP | Forbes 2026, `gordic.cz` |
| **PwC / Deloitte / EY / KPMG ČR** | Big 4 GRC / Audit | PwC ČR ~3,5 mld. Kč celkem (všichni >1 000 zam.; cyber tržby neveřejné) | Integrované GRC + vlastní AK + mezinárodní EU/DORA koordinace (např. 60+ NIS2 specialistů KPMG EU); projekty 9–12 měs. | `raw/deloitte-cz-nis2-cybersecurity-act.pdf`, `raw/kpmg-cacio-nis2.pdf`, `raw/ey-nis2-cybersecurity.pdf` |
| **Whalebone** | CZ Tech Vendor (DNS) | Series B **13,35 mil. EUR** (2025) | Lídr unijního konsorcia **DNS4EU** (spuštěno 9. 6. 2025), produkty *DNS4GOV*, *Peacemaker* (ISP), *Immunity* | DNS4EU, Vestbee |
| **Safetica / Flowmon / GREYCORTEX / TeskaLabs** | CZ Tech Klastr (DLP/NDR/SIEM) | Safetica ~400 mil. Kč (2024, +25 % YoY) + 4 mil. USD inv. | Špičková lokální detekce a ochrana dat (Flowmon nasazen přímo v NÚKIBu; GREYCORTEX v OT/ICS; TeskaLabs LogMan.io bez US cloud lock-inu) | Safetica TZ, Progress case study, weby vendorů |

---

## Analytické hodnocení (interpretace)

### 1. Koncentrace trhu a rozdílná dynamika konsolidace
Český trh kybernetické bezpečnosti není monopolizovaný, ale vykazuje **asymetrickou oligopolizaci v horních vrstvách** a **vysokou fragmentaci v mid-marketu**:
- **Horní vrstva (enterprise & kritická infrastruktura):** Vysoké bariéry vstupu (akreditace Trusted Introducer, BDO SOC 2/3 audity, Tier III datacentra, bezpečnostní prověrky, schopnost řídit mnohamilionové projekty pro holdingy) koncentrují zakázky u úzké skupiny hráčů — **Big 4** v GRC/auditu, **Aricoma / O2 / T-Mobile / ANECT / Soitron / Corpus Solutions** v integraci a SOC.
- **Korekce dluhových akvizic:** Kontrast mezi úspěšnou integrací **Aricoma (KKCG)** a nucenou restrukturalizací **Thein Security → Alintrust (J&T)** ukazuje, že samotné „skupování“ IT firem na vlně NIS2 nestačí — klíčová je provozní integrace a udržení seniorních technických týmů, jinak dochází k odlivu lidí a ztrátě důvěry korporátních klientů.
- **Veřejná správa jako specifický „uzavřený“ sub-trh:** Díky dominanci systému GINIS má **GORDIC** unikátní distribuční výhodu u obcí a úřadů (ORP), kde klasické poradenské firmy narážejí na rozpočtové limity a nízké platy interních IT (92 % organizací veřejného sektoru hlásí finanční bariéru náboru dle NÚKIB).

### 2. Propast mezi „papírovou compliance“ a technickou obranou (hlavní strukturní riziko trhu)
Analýza nabídky odhaluje zásadní strukturální dělení:
- **GRC/právní vrstva (Big 4, advokátní kanceláře, GORDIC CSA)** efektivně řeší samoidentifikaci, GAP analýzy, bezpečnostní politiky a smluvní řízení dodavatelů, ale **nedodává nepřetržitou detekci a reakci na incidenty**.
- **Technická/SOC vrstva (telco, MSSP, integrátoři)** naopak vyžaduje drahé licence globálních technologií a vzácné analytiky. Klienti v nižším režimu proto čelí riziku tzv. *paper compliance* (utratí ~800 tis. Kč za dokumentaci, ale zůstanou bez skutečné detekce a reakce).

### 3. Kapacitní úzká hrdla a cenový tlak po spuštění povinností (2025–2026)
Kombinace tří empirických faktů vysvětluje současný přerod obchodních modelů (přemostění do **KIQ4**):
1. **Strukturální nedostatek seniorů:** 76 % organizací v EU má problém s náborem (ENISA 2026) a 59 % českých organizací outsourcuje (NÚKIB 2026). Současně i největší české SOC mají omezené lidské jádro (Aricoma ACDC: 21 specialistů; O2 SEC: 24/7 jen na L1, L2/L3 v režimu 8/5 + standby).
2. **Cenová bariéra klasického SOC:** Oficiální ceník O2 SEC (od 240 tis. Kč/měs. = ~2,88 mil. Kč/rok) potvrzuje, že individuální enterprise SOC je ekonomicky únosný jen pro horní zlomek z 6 000+ povinných subjektů.
3. **Vítězství produktizace a MDR:** Právě tento cenový a kapacitní tlak vysvětluje skokový růst **ESET ČR** (+33 % YoY na >836 mil. Kč v 2025 tažený XDR a 24/7 MDR), nástup balíčků typu **Aricoma MDR** či **T-Mobile Magenta Security Shield** a silnou pozici automatizovaných lokálních technologií (**Whalebone**, **Flowmon**, **GREYCORTEX**, **Safetica**). Trh se tak v letech 2025–2026 přelévá od individuálních „man-day“ projektů ke škálovatelným řízeným službám (což přímo otevírá **KIQ4**).

---

## Vazba na zdroje v repozitáři
- **Primární PDF v `raw/` (15 ověřených dokumentů):** `VSKP-96381-Bartunkova-2025-NIS2-trh-CR.pdf`, `ENISA-NIS-Investments-2025-Main-Report.pdf`, `NUKIB-Zprava-o-stavu-KB-CR-2025.pdf`, `NUKIB-Zprava-o-cinnosti-2025.pdf`, `NUKIB-Manual-Nizsi-Rezim-v1-1-2026.pdf`, `PSP-Tisk759-RIA-nZKB-2024.pdf`, `Aricoma-Cyber-Defense-Center-PL.pdf`, `O2-Cenik-Security-Expert-Center.pdf`, `O2-Czech-Republic-SOC-3-Report.pdf`, `ESET-Threat-Report-H1-2026.pdf`, `pwc-global-digital-trust-insights-2025.pdf`, `deloitte-cz-nis2-cybersecurity-act.pdf`, `deloitte-global-future-of-cyber-2023.pdf`, `ey-nis2-cybersecurity.pdf`, `kpmg-cacio-nis2.pdf`.
- **Karty zdrojů v `sources/`:** [SRC-VSKP-NIS2-Trh-CR.md](../sources/SRC-VSKP-NIS2-Trh-CR.md), [SRC-ENISA-Cybersecurity-Market.md](../sources/SRC-ENISA-Cybersecurity-Market.md), [SRC-NUKIB-Zprava-KB-CR.md](../sources/SRC-NUKIB-Zprava-KB-CR.md), [SRC-RIA-nZKB-Dopady.md](../sources/SRC-RIA-nZKB-Dopady.md), [SRC-PwC-Cyber-CZ.md](../sources/SRC-PwC-Cyber-CZ.md), [SRC-Deloitte-Cyber-CZ.md](../sources/SRC-Deloitte-Cyber-CZ.md), [SRC-MSSP-SOC-Trh-CR.md](../sources/SRC-MSSP-SOC-Trh-CR.md), [SRC-CZ-Tech-Vendors-Ekosystem.md](../sources/SRC-CZ-Tech-Vendors-Ekosystem.md).
- **Profily hráčů v `entities/`:** [ENT-Big4-GRC-CR.md](../entities/ENT-Big4-GRC-CR.md), [ENT-Gordic-GRC-Public.md](../entities/ENT-Gordic-GRC-Public.md), [ENT-Aricoma.md](../entities/ENT-Aricoma.md), [ENT-O2-CyberSecurity.md](../entities/ENT-O2-CyberSecurity.md), [ENT-T-Mobile-Cyber.md](../entities/ENT-T-Mobile-Cyber.md), [ENT-Integratori-MSSP-CR.md](../entities/ENT-Integratori-MSSP-CR.md), [ENT-ESET-CR.md](../entities/ENT-ESET-CR.md), [ENT-CZ-Tech-Vendori.md](../entities/ENT-CZ-Tech-Vendori.md), [ENT-NUKIB-CSIRT-CSH.md](../entities/ENT-NUKIB-CSIRT-CSH.md).
