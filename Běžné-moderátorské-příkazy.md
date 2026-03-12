# 🛠️ Moderační příkazy

Tento modul poskytuje sadu **základních moderačních nástrojů** pro efektivní správu vašeho Discord serveru. Všechny moderační akce jsou automaticky logovány do databáze, což umožňuje snadný přehled a audit.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl modul správně fungovat, ujistěte se, že bot má na vašem Discord serveru následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat a číst zprávy.
* **Posílat zprávy**: Aby bot mohl odesílat odpovědi na příkazy a oznámení.
* **Spravovat zprávy**: Pro příkaz `/clear`.
* **Vykopnout členy**: Pro příkaz `/kick`.
* **Zabanovat členy**: Pro příkazy `/ban` a `/unban`.
* **Umlčet členy**: Pro příkazy `/mute` a `/unmute` (správa timeoutů).
* **Zpomalení chatu**: Pro příkaz `/slowmode`.
* **Spravovat kanály**: Pro příkazy `/lock`, `/unlock` a dynamické statistiky.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Zasílat soukromé zprávy (DM)**: Pro upozornění uživatelů o moderačních akcích.

---

## 💡 Co moderační modul umí?

* **Umlčení (timeout)**: Dočasně umlčí uživatele nebo mu přístup předčasně vrátí.
* **Smazání zpráv**: Rychle smaže zadaný počet zpráv v kanále podle různých filtrů.
* **Varování**: Upozorní uživatele a zaznamená varování do databáze.
* **Správa přístupu (Kick/Ban)**: Odstraní uživatele ze serveru s možností globálního crossbanu.
* **Zamykání kanálů**: Okamžitě uzavře kanál pro veřejnost v případě spamu nebo nepokojů.
* **Logování akcí**: Všechny akce jsou automaticky zaznamenány do databáze pro pozdější audit.
* **Raid Prevence**: Automaticky detekuje náhlý příliv uživatelů a zvýší zabezpečení serveru.
* **Dynamické statistiky**: Vytváří hlasové kanály s automaticky aktualizovanými počty členů/rolí.

---

## 🚀 Jak používat moderační příkazy?

Všechny moderační příkazy jsou určeny **pouze pro moderátory serveru**.

### a. Umlčení uživatele: `/mute` a `/unmute`
Dočasně omezí schopnost uživatele komunikovat na serveru.

* **`/mute`**: Nastaví timeout uživateli.
    * **Použití:** `/mute user:<@uživatel> duration:<délka> reason:<důvod> log_to_db:<True/False>`
    * **Příklad:** `/mute user:@JanNovak duration:2h reason:Spam`
* **`/unmute`**: Předčasně zruší aktivní timeout.
    * **Použití:** `/unmute user:<@uživatel> reason:<důvod>`
    * **Příklad:** `/unmute user:@JanNovak reason:Omluva v DM`

### b. Skupina příkazů pro smazání zpráv: `/clear`
Rychle a přesně smaže zprávy v kanále.
1.  **`/clear pocet`**: Smaže X nejnovějších zpráv (1-100).
2.  **`/clear od_zpravy`**: Smaže vše novější než zadané ID zprávy.
3.  **`/clear uzivatel`**: Smaže zprávy konkrétního uživatele v historii.

### c. Varování uživatele: `/warn` a `/warns`
* **`/warn`**: Uloží varování uživateli a pošle mu DM.
* **`/warns`**: Zobrazí historii trestů (varování, kicky, bany) z databáze (lokálně i globálně).

### d. Vyhození uživatele: `/kick`
Odstraní uživatele ze serveru. Uživatel se může vrátit, pokud má pozvánku.
* **Jak použít:** `/kick member:<@uživatel> reason:<důvod> delete_messages_days:<0-7>`

### e. Zabanování uživatele: `/ban` a `/unban`
Správa přístupu na server na úrovni ID.
* **`/ban`**: Trvale zabanuje uživatele s možností smazání zpráv a crossbanu.
    * **Parametry:** `user`, `reason`, `delete_messages_days`, `is_crossban`, `log_to_db`.
