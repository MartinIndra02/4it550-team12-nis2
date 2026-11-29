# AGENTS.md — CI Case Vault pravidla (`4IT550-tym` — TEAM12)

Tento repozitář slouží k týmovému projektu do předmětu **4IT550 Competitive Intelligence (ZS 2026/2027, VŠE FIS)**.

- **Tým:** `TEAM12` — Martin Indra (`indm01@vse.cz`), Adam Vařil (`vara08@vse.cz`), Filip Kováč (`kovf05@vse.cz`), Daniel Petr (`petd19@vse.cz`)
- **Téma:** Kybernetická bezpečnost a nový zákon (NIS2)
- **KIT:** Analýza trhu kybernetické bezpečnosti v ČR a dopady nového zákona o kybernetické bezpečnosti (NIS2)
- **Cílová skupina:** Analytici trhu, management organizací dotčených regulací
- **Teritorialita:** Česká republika
- **Výstup:** Prezentace + 8–12stránkové summary (bez citací a zdrojů) *(případně prototyp + dokumentace dle volby týmu)*
- **Termíny:** Odevzdání do Moodle (FeedbackFruits) **9. 12. 2026 (23:59)**, prezentace **16. 12. 2026 od 13:00**

## 1. Struktura repozitáře
- `raw/` — **Neměnné důkazy.** Stažené PDF reporty (NÚKIB, ENISA, PwC, Deloitte, VŠKP), legislativní podklady, exporty dat a screenshoty. Soubory v `raw/` agenti neupravují.
- `sources/` — Jeden soubor na každý klíčový zdroj s hodnocením spolehlivosti (Admiralty škála `A1`–`F6`), datem přístupu a citačním klíčem odpovídajícím `report/reference.bib`.
- `entities/` — Profily klíčových hráčů na českém trhu kybernetické bezpečnosti (poradenské firmy, MSSP/SOC poskytovatelé, integrátoři, technologičtí dodavatelé, regulátor NÚKIB) pro KIQ3 a KIQ4.
- `analysis/` — Syntetické poznámky odpovídající na jednotlivé KIQ (`KIQ1`–`KIQ4`), srovnávací matice, mapy trhu a odhady dopadů.
- `report/` — LaTeX výstup (`main.tex`, `biblatex-setup.tex`, `makra.sty`, `reference.bib`, `figures/`). Veškerý text v `report/` musí být podložen poznámkami ze `sources/`, `entities/` a `analysis/`.
- `presentation/` — Podklady a slidy k obhajobě 16. 12. 2026.
- `00-Zadani-KIT-KIQ.md` — Kompletní zadání, KIT, KIQ1–KIQ4, rozdělení práce v týmu a harmonogram.
- `01-Team-Log.md` — Chronologický záznam postupu, vyhledávacích dotazů a využití AI.

## 2. Epistemická hygiena a ověřování
1. **Žádná nepodložená tvrzení:** Každé tvrzení o legislativě (číslo zákona, datum účinnosti, počty dotčených subjektů, výše pokut, režimy povinností), tržních podílech, cenách služeb či výsledcích průzkumů musí odkazovat na ověřený zdroj v `sources/` nebo soubor v `raw/`.
2. **Aktuálnost legislativy:** U nového zákona o kybernetické bezpečnosti (transpozice NIS2 v ČR) vždy ověřuj **aktuální platný stav** k listopadu/prosinci 2026 přímo z primárních zdrojů (NÚKIB, Sbírka zákonů / e-Sbírka) — rozlišuj návrh zákona od schváleného a účinného znění.
3. **Oddělení faktů od analytického hodnocení:** V poznámkách v `analysis/` a `entities/` vždy zřetelně odděluj `## Ověřená fakta` od `## Analytické hodnocení / interpretace`.
4. **Hodnocení zdrojů (Admiralty):** Preferuj primární a vysoce spolehlivé zdroje (`A`/`B`): NÚKIB, e-Sbírka, ENISA, ČSÚ, výroční zprávy dodavatelů, metodicky popsané průzkumy (PwC, Deloitte, EY, KPMG). Komerční whitepapery a PR články dodavatelů označuj s vědomím možného střetu zájmů (`C`/`D`).
5. **Logování práce a AI:** Významné rešeršní kroky a využití AI zapisuj do `01-Team-Log.md`.

## 3. Týmová spolupráce (Git)
- Před začátkem práce vždy proveď `git pull`.
- Rozdělte si práci po jednotlivých KIQ (`analysis/KIQ1–KIQ4`) a profilech v `entities/`, abyste minimalizovali merge konflikty.
- Nikdy necommituj LaTeX build artefakty (jsou v `.gitignore`).
- Při prezentaci 16. 12. 2026 musí každý člen uvést svůj konkrétní podíl na práci.

## 4. Etika a legalita
- Výhradně legální a etické CI / OSINT z veřejně dostupných zdrojů. Žádné neveřejné interní dokumenty klientů ani agresivní technické skenování.
