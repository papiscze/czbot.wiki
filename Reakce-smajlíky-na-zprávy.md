# 😄 Automatické reakce smajlíky v kanálech

Náš bot může automaticky přidávat vybrané smajlíky (reakce) ke každé nové zprávě v určitých kanálech. To je skvělý způsob, jak upozornit na důležité zprávy, nebo jen přidat trochu zábavy a interakce do specifických diskuzí.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce automatických reakcí správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět zprávy v kanálech.
* **Přidávat reakce**: Toto je **klíčové oprávnění** pro tuto funkci. Bez něj bot nemůže přidávat smajlíky ke zprávám.
* **Používat externí emoji**: Pokud plánujete používat vlastní smajlíky serveru (ne standardní Unicode smajlíky), bot musí mít toto oprávnění.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).

---

## 💡 Co umí modul automatických reakcí?

* **Automatické přidávání reakcí**: Bot automaticky přidá specifikované smajlíky ke **každé nové zprávě** odeslané v kanálech, které jste nastavili.
* **Více smajlíků na kanál**: Ke každému kanálu můžete přidat libovolný počet různých smajlíků.
* **Podpora vlastních smajlíků**: Můžete použít jak standardní Discord/Unicode smajlíky, tak i vlastní smajlíky vašeho serveru.
* **Jednoduchá správa**: Snadno přidávejte a odebírejte smajlíky z konkrétních kanálů.

---

## 🚀 Jak používat modul automatických reakcí?

Všechny příkazy pro správu automatických reakcí jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat tato nastavení.

### 1. Přidání reakce do kanálu: `/reactions add`

Tento příkaz přidá vybraný smajlík k automatickým reakcím v daném kanálu. Po nastavení bude bot automaticky přidávat tento smajlík ke všem **novým zprávám** v daném kanálu.

* **Jak použít:** Napište do chatu `/reactions add` a Discord vám nabídne pole k vyplnění:

    * `channel`: Vyberte **textový kanál**, do kterého chcete přidávat automatické reakce.
    * `emoji`: Zadejte **smajlík**, který chcete přidat.
        * **Standardní smajlíky:** Můžete přímo vložit Unicode smajlík (např. `👍`, `😂`).
        * **Vlastní smajlíky serveru:** Můžete vložit vlastní smajlík serveru (např. `<:custom_emoji:123456789012345678>`). Discord by měl automaticky přeformátovat vložený smajlík do správného tvaru ID.

* **Příklad (přidání palce nahoru do kanálu #diskuze):**
    ```
    /reactions add channel:#diskuze emoji:👍
    ```
* **Příklad (přidání vlastního smajlíku do kanálu #hlasovani):**
    ```
    /reactions add channel:#hlasovani emoji:<:ano:123456789012345678>
    ```
* **Co se stane:** Bot potvrdí, že reakce byla přidána do kanálu. Pokud už reakce v kanálu existuje, bot vás na to upozorní.

---

### 2. Odstranění reakce z kanálu: `/reactions remove`

Pokud už nechcete, aby bot automaticky přidával určitý smajlík ke zprávám v daném kanálu, použijte tento příkaz.

* **Jak použít:** Napište do chatu `/reactions remove` a zadejte:

    * `channel`: Vyberte **textový kanál**, ze kterého chcete reakci odstranit.
    * `emoji`: Zadejte **smajlík**, který chcete odstranit. Použijte stejný formát jako při přidávání.

* **Příklad (odebrání palce nahoru z kanálu #diskuze):**
    ```
    /reactions remove channel:#diskuze emoji:👍
    ```
* **Co se stane:** Bot potvrdí, že reakce byla odstraněna z kanálu. Pokud reakce nebyla nalezena, bot vás na to upozorní.

---

### Jak to funguje v praxi?

Jakmile nastavíte automatickou reakci pro kanál, bot bude **naslouchat všem novým zprávám** v tomto kanálu. Jakmile detekuje novou zprávu (která není od jiného bota), automaticky k ní přidá všechny nastavené reakce.

Tato funkce je perfektní pro:
* **Kanály s pravidly**: Každá nová zpráva může být automaticky "odsouhlasena" ✅.
* **Kanály s oznámeními**: Uživatelé mohou jednoduše reagovat na oznámení pomocí specifických smajlíků, aniž by museli klikat.
* **Zábavné kanály**: Přidejte k diskusi spontánní reakce!

---

Doufáme, že vám tento modul pomůže s interaktivitou na vašem serveru! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.