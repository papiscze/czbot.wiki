# 🎉 Automatické oznámení narozenin

Tento modul umožňuje uživatelům nastavit si své narozeniny a automaticky posílat přání do předem určeného kanálu na serveru. Je to skvělý způsob, jak si udržet dobrou náladu a nezapomenout na významné dny vašich členů.

---

## ⚙️ Důležitá oprávnění bota

Aby modul mohl správně fungovat, potřebuje bot na vašem serveru určitá **oprávnění**. Ujistěte se, že bot má v příslušných kanálech následující oprávnění:

* **Číst zprávy** a **Zobrazit kanály**
* **Odesílat zprávy**: Pro posílání oznámení o narozeninách.
* **Spravovat kanály**: Toto je nutné oprávnění pro moderátory k nastavení a správě modulu.
* **Používat příkazy aplikací**

---

## 💡 Co umí modul?

* **Nastavení narozenin**: Uživatelé si mohou snadno nastavit své narozeniny (den, měsíc a volitelně rok).
* **Automatické oznámení**: Bot denně kontroluje všechny uložené narozeniny a v den narozenin automaticky pošle přání do nastaveného kanálu.
* **Přizpůsobitelné oznámení**: Moderátoři mohou nastavit vlastní zprávu a přidat seznam URL adres GIFů, ze kterých se bude náhodně vybírat.
* **Soukromí (GDPR)**: Při ukládání dat je uživatel informován o účelu a možnosti smazání svých údajů.
* **Jednoduchá správa**: Snadno přidávejte, odebírejte a kontrolujte nastavení serveru pomocí lomítkových příkazů.
* **Prevence duplicit**: Bot zajistí, že přání k narozeninám bude odesláno pouze jednou ročně.

---

## 🚀 Jak modul používat?

Všechny příkazy jsou rozděleny do dvou skupin: pro uživatele a pro moderátory.

### 1. Pro uživatele (nastavení vlastních narozenin)

* **Nastavení narozenin**: `/birthday set`
    * **Jak použít:** Napište `/birthday set` a vyplňte pole:
        * `month`: Měsíc narození (1-12).
        * `day`: Den narození (1-31).
        * `year` (volitelné): Rok narození, pro výpočet věku.
    * **Příklad:**
        ```
        /birthday set month:7 day:28 year:1990
        ```
* **Odstranění narozenin**: `/birthday remove`
    * **Jak použít:** Napište `/birthday remove`
    * **Příklad:**
        ```
        /birthday remove
        ```
* **Zobrazení narozenin**: `/birthday list`
    * **Jak použít:** Napište `/birthday list`
    * **Příklad:**
        ```
        /birthday list
        ```

### 2. Pro moderátory (nastavení serveru)

* **Nastavení oznámení**: `/birthday setchannel`
    * **Jak použít:** Napište `/birthday setchannel` a vyplňte pole:
        * `channel`: Vyberte **textový kanál**, kam se budou posílat oznámení.
        * `greeting_message` (volitelné): Vlastní zpráva. Použijte `{user}` pro zmínku uživatele. Pro výchozí zprávu zadejte `none`.
        * `gif_urls` (volitelné): Seznam URL adres GIFů oddělených čárkou. Pro výchozí GIFy nechte prázdné.
    * **Příklad:**
        ```
        /birthday setchannel channel:#oznámení greeting_message:Všechno nejlepší k narozeninám, {user}! gif_urls:[https://prvni.gif](https://prvni.gif),[https://druhy.gif](https://druhy.gif)
        ```
* **Odebrání nastavení**: `/birthday removechannel`
    * **Jak použít:** Napište `/birthday removechannel`
    * **Příklad:**
        ```
        /birthday removechannel
        ```
* **Zobrazení nastavení**: `/birthday listsettings`
    * **Jak použít:** Napište `/birthday listsettings`
    * **Příklad:**
        ```
        /birthday listsettings
        ```

---

### Jak to funguje? 🤖

* Bot kontroluje narozeniny jednou denně ve **12:00**. ⏰
* Pokud zjistí, že má některý člen narozeniny a tento člen ještě nebyl v aktuálním roce pozdraven, odešle zprávu do nastaveného kanálu. ✉️
* Všechny časy a data jsou zpracovány a zobrazeny v **Pražské časové zóně**. 🇨🇿
* Doufáme, že se vám bude modul Narozeniny líbit a pomůže vám oslavovat vaši komunitu! 🎉🥳🎂