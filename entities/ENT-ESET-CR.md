# Profil hráče: ESET (ESET software spol. s r.o. v ČR)

- **Kategorie:** Regionální technologický dodavatel (Endpoint / XDR / MDR) se silným lokálním zastoupením v ČR
- **Sídlo české pobočky:** Praha (česká dceřiná společnost slovenské skupiny ESET, spol. s r.o., Bratislava)
- **Relevantní KIQ:** `KIQ3`, `KIQ4`
- **Zdroje:** `sources/SRC-CZ-Tech-Vendors-Ekosystem.md`, `raw/ESET-Threat-Report-H1-2026.pdf`

---

## Ověřená fakta (se zdroji)

1. **Finanční výsledky a růst v ČR (2024–2025):**
   - V roce **2024** dosáhla globální skupina ESET výnosů **691 mil. EUR** (+9 % meziročně, EBITDA 100 mil. EUR); česká pobočka **ESET software spol. s r.o.** vykázala tržby **626 mil. Kč** (B2B zákazníci +13 %, Enterprise +21 %, bezpečnostní služby +56 %) *(zdroj: ESET ČR, 2025)*.
   - V roce **2025** dosáhly globální výnosy skupiny ESET **733 mil. EUR** (+6 % meziročně; při fixních kurzech +8 %, EBITDA 105 mil. EUR) *(zdroj: [ESET tisková zpráva 2025](https://www.eset.com/cz/o-nas/pro-novinare/tiskove-zpravy/za-rustem-esetu-staly-v-roce-2025-technologicke-inovace-nezavislost-a-duveryhodna-odbornost/))*.
   - Česká pobočka zaznamenala v roce **2025** historicky nejsilnější rok: tržby **překonaly 836 mil. Kč** (meziroční růst o více než třetinu) a hospodářský výsledek vzrostl o tři čtvrtiny. Tahounem byl B2B segment: SMB rostl o **40 %** a Enterprise téměř o **50 %** *(zdroj: [Kurzy.cz / ESET ČR](https://zpravy.kurzy.cz/863073-eset-v-cr-prekonal-hranici-836-milionu-korun-rust-podporuje-zajem-o-migraci-do-cloudu-a-sluzby/))*.
2. **Produktové portfolio pro organizace pod nZKB / NIS2:**
   - **ESET PROTECT** (cloudová i on-prem platforma pro správu bezpečnosti koncových bodů, serverů a cloudu): nejvyšší balíček *ESET PROTECT Elite* zaznamenal v ČR v roce 2025 **trojnásobný růst** *(zdroj: Kurzy.cz / ESET ČR)*.
   - **ESET Inspect (XDR):** nástroj pro pokročilou detekci a reakci na hrozby (EDR/XDR) a vyšetřování incidentů, doplněný o AI asistenci (*ESET AI Advisor*).
   - **ESET MDR (Managed Detection and Response):** plně řízená služba nepřetržitého dohledu (24/7) dodávaná bezpečnostními specialisty ESETu pro SMB i Enterprise segment.
3. **Výzkumné zázemí a telemetrie:**
   - ESET provozuje rozsáhlou globální i středoevropskou výzkumnou a telemetrickou síť a publikuje pololetní *ESET Threat Report* (např. *H1 2026*, prosinec 2025 – květen 2026, viz `raw/ESET-Threat-Report-H1-2026.pdf`), který zachycuje i lokálně relevantní hrozby (ClickFix, quishing, AI malware PromptSpy).

---

## Analytické hodnocení (pozice na trhu, nabídka pro NIS2)

- **Pozice na českém trhu:** ESET je dominantním regionálním hráčem v oblasti ochrany koncových bodů (EPP/EDR) v ČR i regionu CEE, s výjimečně vysokou penetrací zejména v segmentu středních firem (SMB), zdravotnictví, školství a veřejné správy. Významnou konkurenční výhodou v kontextu nZKB/NIS2 a požadavků na důvěryhodnost dodavatelského řetězce je **evropský (EU) původ a technologická nezávislost** mimo USA/Čínu/Rusko.
- **Role v ekosystému NIS2 / nZKB (zákon č. 264/2025 Sb.):**
  - Růst české pobočky z 626 mil. Kč na >836 mil. Kč v roce 2025 (+33 %+) přímo reflektuje přípravnou a implementační vlnu nZKB účinného od listopadu 2025.
  - ESET úspěšně posouvá českou zákaznickou bázi od komoditního antiviru k **XDR (ESET Inspect)** a především k **řízeným službám (ESET MDR)**. Tím adresuje klíčové úzké hrdlo českých povinných subjektů v nižším i vyšším režimu — chronický nedostatek interních bezpečnostních analytiků pro dohled 24/7 a vyšetřování incidentů v zákonných lhůtách.
- **Omezení a konkurenční tlak:** ESET primárně pokrývá vrstvu koncových bodů, XDR a MDR. Neposkytuje vlastní perimetrový NGFW firewall, plnohodnotný podnikový SIEM ani síťové NDR. V enterprise segmentu proto čelí silnému tlaku ekosystému **Microsoft Defender + Sentinel** (výhoda bundlování v M365 E5) a amerických EDR lídrů (CrowdStrike, SentinelOne), zatímco v ČR často funguje komplementárně s lokálními integrátory, SOC centry a českými NDR/DLP nástroji (např. Flowmon, Safetica).
