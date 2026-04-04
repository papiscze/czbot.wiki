# 😄 Automatické reakce a klíčová slova

Náš bot může automaticky přidávat vybrané smajlíky (reakce) ke zprávám. To je skvělý způsob, jak upozornit na důležité zprávy, nebo jen přidat trochu zábavy a interakce do specifických diskuzí. Nově bot podporuje i reakce na základě konkrétních klíčových slov.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce automatických reakcí správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět zprávy v kanálech a analyzovat jejich text.
* **Přidávat reakce**: Toto je **klíčové oprávnění** pro tuto funkci. Bez něj bot nemůže přidávat smajlíky ke zprávám.
* **Používat externí emoji**: Pokud plánujete používat vlastní smajlíky serveru (ne standardní Unicode smajlíky), bot musí mít toto oprávnění.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).

---

## 💡 Co umí modul automatických reakcí?

* **Automatické přidávání reakcí**: Bot automaticky přidá specifikované smajlíky ke **každé nové zprávě** v nastavených kanálech, nebo při detekci **klíčového slova**.
* **Reakce na klíčová slova**: Můžete nastavit, aby bot reagoval pouze tehdy, pokud zpráva obsahuje určité slovo (např. při "pomoc" přidá 🆘).
* **Globální reakce**: Reakce na klíčová slova lze nastavit pro celý server najednou bez omezení na konkrétní kanál.
* **Více smajlíků na kanál/slovo**: Ke každému pravidlu můžete přidat libovolný počet různých smajlíků.
* **Podpora vlastních smajlíků**: Můžete použít jak standardní Discord/Unicode smajlíky, tak i vlastní smajlíky vašeho serveru.
* **Anti-spam ochrana**: Bot mezi přidáváním reakcí čeká **1 sekundu**, aby předešel zahlcení a dodržel technické limity Discordu.

---

## 🚀 Jak používat modul automatických reakcí?

Všechny příkazy pro správu automatických reakcí jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat tato nastavení.

### 1. Přidání reakce: `/reactions add`

Tento příkaz přidá vybraný smajlík k automatickým reakcím. Můžete si vybrat, zda má bot reagovat v celém kanálu, nebo jen na slovo.

* **Jak použít:** Napište do chatu `/reactions add` a Discord vám nabídne pole k vyplnění:
    * `emoji`: Zadejte **smajlík**, který chcete přidat (Unicode nebo vlastní).
    * `channel` *(volitelné)*: Vyberte **textový kanál**. Pokud jej nevynecháte, bot bude reagovat v tomto kanále.
    * `keyword` *(volitelné)*: Zadejte **klíčové slovo**. Bot zareaguje jen tehdy, pokud zpráva toto slovo obsahuje.

* **Příklad (reakce na vše v kanále):**
    ```
    /reactions add emoji:👍 channel:#diskuze
    ```
* **Příklad (reakce na slovo po celém serveru):**
    ```
    /reactions add emoji:🆘 keyword:sos
    ```
* **Příklad (reakce na slovo jen v určitém kanále):**
    ```
    /reactions add emoji:💰 channel:#obchod keyword:sleva
    ```

---

### 2. Odstranění reakce: `/reactions remove`

Pokud už nechcete, aby bot automaticky přidával určitý smajlík, použijte tento příkaz. **Pozor:** Musíte vyplnit stejné údaje (kanál/keyword), jako při přidávání.

* **Příklad (odebrání reakce na slovo):**
    ```
    /reactions remove emoji:🆘 keyword:sos
    ```
* **Příklad (odebrání reakce z kanálu):**
    ```
    /reactions remove emoji:👍 channel:#diskuze
    ```

---

### Jak to funguje v praxi?

Jakmile nastavíte automatickou reakci, bot bude **naslouchat novým zprávám**. Pokud zpráva splňuje podmínku (je ve správném kanále nebo obsahuje klíčové slovo), bot k ní přidá nastavené reakce. Klíčová slova nejsou citlivá na velikost písmen (tedy "POMOC" i "pomoc" fungují stejně).

Tato funkce je perfektní pro:
* **Kanály s pravidly**: Každá nová zpráva může být automaticky "odsouhlasena" ✅.
* **Automatickou podporu**: Při výskytu slova "problém" může bot přidat emoji 🛠️.
* **Hlasování**: U zpráv obsahujících klíčové slovo "návrh" může bot automaticky přidat 👍 a 👎.
* **Zábavné kanály**: Přidejte k diskusi spontánní reakce na oblíbená slova!

---

Doufáme, že vám tento modul pomůže s interaktivitou na vašem serveru! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.