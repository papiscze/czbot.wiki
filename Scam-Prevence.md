# 🛡️ Modul Ochrany proti scamu (ScamPrevention)

Tento modul přináší na váš Discord server proaktivní ochranu proti známým podvodům a spamům. Bot automaticky filtruje zprávy, které obsahují podezřelé názvy příloh (např. `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg`) a může být v budoucnu rozšířen o další klíčová slova v textu.

Pokud je scam detekován, bot zasáhne okamžitě, aby ochránil vaši komunitu. Je to efektivní nástroj pro udržení bezpečí a čistoty vašeho serveru.
![](https://i.imgur.com/MyS1seL.png)
---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `ScamPrevention` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Spravovat kanály** (`manage_channels`): Bot potřebuje oprávnění pro přístup a odesílání zpráv do kanálu, který je určen pro logování (např. `changelog_channel_id`).
* **Spravovat zprávy** (`manage_messages`): Toto je klíčové oprávnění! Bot ho potřebuje k mazání zpráv, které jsou vyhodnoceny jako scam.
* **Časové omezení členů** (`timeout_members`): Klíčové oprávnění pro umlčení uživatele, který poslal scam. Bez tohoto oprávnění bot nemůže uživateli udělit timeout a sníží se tak účinnost ochrany.

**Důležité**: Stejně jako u ostatních modulů by **role bota měla být v seznamu rolí serveru výše než role členů**, které má modifikovat. V případě ScamPrevention je to klíčové, aby mohl mazat zprávy a umlčovat členy.

---

## 💡 Jak modul funguje?

1.  **Aktivace a deaktivace**: Modul je pro každý server standardně **deaktivován**. Správce serveru ho musí aktivovat pomocí příkazu `/scamochrana zapnout`. Po aktivaci se stav uloží do databáze.
2.  **Seznam blokovaných prvků**: Bot používá interní, statický seznam, který je spravován tvůrcem bota. Tento seznam obsahuje názvy podezřelých příloh (např. `1.jpg`, `2.jpg`) a v budoucnu může být rozšířen o klíčová slova v textu.
3.  **Monitorování zpráv**: Bot nepřetržitě sleduje **všechny odeslané zprávy** na serverech, kde je ochrana aktivní.
4.  **Detekce a akce**:
    * Pokud zpráva obsahuje přílohu s názvem, který se shoduje se seznamem blokovaných, nebo obsahuje blokované slovo, bot okamžitě zasáhne.
    * Zpráva je **okamžitě smazána**.
    * Uživatel, který zprávu poslal, je **umlčen na 1 hodinu** (dostane timeout).
    * Bot odešle upozornění do předem nastaveného logovacího kanálu (`changelog_channel_id`) s informacemi o tom, kdo byl umlčen, z jakého důvodu a v jakém kanále.

---

## 🚀 Jak používat modul? (Pouze pro Moderátory)

Modul se ovládá pomocí jednoduchých příkazů, které jsou dostupné pouze pro uživatele s oprávněním "Spravovat kanály" nebo "Spravovat role".

### 1. Zapnutí ochrany: `/scamochrana zapnout`

Tento příkaz aktivuje modul ochrany proti scamu pro váš server. Bot začne automaticky mazat a trestat uživatele, kteří posílají podezřelé přílohy.

* **Jak použít:**
    ```
    /scamochrana zapnout
    ```
* **Odpověď bota:**
    * `Ochrana proti scamu byla úspěšně zapnuta.`

### 2. Vypnutí ochrany: `/scamochrana vypnout`

Tento příkaz deaktivuje modul ochrany proti scamu pro váš server. Bot přestane monitorovat zprávy a reagovat na ně.

* **Jak použít:**
    ```
    /scamochrana vypnout
    ```
* **Odpověď bota:**
    * `Ochrana proti scamu byla úspěšně vypnuta.`

### 3. Zobrazení seznamu blokovaných prvků: `/scamochrana list`

Zobrazí seznam názvů souborů a textových frází, které bot v současné době aktivně filtruje.

* **Jak použít:**
    ```
    /scamochrana list
    ```
* **Odpověď bota:**
    * `Seznam blokovaných prvků` (embedded zpráva se seznamy).

---
### 📝 Seznam blokovaných prvků a jeho správa

Modul `ScamPrevention` používá interní seznam slov a názvů souborů, který je spravován a průběžně aktualizován tvůrcem bota. Tento seznam se používá pro globální filtrování na všech serverech, kde je ochrana aktivní.

**Aktuálně blokované prvky:**

* **Podezřelá slova a fráze:**
    * `Solara is back!`
    * `Free Discord Nitro`
    * `Nltro`
    * `Free Nitro`
    * `Nitro gift`
    * `You have received a gift`
    * `steam airdrop`
    * `steam gift card`
    * `verify ownership`
    * `sync your wallet`
    * `crypto airdrop`
    * `free nft`

* **Podezřelé názvy souborů:**
    * `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg`
    * `free-nitro.scr`
    * `nitro-giveaway.exe`
    * `steam-airdrop.zip`
    * `discord-gift.rar`
    * `cracked-game.scr`
    * `free-game.bat`

**Máte návrh na nová slova nebo přílohy, které by se měly přidat?**

Pokud se setkáte s novým scamem, který bot nezachytil, můžete pomoci s vylepšením filtru. Připojte se na náš oficiální Discord server a navrhněte nová slova nebo názvy příloh v příslušném kanálu.

* **Discord server:** [https://discord.gg/hk6PdtVxbm](https://discord.gg/hk6PdtVxbm)