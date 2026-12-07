# SRC-NUKIB-ZSKB-2025 — Zpráva o stavu kybernetické bezpečnosti ČR za rok 2025

- **Citační klíč:** `nukib_zskb_2025`
- **Admiralty hodnocení:** `A1` (primární státní regulátor NÚKIB, výroční souhrnná zpráva a vlastní dotazníkové šetření)
- **Odkaz a datum přístupu:** https://nukib.gov.cz/download/publikace/zpravy_o_stavu/ZSKB2026.pdf (staženo a ověřeno lokálně `raw/NUKIB-Zprava-o-stavu-KB-CR-2025.pdf`, datum přístupu: 2026-12-03)
- **Relevantní KIQ:** `KIQ1`, `KIQ2`, `KIQ3`

## Ověřená fakta a klíčová čísla
- **Metodika dotazníkového šetření:** Sběr dat na začátku roku 2026, dotazník se 63 otázkami vyplnilo **425 subjektů** (z toho **338** regulovaných a **87** neregulovaných podle zákona č. 181/2014 Sb.).
- **Legislativní milník (ZKB č. 264/2025 Sb.):** Zákon nabyl účinnosti **1. listopadu 2025**, lhůta na samoidentifikaci a registraci regulovaných subjektů pro subjekty splňující kritéria ke dni účinnosti skončila **31. prosince 2025**. Očekáváno je **přes 6 000** povinných osob (k 31. 12. 2025 bylo podle předchozího zákona evidováno 4 509 regulovaných systémů).
- **Systémové překážky implementace na straně státu:**
  - Neschválení novely správního řádu neumožnilo automatizované podepisování (pečetění) registračních rozhodnutí, což zvýšilo potřebu kapacit NÚKIB pro zavedení jiného technického řešení (manuální podepisování přes 6 000 rozhodnutí by trvalo řádově roky).
  - Dvě nařízení vlády provádějící mechanismus prověřování bezpečnosti dodavatelského řetězce strategicky významných služeb zůstala v meziresortním připomínkovém řízení — bez nich tento mechanismus ze ZKB nefunguje.
- **Rozpočty a investice na KB (rok 2025):**
  - **51 %** respondentů hlásilo nárůst rozpočtu na KB (oproti předchozím letům stagnace růstu podílu těchto subjektů).
  - **54 %** subjektů považovalo vyčleněné finance za dostatečné (+1 p. b. oproti 53 % v roce 2024); **46 %** je hodnotilo jako nedostatečné.
  - Mezi subjekty s nedostatečným rozpočtem **51 %** nedokázalo odhadnout, o kolik procent by se měl rozpočet navýšit (o 39 p. b. více než druhá nejčastější odpověď 0–10 % s 12 %).
- **Nedostatek odborníků a náborové bariéry:**
  - Hlavní bariéra odrazující uchazeče: nedostatečné finanční ohodnocení (**75 %** celkem; ve **veřejném sektoru 92 %**, ve **vzdělávání 84 %**), dále chybějící perspektiva rozvoje (**21 %**) a nedostatečné benefity (**19 %**).
  - Nejčastější strategie řešení nedostatku odborníků: **outsourcing (59 %)**, možnost dalšího vzdělávání (**28 %**), zajímavé projekty (**20 %**), nábor absolventů (**19 %**), odpovídající platové ohodnocení (**16 %**).
  - **Pět nejobtížněji obsazovaných pozic:** architekti kybernetické bezpečnosti, pozice bezpečnostního dohledu SIEM, správce síťové infrastruktury, správce serverové infrastruktury, auditoři kybernetické bezpečnosti.
- **Školení a testování uživatelů:**
  - **96 %** organizací zaměstnance školí (nejčastěji 1× ročně u 56 %; častěji 27 %, méně často 17 %).
  - **70 %** má dostatečné finance na školení odborníků, ale **50 %** organizací nealokuje specifické finance na školení všech uživatelů.
  - **38 %** organizací své zaměstnance v roce 2025 **vůbec netestovalo** (simulovaný phishing provádí 48 %, penetrační testy 25 %).
- **Rozdíly napříč sektory:**
  - **Veřejný sektor:** Stabilně nejčastější cíl útoků; navzdory očekáváním nedošlo u více než poloviny respondentů ke zvýšení rozpočtu a vzrostl počet subjektů se sníženým rozpočtem; výrazný nárůst útoků skrze dodavatele služeb (10 % v roce 2025 oproti 2 % v roce 2024 a 3 % v roce 2023).
  - **Finanční sektor:** **81 %** považuje rozpočet za dostatečný (vysoko nad celkovým průměrem 54 %); 50 % pokusů o útok nevyústilo v incident (+8 p. b. meziročně).
  - **Průmysl a energetika:** **68 %** navýšilo rozpočet, **87 %** má reálně jmenované role KB, **84 %** považuje zajištění KB za dostatečné; pokles úspěšnosti útoků o 9 p. b.
  - **Zdravotnictví:** Méně útoků celkově, ale přetrvává vysoká závažnost (ransomwarový útok na nemocnici v Nymburku v červenci 2025 omezil provoz některých oddělení na více než týden).
  - **Vzdělávací sektor:** Pouze **38 %** očekává v roce 2026 navýšení rozpočtu (oproti 49 % v předchozím šetření), 2 % očekávají snížení.
- **Nejčastější nedostatky z kontrol a auditů NÚKIB v roce 2025 (22 kontrol a auditů dle zák. č. 181/2014 Sb.):**
  1. ISMS nezahrnuje všechna relevantní aktiva.
  2. Analýza rizik není prováděna dostatečně systematicky a v požadovaném rozsahu.
  3. Procesy řízení dodavatelů v oblasti KB vykazují významné nedostatky.
  4. Řízení kontinuity činností je opomíjeno nebo neadekvátní.
  5. Nejsou uplatňovány mechanismy MFA a dostatečně silná hesla.
  6. Ochrana proti škodlivému kódu a detekce událostí v interních sítích nejsou dostatečné.
  7. Jsou provozována výrobcem nepodporovaná zařízení.
  8. Kryptografické prostředky neodpovídají současným požadavkům.
  9. Zálohy nejsou dostatečně testovány ani chráněny.

## Poznámky k omezením / možnému zkreslení zdroje
- Dotazníkové šetření zahrnuje především subjekty již regulované podle předchozího zákona č. 181/2014 Sb. (338 z 425 respondentů) a vybrané klíčové instituce (87), nikoliv reprezentativní vzorek tisíců nově regulovaných středních firem podle ZKB č. 264/2025 Sb.
- NÚKIB výslovně uvádí, že odpovědi respondentů v dotaznících nemohl hlouběji kontrolovat ani nezávisle ověřovat (možnost nadhodnocení vlastní připravenosti respondenty).
