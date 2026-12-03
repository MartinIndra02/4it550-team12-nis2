# Profil institucionálního pilíře: NÚKIB, CSIRT.CZ (CZ.NIC) a CyberSecurity Hub (CSH)

- **Kategorie:** Regulátor, národní a vládní CERT/CSIRT týmy, akademicko-inovační ekosystém
- **Sídla:** Brno (NÚKIB, CyberSecurity Hub), Praha (CZ.NIC / CSIRT.CZ, pražské pracoviště NÚKIB)
- **Relevantní KIQ:** `KIQ1`, `KIQ3`, `KIQ4`
- **Zdroje:** `sources/SRC-CZ-Tech-Vendors-Ekosystem.md`, `raw/NUKIB-Manual-Nizsi-Rezim-v1-1-2026.pdf`

---

## Ověřená fakta (se zdroji)

### 1. NÚKIB (Národní úřad pro kybernetickou a informační bezpečnost)
- **Role a legislativní rámec:** Ústřední správní úřad pro kybernetickou bezpečnost v ČR se sídlem v Brně. Garantuje přípravu a výkon **zákona č. 264/2025 Sb. o kybernetické bezpečnosti (nZKB)** účinného od **1. listopadu 2025** (transpozice směrnice NIS2) a souvisejících prováděcích vyhlášek (např. vyhláška č. 410/2025 Sb. pro režim nižších povinností).
- **Dohled a řešení incidentů:** Provozuje vládní tým **GovCERT.CZ**, který řeší incidenty a koordinuje bezpečnost u poskytovatelů regulovaných služeb v **režimu vyšších povinností**. Jednotným komunikačním kanálem pro samoidentifikaci, registraci regulovaných služeb i hlášení incidentů obou režimů je **Portál NÚKIB** (`portal.nukib.gov.cz`).
- **Podpůrné materiály a metodiky (2025–2026):** NÚKIB systematicky vydává veřejné metodiky a vzory snižující náklady trhu na pochopení regulace, mimo jiné:
  - *Manuál pro poskytovatele regulovaných služeb v režimu nižších povinností v1.1* (červen 2026, viz `raw/NUKIB-Manual-Nizsi-Rezim-v1-1-2026.pdf`),
  - *Průvodce zařazením do bezpečnostní úrovně* (červenec 2026) a *Průvodce požadavky bezpečnostní úrovně vysoká* (duben 2026),
  - *Průvodce řízením aktiv a rizik* (podzim 2026),
  - *Zpráva o stavu kybernetické bezpečnosti ČR za rok 2025* (vydána v září 2026; eviduje **203 incidentů** za rok 2025 při rostoucí sofistikovanosti útoků) *(zdroj: [NÚKIB](https://nukib.gov.cz/cs/infoservis/aktuality/2453-nukib-vydal-zpravu-o-stavu-kyberneticke-bezpecnosti-cr-za-rok-2025-incidentu-ubylo-sofistikovanost-utocniku-roste/))*.

### 2. CSIRT.CZ a sdružení CZ.NIC
- **Provozovatel:** Zájmové sdružení právnických osob **CZ.NIC** (správce národní domény `.cz`), které na základě veřejnoprávní smlouvy se státem pokračuje v provozování národního týmu **CSIRT.CZ** i za účinnosti zákona č. 264/2025 Sb. *(zdroj: [CSIRT.CZ](https://csirt.cz/cs/o-nas/novinky/cz-nic-bude-nadale-provozovat-narodni-csirt/))*.
- **Dělba práce pod nZKB:** Zatímco GovCERT.CZ (NÚKIB) řeší subjekty v režimu vyšších povinností, národní **CSIRT.CZ** zajišťuje koordinaci a řešení incidentů pro poskytovatele regulovaných služeb v **režimu nižších povinností** a nadále plní roli kontaktního místa pro širší veřejnost a neregulované subjekty. Povinné hlášení incidentů regulovaných subjektů však přešlo výhradně na Portál NÚKIB.

### 3. CyberSecurity Hub (CSH, Brno)
- **Založení a struktura:** **CyberSecurity Hub, z. ú.** se sídlem v Brně byl založen v roce **2020** třemi předními českými univerzitami: **Masarykovou univerzitou (MUNI)**, **Vysokým učením technickým v Brně (VUT)** a **Českým vysokým učením technickým v Praze (ČVUT)** *(zdroj: [cybersecurityhub.cz](https://www.cybersecurityhub.cz/en))*.
- **Funkce na trhu:** Působí jako evropský centrální hub digitálních inovací (**EDIH – Cybersecurity Innovation Hub**). Propojuje akademický výzkum, stát a soukromý sektor; poskytuje **malým a středním podnikům (SME) a veřejné správě** konzultace, osvětu, základní bezpečnostní skeny, školení a přístup k tréninkovým platformám (např. *CyberRangeCZ*).

---

## Analytické hodnocení (pozice na trhu, nabídka pro NIS2)

- **Institucionální pilíř jako aktivní tvůrce (nikoli jen pasivní dozorce) trhu:**
  - **NÚKIB** svými prováděcími vyhláškami, bezpečnostními úrovněmi, doporučeními ke kryptografii a veřejnými varováními (včetně hodnocení rizikovosti dodavatelů) **přímo formuje technické specifikace poptávky** na českém trhu. Kvalita a detailnost jeho metodických manuálů (např. Manuál pro nižší režim v1.1) zároveň částečně tlumí informační asymetrii u SMB a samospráv, čímž vytváří tlak na komerční konzultanty, aby dodávali skutečnou implementační hodnotu nad rámec pouhého „přepisování vyhlášky“.
  - **Dualita GovCERT.CZ vs. CSIRT.CZ** umožňuje škálovat národní kapacity pro řešení incidentů v situaci, kdy nZKB násobně rozšířil počet regulovaných organizací v ČR oproti původnímu ZKB z roku 2014.
  - **CyberSecurity Hub (EDIH)** plní klíčovou „předtržní“ roli: snižuje vstupní bariéru pro menší firmy a obce (které si nemohou dovolit konzultanty Big 4 ani drahé SOC), pomáhá jim pochopit jejich reálnou bezpečnostní vyspělost a propojuje je s komerční nabídkou a akademickým výzkumem.
- **Brněnský efekt:** Soustředění NÚKIBu, CyberSecurity Hubu, MUNI/VUT a silných soukromých firem (Whalebone, Flowmon/Progress, GREYCORTEX, Safetica, ThreatMark) v Brně vytváří v evropském měřítku unikátní **kyberbezpečnostní trojúhelník (stát – univerzity – byznys)**, který generuje odborný talent a urychluje přenos výzkumu do komerčních produktů.
