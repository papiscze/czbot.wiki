# 📢 Automatické publikování zpráv z kanálů oznámení

Tento modul vám umožňuje automaticky **zveřejňovat (publish)** zprávy z vybraných Discord **kanálů oznámení**. Když je zpráva zveřejněna, může být automaticky šířena na jiné servery, které váš kanál sledují. To je ideální pro důležité novinky a aktualizace, které chcete rychle rozšířit.

---

## ⚙️ Důležitá oprávnění bota

Aby modul mohl správně fungovat, potřebuje bot na vašem serveru určitá **oprávnění**. Ujistěte se, že bot má v příslušných kanálech následující oprávnění:

* **Číst zprávy** a **Zobrazit kanály**
* **Spravovat kanály** nebo **Publikovat zprávy**
* **Používat příkazy aplikací**

---

## 💡 Co umí modul?

* **Automatické zveřejňování**: Bot automaticky zveřejní nové zprávy v kanálech, které sleduje.
* **Flexibilní nastavení**: Můžete si vybrat, zda chcete publikovat pouze zprávy od uživatelů, nebo i od ostatních botů (např. z RSS feedů).
* **Jednoduchá správa**: Snadno přidávejte, odebírejte a kontrolujte sledované kanály pomocí lomítkových příkazů.

---

## 🚀 Jak modul používat?

Všechny příkazy pro správu automatického publikování jsou dostupné **pouze moderátorům serveru**.

### 1. Přidání kanálu: `/autopublish add`

Tento příkaz přidá kanál do seznamu pro automatické publikování. Můžete si také vybrat, zda se mají publikovat i zprávy od botů.

* **Jak použít:** Napište `/autopublish add` a vyplňte pole:
    * `channel`: Vyberte **kanál oznámení**, který chcete přidat.
    * `publish_bots` (volitelné): Zvolte, zda se mají publikovat:
        * `Pouze zprávy od uživatelů` (výchozí)
        * `Všechny zprávy (včetně botů)`

* **Příklad (pouze od uživatelů):**
    ```
    /autopublish add channel:#novinky publish_bots:Pouze zprávy od uživatelů
    ```
* **Příklad (včetně botů):**
    ```
    /autopublish add channel:#rss-novinky publish_bots:Všechny zprávy (včetně botů)
    ```

### 2. Odebrání kanálu: `/autopublish remove`

Použijte tento příkaz, pokud chcete přestat automaticky publikovat zprávy z určitého kanálu.

* **Jak použít:** Napište `/autopublish remove` a zadejte:
    * `channel`: Vyberte **kanál**, který chcete odebrat.

* **Příklad:**
    ```
    /autopublish remove channel:#staré-oznámení
    ```

### 3. Zobrazení seznamu kanálů: `/autopublish list`

Tento příkaz vám zobrazí seznam všech kanálů, které jsou nastaveny pro automatické publikování, včetně jejich specifického nastavení pro zprávy od botů.

* **Jak použít:** Napište:
    ```
    /autopublish list
    ```

---

### Jak to funguje v praxi?

Jakmile je kanál přidán do seznamu (`/autopublish add`), bot bude **naslouchat všem novým zprávám** v tomto kanálu.

* Pokud je zpráva od **uživatele**, bot ji vždy publikuje.
* Pokud je zpráva od **bota**, bot ji publikuje jen v případě, že jste při přidávání kanálu zvolili možnost `Všechny zprávy (včetně botů)`.

Pokud má bot správná oprávnění a kanál je kanál oznámení, zpráva se objeví jako "Zveřejněná" a bude dostupná pro sledování jinými servery.