* **`/unban`**: Zruší ban konkrétnímu uživateli.
    * **Jak použít:** `/unban user_id:<ID_uživatele> reason:<důvod>`
    * **Důležité:** Protože uživatel není na serveru, je nutné zadat jeho číselné **ID**.

### e1. Dočasné zabanování uživatele: `/tempban`
Automatizovaná správa dočasných trestů s pevným datem vypršení.

* **`/tempban`**: Zabanuje uživatele na serveru, přičemž bot automaticky provede odbanování v nastavený den.
    * **Parametry:** `user`, `unban_date`, `reason`, `delete_messages_days`, `log_to_db`.
    * **Formát data:** Datum musí být zadáno ve formátu `DD.MM.YYYY` (např. `15.05.2026`).
    * **Jak to funguje:** Bot kontroluje databázi v hodinových intervalech. Uživatel je odbanován v první vlně kontrol poté, co nastane půlnoc nastaveného dne (00:00:00).
    * **Výhoda:** Na rozdíl od nativního Discord timeoutu (`/mute`), který je omezen na maximálně 28 dní, `/tempban` umožňuje nastavit trest na libovolně dlouhou dobu (měsíce i roky).

### e2. Kontrola stavu banu: `/checkban`
Nástroj pro rychlé prověření podrobností o trestu konkrétního uživatele.

* **`/checkban`**: Zobrazí detailní informace o banu uživatele z databáze a systémových záznamů.
    * **Parametry:** `user_id`
    * **Jak použít:** `/checkban user_id:312536409665699840`
    * **Funkcionalita:**
        * **Identifikace typu banu:** Bot rozpozná, zda se jedná o trvalý ban nebo o aktivní `/tempban`.
        * **Výpočet zbývajícího času:** U dočasných banů vypočítá a zobrazí přesný čas zbývající do vypršení trestu (dny, hodiny, minuty).
        * **Kontext trestu:** Zobrazí moderátora, který trest udělil, datum udělení a stanovený důvod.
    * **Důležité:** Jelikož zabanovaný uživatel již není členem serveru, příkaz vyžaduje zadání jeho číselného **ID**.

### f. Zamčení kanálu: `/lock` a `/unlock`
Rychlá kontrola nad kanálem v krizových situacích.
* **`/lock`**: Zakáže roli `@everyone` posílat zprávy do aktuálního kanálu.
    * **Použití:** `/lock reason:<důvod>`
* **`/unlock`**: Vrátí oprávnění k odesílání zpráv do původního stavu.
    * **Použití:** `/unlock reason:<důvod>`

### g. Zpomalení chatu: `/slowmode`
Nastaví cooldown mezi zprávami (0-6 hodin).
* **Příklad:** `/slowmode seconds:10` (pro vypnutí zadejte 0).

---

### h. Automatické odpovědi na zprávy: `/autoodpoved`
Správa reakcí bota na specifická klíčová slova.
* **`/autoodpoved add`**: Přidá nové klíčové slovo a odpověď.
* **`/autoodpoved remove`**: Odebere klíčové slovo.
* **`/autoodpoved list`**: Zobrazí seznam všech nastavených odpovědí.

---

### i. Správa DISBOARD Připomínek: `/bumpalert`
Automatické upozornění na možnost dalšího "bumpu" serveru.
* **Možnosti:** `on` (zapnout), `off` (vypnout), `reset` (výchozí text), `info` (aktuální stav).

---

### j. Správa kanálů se statistikami: `/statistiky`
Vytváří dynamické kanály s počty členů, botů nebo lidí s konkrétní rolí.
* **⚠️ Poznámka:** Statistiky se aktualizují automaticky každých **10 minut**.

---

## 🚨 Raid prevence
Systém pro ochranu serveru před hromadnými útoky botů.

* **Detekce:** Monitoruje rychlost připojování (např. 20 lidí za 30 sekund).
* **Akce:** Při raidu bot automaticky:
    1. Odešle `@here` upozornění do nastaveného kanálu.
    2. Zvýší verifikační úroveň serveru na **Nejvyšší** (vyžaduje telefon).
* **Příkazy:**
    * `/raid setalertchannel`: Nastaví kanál pro varování.
    * `/raid resetmode`: Deaktivuje raid alarm (pouze pro Administrátory).

---