# 📚 Průvodce používáním překladače (DeepL)

Vítejte v průvodci používáním našeho Discord bota s funkcí překladače! Tento modul vám pomůže překládat zprávy přímo v Discordu. Už žádné kopírování textu do prohlížeče a zpět – vše zvládnete na pár kliknutí nebo jednoduchým příkazem.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl překladač správně fungovat, potřebuje bot na vašem Discord serveru určitá oprávnění. Pokud některé funkce nefungují, ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Číst zprávy/Zobrazit kanály**: Aby mohl bot vidět zprávy, které má přeložit.
* **Posílat zprávy**: Aby mohl bot odesílat překlady a potvrzení.
* **Vkládat odkazy**: Aby mohl bot posílat klikatelné odkazy (např. na kanály).
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Používat externí emoji**: Není nutné pro funkčnost, ale může zlepšit vizuální stránku (např. ✅, ❌).

---

## 💡 Co umí překladač?

Náš bot vám přináší sílu **DeepL překladače**, jednoho z nejlepších online překladačů. Můžete:

* **Přeložit jakoukoli zprávu na vyžádání**: Máte zprávu v cizím jazyce, kterému nerozumíte? Jednoduše ji přeložte!
* **Přeložit text přímo pomocí příkazu**: Potřebujete rychle přeložit krátký text nebo větu? Použijte jednoduchý příkaz.
* **Automaticky překládat kanály**: Na některých serverech mohou být nastaveny kanály, kde se zprávy automaticky překládají do zvoleného jazyka. Super pro mezinárodní komunity!

---

## 🚀 Jak používat překladač?

Máme pro vás dvě hlavní cesty, jak překladač využít: pomocí **kontextového menu** pro zprávy nebo pomocí **příkazů**.

### 1. Rychlý překlad zprávy přes kontextové menu (Doporučeno!)

Toto je nejjednodušší a nejrychlejší způsob, jak přeložit zprávu, kterou už někdo napsal.

1.  **Najděte zprávu**: Přejděte na zprávu, kterou chcete přeložit.
2.  **Klikněte pravým tlačítkem**: Klikněte na tuto zprávu pravým tlačítkem myši (na mobilu podržte prst na zprávě).
3.  **Vyberte "Aplikace"**: V zobrazené nabídce najeďte myší na "Aplikace" (nebo "Apps" či podobně, záleží na jazyku vašeho Discordu).
4.  **Zvolte "[BETA] Přeložit"**: Klikněte na položku **[BETA] Přeložit**.
5.  **Upravte a zvolte jazyk**: Objeví se malé okno (tzv. "modal"), kde uvidíte text zprávy.
    * Můžete **upravit text**, pokud chcete přeložit jen část zprávy, nebo pokud je původní zpráva velmi dlouhá.
    * Do pole "Cílový jazyk" napište **kód jazyka**, do kterého chcete zprávu přeložit (např. `CS` pro češtinu, `EN-GB` pro angličtinu, `DE` pro němčinu). Výchozí je často `CS` (čeština).
6.  **Odešlete**: Klikněte na tlačítko "Odeslat" (Submit).

A je to! Bot vám pošle překlad zprávy v **soukromé (ephemeralní)** odpovědi, takže ho uvidíte jen vy.

#### Příklad:

* **Původní zpráva**: "The quick brown fox jumps over the lazy dog."
* **Vy**: Kliknete pravým tlačítkem na zprávu, vyberete `Aplikace` -> `[BETA] Přeložit`.
* **V modalu**: Do "Cílový jazyk" napíšete `CS` a odešlete.
* **Odpověď bota (vidíte jen vy)**:
    ```
    ✅ Překlad zprávy do **Čeština**:
    ```Rychlá hnědá liška přeskakuje líného psa.```
    ```

---

### 2. Překlad textu pomocí příkazu `/translate`

Pokud potřebujete přeložit text, který není součástí zprávy na Discordu (například text, který si píšete sami), můžete použít příkaz `/translate`.

1.  **Napište příkaz**: Do chatovacího pole napište `/translate`.
2.  **Vyplňte parametry**: Discord vám automaticky nabídne pole k vyplnění:
    * `lang`: Zde zadejte **kód jazyka**, do kterého chcete text přeložit (např. `CS`, `EN-GB`, `DE`).
    * `text`: Sem vložte **text**, který chcete přeložit.
3.  **Odešlete příkaz**: Stiskněte `Enter`.

#### Příklad:

* **Vy**: Do chatu napíšete:
    ```
    /translate lang:es text:Dobrý den, jak se máte?
    ```
* **Odpověď bota (vidíte jen vy)**:
    ```
    ✅ Překlad do **Španělština**:
    ```¡Buenos días, ¿cómo estás?```
    ```

