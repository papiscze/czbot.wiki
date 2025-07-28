# Modul Narozeniny 🎉

Tato příručka vám pomůže pochopit, jak náš Discord bot **czbot** spravuje a oznamuje narozeniny členů na vašem serveru.

---

## Co modul narozenin dělá? 🥳

Modul narozenin umožňuje členům vašeho serveru nastavit si své datum narození. Bot poté automaticky oznámí jejich narozeniny v určeném kanálu, takže vaše komunita může oslavit své členy. Můžete si přizpůsobit zprávu a dokonce i GIFY, které se při oznámení použijí. 🎁

---

## Jaké údaje bot ukládá? 💾

Pro fungování modulu narozenin bot bezpečně ukládá následující data:

* **Discord ID uživatele:** Unikátní identifikátor každého uživatele, který si nastaví narozeniny.
* **Měsíc a Den narození:** Datum narození (bez roku), které je nezbytné pro správné oznámení narozenin.
* **Rok narození (volitelné):** Uživatelé mohou volitelně zadat i rok narození. Pokud je rok zadán, bot ho uloží a může být použit pro výpočet věku v oznámení. 🎂
* **ID serveru (Guild ID):** Unikátní identifikátor Discord serveru, na kterém je nastaven kanál pro oznámení narozenin.
* **ID kanálu (Channel ID):** ID textového kanálu na serveru, kam bot posílá narozeninová oznámení.
* **Vlastní zpráva pro přání (volitelné):** Text zprávy, kterou si administrátor serveru nastaví pro narozeninová oznámení.
* **URL adresy GIFů (volitelné):** Seznam URL adres GIFů, které si administrátor serveru nastaví. Bot z nich pak náhodně vybere jeden pro oznámení.

**Důležité:** Všechna shromažďovaná data jsou určena **výhradně** pro funkci narozeninových oznámení. Více informací o ochraně osobních údajů naleznete v našich [Zásadách ochrany osobních údajů](https://github.com/papiscze/czbot/wiki/GDPR). 🔒

---

## Jak nastavit a spravovat narozeniny? 🛠️

Modul narozenin používá skupinu příkazů `/birthday` pro snadnou správu.

### Pro uživatele: Nastavení a správa vlastních narozenin 👤

* **`/birthday set <měsíc> <den> [rok]`**
    * Nastaví vaše datum narození.
    * **Příklad:** `/birthday set 07 28` (pro 28. července) nebo `/birthday set 07 28 1990` (pro 28. července 1990).
    * Bot vás při nastavení upozorní na ukládání dat a vaše práva. ✅
* **`/birthday remove`**
    * Odstraní vaše nastavené narozeniny z databáze bota. Bot pak již nebude oznamovat vaše narozeniny. 👋
* **`/birthday list`**
    * Zobrazí vaše aktuálně nastavené narozeniny. 📝

### Pro administrátory: Nastavení a správa oznámení na serveru ⚙️

* **`/birthday setchannel <kanál> [zpráva] [URL_gifů]`**
    * Nastaví kanál pro oznámení narozenin na vašem serveru.
    * `**<kanál>**`: Textový kanál, kam bot bude posílat narozeninová oznámení (označte ho např. `#obecné`).
    * `**[zpráva]**` (volitelné): Vlastní text zprávy. Použijte `{user}` pro zmínku oslavence. Pokud zadáte `none`, použije se výchozí zpráva.
    * `**[URL_gifů]**` (volitelné): Čárkou oddělené URL adresy GIFů. Bot z nich bude náhodně vybírat. Pokud je prázdné nebo zadáte nic, použijí se výchozí GIFY.
    * **Příklad:** `/birthday setchannel #narozeniny Všechno nejlepší, {user}!`
    * **Příklad s GIFy:** `/birthday setchannel #oslavy Gratulujeme, {user}!, https://gif1.com/url, https://gif2.com/url`
* **`/birthday removechannel`**
    * Odstraní nastavení kanálu pro oznámení narozenin z databáze pro váš server. Bot pak již nebude na serveru oznamovat narozeniny. ❌
* **`/birthday listsettings`**
    * Zobrazí aktuální nastavení narozeninového modulu pro váš server (kanál, zprávu, vlastní GIFY). 📊

---

## Jak to funguje? 🤖

* Bot kontroluje narozeniny **jednou denně ve 12:00**. ⏰
* Pokud zjistí, že má některý člen narozeniny a tento člen ještě nebyl v aktuálním roce pozdraven, odešle zprávu do nastaveného kanálu. ✉️
* Všechny časy a data jsou zpracovány a zobrazeny v **Pražské časové zóně**. 🇨🇿

---

Doufáme, že se vám bude modul Narozeniny líbit a pomůže vám oslavovat vaši komunitu! 🎉🥳🎂