# Raport CTI — tydzień 20–26.12.2026

> Autor: XanDuri · Stan na: 2026-12-26

## Podsumowanie wykonawcze

Tydzień zdominowały trzy wzorce: **backdoory w łańcuchu dostaw**, **ofensywa wspomagana AI** oraz **przejmowanie kont przez luki w uwierzytelnianiu i resecie hasła**. Najpoważniejsze pozycje:

- **Backdoor w pakiecie Anacron** (CVE-2026-159651) w Debianie/Ubuntu/Kali — lokalne wykonanie kodu jako root, obecny w upstreamie od ~grudnia 2025.
- **Dwa zero-daye w Quantum CatDV** (CVE-2026-156441 / 156442) — w katalogu KEV CISA, termin łatania 26.12.2026.
- **Reset hasła Global Ownera w MongoDB Ops Manager** (CVE-2026-155101, CVSS 9.8) — nieuwierzytelnione przejęcie najwyższego konta.
- **Kampanie wspomagane AI** (PentestCode, OpenCode) obniżają próg wejścia — od podmiany linków na serwisach z grami po masową eksploatację WordPressów.

## Krytyczne podatności tygodnia

| Podatność | CVE | Krytyczność | Status / akcja |
| --- | --- | --- | --- |
| Anacron — backdoor (CWE-506) | CVE-2026-159651 | Lokalny root | Aktualizuj do 2.3-53.1 (Debian Sid); sprawdź `apt policy anacron` |
| Quantum CatDV — brak uwierzytelnienia | CVE-2026-156441 | CVSS 9.1 (w KEV) | Fix 10.8.1; termin 26.12 |
| Quantum CatDV — SQL injection | CVE-2026-156442 | CVSS 7.7 | Fix 10.8.1 |
| MongoDB Ops Manager — reset hasła | CVE-2026-155101 | CVSS 9.8 | `invitationOnly=true`; audyt resetów hasła |
| W3C Nu HTML Checker — RCE | brak CVE | Krytyczna (RCE → ruch boczny) | Aktualizuj do ≥ 26.12.22 |
| WP Rocket (kampania na serwisy z grami) | CVE-2026-12581 | CVSS 9.8 | Aktualizuj wtyczkę WP Rocket |
| Keycloak | CVE-2026-127227 | Wysoka | Aktualizuj (zgłoszone wcześniej w tyg.) |
| Cisco ASA | CVE-2026-131524 | Krytyczna | Zastosuj patch |

## Incydenty, kampanie i wycieki

- **Flexispot (Magecart)** — [PL] kompromitacja strony checkout; mogły wyciec numer karty, data ważności i CVV oraz dane osobowe. Obecność CVV = skimmer łapał dane na żywo przy płatności.
- **Casio / Yotpo** — ~1,35 mln rekordów (imię, e-mail, telefon) przez włamanie u zewnętrznego dostawcy Yotpo; bez danych kart.
- **Kampania WordPress przez firewall uczelni** — operator hostował narzędzia na firewallu OPNsense, skanował setki tysięcy stron pod wtyczki do uploadu i wgrywał web shell „Alfa Team"; ślady narzędzi AI (OpenCode).
- **Hijack serwisów z grami** — rosyjskojęzyczny operator użył frameworku AI PentestCode do podmiany linków pobierania na loader RAT (Vimm's Lair, MyRealGames, Ziperto i in.).
- **1Password** — kampania socjotechniczna z fałszywym rekruterem.
- **CrushFTP → INC ransomware** — eksploatacja CrushFTP jako wektor wejścia, finał: ransomware INC.
- **ARTEX / O-UNC-103** — [PL] nadużycia agentów AI przeciw OAuth/MFA i kontom uprzywilejowanym (wątek Okta); omawiane na webinarze Sekuraka.

## Trendy tygodnia — analiza

**1. Backdoory w łańcuchu dostaw.** Anacron dołącza do linii XZ Utils, Redis i PyMilvus: atakujący celują w zaufane pakiety i repozytoria, bo jeden wszczepiony kod rozlewa się na tysiące systemów. Wniosek: zaufany pakiet to wektor — licz się z weryfikacją wersji i źródeł, nie tylko ze skanem malware.

**2. Ofensywa wspomagana AI.** PentestCode (hijack serwisów z grami) i OpenCode (kampania WordPress) pokazują, że wieloagentowe frameworki AI obniżają próg wejścia i automatyzują skan oraz eksploatację. To kontynuacja wątku ARTEX i GPT-6.2 Cyber. Wniosek (Unit 42): automatyczne ataki wymagają automatycznej obrony.

**3. Przejęcie tożsamości przez reset/uwierzytelnianie.** MongoDB (nieuwierzytelniony reset Global Ownera), CatDV (tworzenie konta admina), W3C (kradzione poświadczenia i klucze SSH). Monitoruj **tworzenie kont, resety haseł i nietypowe logowania** — nie tylko same hasła.

**4. Kompromitacja płatności i zaufanych źródeł.** Flexispot (skimmer w checkout), Casio/Yotpo (dostawca zewnętrzny) i podmiana linków na serwisach z grami — wszędzie nadużyto zaufania użytkownika do „znanego" źródła.

## Rekomendacje i watchlist

**Działania priorytetowe:**

- Zweryfikuj i załataj: Quantum CatDV (10.8.1, termin 26.12), MongoDB Ops Manager, Keycloak, Cisco ASA, WP Rocket.
- Linux: sprawdź wersję anacrona (`apt policy anacron`) i zaktualizuj; przejrzyj `/tmp` oraz zadania cron pod kątem anomalii.
- Zablokuj wykonywanie PHP w folderach uploadu i monitoruj je pod web shelle (kampania WordPress).
- Przejrzyj logi urządzeń brzegowych — firewall nie powinien serwować plików ani hostować narzędzi.

**Do obserwowania (watchlist):**

- Kolejne backdoory w pakietach bazowych (łańcuch dostaw).
- Rozwój ofensywnych frameworków AI (PentestCode, OpenCode, ARTEX).
- Kampanie Magecart na sklepy e-commerce (po Flexispot).

**Higiena płatności:** karty wirtualne/jednorazowe do zakupów online, alerty transakcyjne SMS/aplikacja bankowa.

## Źródła

- [Sekurak — wyciek kart Flexispot](https://sekurak.pl/wyciek-danych-%E2%9D%8C-kart-platniczych-ze-sklepu-flexispot-numer-data-waznosci-cvv/)
- [BleepingComputer — MongoDB Ops Manager](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/)
- [The Hacker News — kampania WordPress przez firewall uczelni](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)
- [oss-security — backdoor w anacronie](https://www.openwall.com/lists/oss-security/2026/12/24/20) / [CVE-2026-159651](https://vulners.com/cve/CVE-2026-159651) / [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)
- [The Hacker News — Quantum CatDV zero-days](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)
- [BleepingComputer — Casio / Yotpo](https://www.bleepingcomputer.com/news/security/casio-says-yotpo-breach-exposed-135-million-customer-records/)
- [BleepingComputer — W3C reset haseł](https://www.bleepingcomputer.com/news/security/w3c-resets-all-account-passwords-after-hackers-breach-its-systems/)
- [The Hacker News — hijack serwisów z grami (AI)](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html)

*Portale źródłowe: The Hacker News, BleepingComputer, Sekurak, CISA KEV, oss-security.*