---

### 3. Automatický překlad kanálů (pro kanály nastavené moderátory)

Na některých serverech mohou moderátoři nastavit speciální kanály, kde se **každá zpráva** odeslaná do daného kanálu automaticky přeloží do předem určeného jazyka.

* **Jak to poznám?**: Obvykle je takový kanál jasně označen v jeho názvu nebo popisu. Pokud se zprávy, které pošlete, začnou automaticky překládat, víte, že jste v takovém kanálu.
* **Co musím dělat?**: Nic! Stačí psát zprávy jako obvykle. Bot se postará o zbytek a zobrazí překlad ihned po vaší zprávě.
* **Proč to nefunguje na mojí zprávě?**: Automatický překlad se nespustí, pokud:
    * Jste bot (protože bot sám neposílá zprávy, které by se překládaly).
    * Zpráva je příliš dlouhá (DeepL má limity na délku textu).
    * Zpráva začíná prefixem příkazu jiného bota (např. `!` nebo `.`), aby se zabránilo nekonečným překladům příkazů.

#### Příklad:

Představte si kanál `#czech-for-all`, který je nastaven k automatickému překladu do češtiny.

* **Uživatel A (napíše anglicky)**: "Hello everyone, nice to meet you all!"
* **Bot automaticky odpoví pod zprávou**:
    ```
    📘 Překlad do **Čeština**:
    ```Ahoj všichni, rád vás všechny poznávám!```
    ```

---

## 🛠️ Správa automatického překladu (POUZE PRO MODERÁTORY)

Tato sekce je určena **pouze pro moderátory** serveru, kteří mají oprávnění `Spravovat zprávy`. Tyto příkazy slouží k nastavení a správě kanálů pro automatický překlad.

Všechny příkazy pro správu automatického překladu začínají s `/autopreklad`.

### `/autopreklad setup`

Tento příkaz nastaví automatický překlad pro zprávy odeslané v zadaném kanálu do určeného jazyka.

* **Použití**: `/autopreklad setup <kanál> <jazyk>`
* **Parametry**:
    * `<kanál>`: Kanál, ve kterém se mají zprávy automaticky překládat (můžete vybrat ze seznamu kanálů).
    * `<jazyk>`: Cílový jazyk pro překlad (např. `CS`, `EN-GB`).
* **Příklad**:
    ```
    /autopreklad setup channel:#english-chat lang:en-gb
    ```
    **Výsledek bota**:
    ```
    ✅ Automatický překlad nastaven v kanálu #english-chat do jazyka **Angličtina (britská)**.
    ```
    Nyní každá zpráva odeslaná do `#english-chat` bude automaticky přeložena do angličtiny.

### `/autopreklad remove`

Tento příkaz zruší automatický překlad v zadaném kanálu.

* **Použití**: `/autopreklad remove <kanál>`
* **Parametry**:
    * `<kanál>`: Kanál, ze kterého chcete automatický překlad odstranit.
* **Příklad**:
    ```
    /autopreklad remove channel:#english-chat
    ```
    **Výsledek bota**:
    ```
    ✅ Automatický překlad v kanálu #english-chat byl odstraněn.
    ```

### `/autopreklad list`

Tento příkaz zobrazí seznam všech kanálů na vašem serveru, které mají nastavený automatický překlad.

* **Použití**: `/autopreklad list`
* **Příklad**:
    ```
    /autopreklad list
    ```
    **Výsledek bota**:
    ```
    **Kanály s automatickým překladem:**
    - #general: Čeština
    - #announcements: Angličtina (britská)
    ```

---

## 🌍 Seznam podporovaných jazyků

Při zadávání kódu jazyka do příkazů nebo do modalu používejte tyto zkratky:

* **BG**: Bulharština
* **CS**: Čeština
* **DA**: Dánština
* **DE**: Němčina
* **EL**: Řečtina
* **EN-GB**: Angličtina (britská)
* **ES**: Španělština
* **ET**: Estonština
* **FI**: Finština
* **FR**: Francouzština
* **HU**: Maďarština
* **ID**: Indonéština
* **IT**: Italština
* **JA**: Japonština
* **KO**: Korejština
* **LT**: Litevština
* **LV**: Lotyština
* **NB**: Norština (Bokmål)
* **NL**: Holandština
* **PL**: Polština
* **PT**: Portugalština
* **RO**: Rumunština
* **RU**: Ruština
* **SK**: Slovenština
* **SL**: Slovinština
* **SV**: Švédština
* **TR**: Turečtina
* **UK**: Ukrajina
* **ZH**: Čínština

---

Doufáme, že vám tento průvodce pomůže efektivně využívat překladové funkce našeho bota! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.