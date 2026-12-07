# 00 — Zadání, KIT, KIQ a plán týmu (`TEAM12`)

- **Předmět:** 4IT550 Competitive Intelligence (ZS 2026/2027, VŠE FIS)
- **Tým:** `TEAM12`
- **Téma:** Kybernetická bezpečnost a nový zákon (NIS2)
- **Teritorialita:** Česká republika
- **Odevzdání (Moodle / FeedbackFruits):** **9. 12. 2026 (23:59)**
- **Prezentace:** **16. 12. 2026 od 13:00** (účast celého týmu povinná)

## Členové týmu
| Role / Člen | Jméno a příjmení | E-mail | Navrhovaný hlavní blok (KIQ) |
|---|---|---|---|
| Člen 1 | Martin Indra | `indm01@vse.cz` | **KIQ3** (Struktura trhu a klíčoví hráči) |
| Člen 2 | Adam Vařil | `vara08@vse.cz` | **KIQ2** (Připravenost a překážky) |
| Člen 3 | Filip Kováč | `kovf05@vse.cz` | **KIQ4** (Nové byznysové a partnerské modely) |
| Člen 4 | Daniel Petr | `petd19@vse.cz` | **KIQ1** (Regulatorní povinnosti a sektory) |

---

## Zpravodajské zadání (KIT & KIQ)

- **KIT (Key Intelligence Topic):** Analýza trhu kybernetické bezpečnosti v ČR a dopady nového zákona o kybernetické bezpečnosti (NIS2)
- **Pro koho je analýza / jaké rozhodnutí podporuje:** Analytici trhu, management organizací dotčených regulací
- **Teritorialita:** Česká republika

### Key Intelligence Questions (KIQ)
1. **KIQ1:** Jaké hlavní regulatorní povinnosti přináší nový zákon o kybernetické bezpečnosti (NIS2) pro české organizace a které sektory/typy institucí zasáhne nejvýznamněji? → [KIQ1](analysis/KIQ1-Regulatorni-povinnosti-a-sektory.md)
2. **KIQ2:** Jaká je aktuální úroveň připravenosti dotčených českých firem a institucí a s jakými největšími překážkami se při plnění požadavků potýkají? → [KIQ2](analysis/KIQ2-Pripravenost-a-prekazky.md)
3. **KIQ3:** Jak vypadá struktura nabídky na českém trhu bezpečnostních služeb a kdo jsou klíčoví dodavatelé/hráči na trhu? → [KIQ3](analysis/KIQ3-Struktura-trhu-a-hraci.md)
4. **KIQ4:** Jaké nové byznysové a partnerské modely (např. CISO as a Service, sdílené SOC, konsolidace trhu) se na trhu objevují v reakci na novou regulaci? → [KIQ4](analysis/KIQ4-Nove-byznysove-modely.md)
5. *(KIQ5 — volitelné / nepoužito)*

---

## Výchozí zdroje dat a informací
| # | Zdroj | Odkaz | KIQ | Stav zpracování |
|---|---|---|---|---|
| 1 | NÚKIB – Portál k NIS2 a nový zákon o kybernetické bezpečnosti | https://portal.nukib.gov.cz | KIQ1, KIQ2, KIQ3 | `[x]` (ZSKB 2025, Zpráva o činnosti 2025, Manuál v1.1, RIA 759) |
| 2 | ENISA – European Union Agency for Cybersecurity | https://www.enisa.europa.eu | KIQ3 | `[x]` (NIS Investments 2025 Main Report) |
| 3 | Články, studie a služby poradenských společností (PwC, Deloitte, EY, KPMG) | https://www.pwc.com/cz/cs, https://www.deloitte.com/cz-sk/cs.html | KIQ2, KIQ3, KIQ4 | `[x]` (PwC GDTI 2025, Deloitte NIS2/GFC, EY, KPMG) |
| 4 | Analýza trhu poskytovatelů implementace směrnice NIS 2 v ČR (VŠKP VŠE) | https://vskp.vse.cz/96381 | KIQ1, KIQ3, KIQ4 | `[x]` (Bartůňková, 2025 — staženo v `raw/`) |
| 5 | Primární data českých MSSP/SOC, integrátorů a tech vendorů (Aricoma, O2, T-Mobile, Corpus, ESET, Whalebone, Gordic aj.) | viz `sources/` a `entities/` | KIQ3, KIQ4 | `[x]` (9 profilů v `entities/`, 15 PDF v `raw/`) |

---

## Rozpočet rozsahu (cca 8–12 normostran bez citací a zdrojů)
*(1 normostrana = 1 800 znaků včetně mezer → cílový rozsah čistého textu: **14 400–21 600 znaků včetně mezer**)*

- **Executive Summary (BLUF) + Úvod** *(motivace bez klišé „Tato semestrální práce…“, cíl, KIT a výzkumné otázky KIQ1–KIQ4)*: ~1,0 NS (~1 800 znaků)
- **Teoretická východiska a metodika** *(kontext CI, zpravodajský cyklus, přehled literatury a zdrojů, Admiralty škála, kontext NIS2)*: ~1,5 NS (~2 700 znaků)
- **Analytická část (vlastní CI analýza dat a trhu):**
  - **KIQ1 — Regulatorní povinnosti a dotčené sektory:** ~1,5–2,0 NS (~2 700–3 600 znaků)
  - **KIQ2 — Připravenost českých organizací a bariéry implementace:** ~1,5–2,0 NS (~2 700–3 600 znaků)
  - **KIQ3 — Struktura českého trhu bezpečnostních služeb a klíčoví hráči:** ~2,0–2,5 NS (~3 600–4 500 znaků)
  - **KIQ4 — Nové byznysové a partnerské modely + výhled trhu:** ~1,5 NS (~2 700 znaků)
- **Závěr a doporučení** *(shrnutí zjištění, přínosy práce, doporučení pro management a analytiky trhu)*: ~1,0 NS (~1 800 znaků)
- *(Celkem **~10–11,5 NS**, tj. **~18 000–20 700 znaků vč. mezer** čistého textu + tabulky, grafy a seznam použité literatury dle APA)*

## Checklist
- [x] Schválené téma, KIT, KIQ1–KIQ4 a základní zdroje
- [x] Založen týmový CI Case Vault, LaTeX šablona a Git repozitář
- [x] Rozdělit KIQ1–KIQ4 mezi členy týmu
- [x] Ověřit aktuální legislativní stav nZKB / NIS2 v ČR (NÚKIB / e-Sbírka) → `sources/` & `raw/`
- [x] Zpracovat výchozí zdroje (NÚKIB, ENISA, PwC, Deloitte, VŠKP) a doplnit primární data o českých dodavatelích
- [x] Vyplnit profily klíčových hráčů trhu v `entities/` (9 profilů pro KIQ3)
- [x] Dokončit analytické soubory `analysis/KIQ1–KIQ4` (`KIQ1`, `KIQ2`, `KIQ3`, `KIQ4` hotovo)
- [ ] Sestavit 8–12stránkové summary v `report/main.tex` + `report/reference.bib`
- [ ] Připravit prezentaci do `presentation/` (rozdělení mluvených částí pro všechny 4 členy)
- [ ] Odevzdat do Moodle do **9. 12. 2026 (23:59)**
