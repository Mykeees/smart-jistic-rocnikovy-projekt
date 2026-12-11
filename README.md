# Smart-jistic-rocnikovy-projekt S3E
# Zapojení smart jističe do rozvaděče

**Autor:** Mikuláš Didkovský, S3E/S  
**Poděkování a dohled:** Na projektu pracuji společně s taťkou, který mi pomáhá s výběrem komponent a dohlíží na bezpečnost při práci s elektřinou (je to dlouholetý elektrikář).

---

## 1. Cíl projektu
Cílem našeho ročníkového projektu je zapojit chytrý jednofázový jistič na DIN lištu do rozvaděče, zprovoznit ho v mobilní aplikaci a otestovat jeho funkce v praxi. Chceme docílit toho, abychom mohli na dálku vypínat a zapínat okruh, sledovat aktuální spotřebu elektřiny a vyzkoušet si, jak reaguje nastavení proudové ochrany.

---

## 2. Současný stav projektu
Zatím jsme ve fázi přípravy a výběru materiálu. Máme už vybraný a koupený hlavní prvek a to smart jistič, zjišťovali jsme si, jak ho bezpečně zapojit. Samotnou montáž do rozvaděče a testování budeme dělat ve 2. pololetí.

<img width="1529" height="1128" alt="SMART-jistic" src="https://github.com/user-attachments/assets/16407021-d94e-42db-ac2e-0fb744bca751" />

> [!TIP]
> **Interaktivní simulace zapojení:** [**Klikni zde pro spuštění ukázky obvodu a aplikace**](https://mykeees.github.io/smart-jistic-rocnikovy-projekt/simulace_zapojen_immax_neo_smart_jisti_e.html)  
> Zde si můžete v praxi vyzkoušet funkci smart jističe, ovládání přes mobilní aplikaci i reakci na přetížení.

### Výběr smart jističe
Než jsme jistič koupili, porovnali jsme tři různé možnosti, které se dají dát na DIN lištu:

| Parametr | **IMMAX NEO Smart (Wi-Fi)** *(Vybráno)* | **IMMAX NEO Smart (Zigbee)** | **Shelly Pro 1PM** |
| :--- | :--- | :--- | :--- |
| **Cena** | cca 500 Kč | cca 600 Kč | cca 1 300 Kč |
| **Připojení** | Wi-Fi | Zigbee | Wi-Fi / kabel (LAN) |
| **Potřebuje další krabičku (Hub)?** | **Ne** | Ano (musí se dokoupit) | Ne |
| **Max. proud** | 1–63 A | 1–63 A | 16 A |
| **Měření spotřeby** | Ano | Ano | Ano |
| **Místo v rozvaděči** | 1 modul | 1 modul | 1 modul |

### Proč jsme vybrali IMMAX NEO Smart (Wi-Fi)
Nakonec jsme zvolili **IMMAX NEO Smart 1–63 A s Wi-Fi** hlavně z těchto důvodů:
* **Cena a jednoduchost:** Stojí kolem pěti stovek a připojí se rovnou na domácí Wi-Fi. U verze se Zigbee bychom museli kupovat ještě další krabičku navíc, což by to zbytečně prodražilo.
* **Měření spotřeby a aplikace:** Umí měřit aktuální spotřebu a dá se ovládat přes mobil v aplikaci.
* **Nastavení proudu:** V aplikaci si můžeme nastavit, při jakém proudu má jistič vypnout od 1 A do 63 A. To se nám bude hodit na zkoušení, protože můžeme nastavit třeba jen pár ampér a bezpečně otestovat, jestli to fakt vypne.

**Poznámka k bezpečnosti:** Z toho, co jsme si zjišťovali, tenhle chytrý jistič slouží spíš jako chytrý vypínač s ochranou a nenahrazuje klasický jistič v rozvaděči. Proto ho při zapojování dáme až za normální jistič (např. B16A).

---

## 3. Plán na 2. pololetí
* Nakreslit finální schéma zapojení.
* Připravit zbytek materiálu (vodiče, předřazený jistič, DIN lišta / rozvaděč).
* Fyzicky vše zapojit a pod dohledem vyzkoušet.
* Spárovat jistič s Wi-Fi a aplikací v mobilu.
* Otestovat měření spotřeby a vypnutí při přetížení.
* Zdokumentovat případné problémy a natočit finální video, jak vše funguje.

---

## 4. Citace a použité zdroje
**Hlavní komponenta (smart jistič) a technická dokumentace:**
* **Produktová stránka výrobce:** IMMAX. *[Immax NEO Smart elektronický jistič jednofázový 1-63A, měření spotřeby, WiFi (kat. č. 07574L)](https://www.immax.cz/immax-neo-smart-elektronicky-jistic-jednofazovy-1-63a-mereni-spotreby-wifi-p21468/)* [online]. Vřesina: IMMAX CZ s.r.o. [cit. 2026-12-11].
* **Katalogový list a parametry (e-shop):** ALZA.CZ. *[IMMAX NEO Smart elektronický jistič jednofázový 1-63 A, měření spotřeby, WiFi](https://www.alza.cz/immax-neo-smart-elektronicky-jistic-jednofazovy-1-63-a-mereni-spotreby-wifi-d12306242.htm)* [online]. Praha: Alza.cz a.s. [cit. 2026-12-11].  
  
**Ostatní porovnávané komponenty (z tabulky výběru):**
* **Zigbee varianta:** ALZA.CZ. *[IMMAX NEO Smart elektronický jistič jednofázový 1-63 A, měření spotřeby, Zigbee 3.0 (kat. č. 07573L)](https://www.alza.cz/immax-neo-smart-elektronicky-jistic-jednofazovy-1-63-a-mereni-spotreby-zigbee-3-0-d12306244.htm)* [online].
* **Alternativa Shelly:** SHELLY EUROPE. *[Shelly Pro 1PM – produktová dokumentace](https://www.shelly.com/)* [online].

**Ostatní zdroje a nástroje:**
* **Odborná konzultace a dohled:** Praktické rady z elektrotechnické praxe, kontrola bezpečnosti zapojení a výběr jištění – konzultováno s odborníkem v oboru elektro (taťka).
* **Pomocné softwarové nástroje (AI):** Google Gemini – využito pro pomoc se strukturou dokumentace, formátováním textu v Markdownu a vygenerováním kódu pro interaktivní HTML simulaci.
