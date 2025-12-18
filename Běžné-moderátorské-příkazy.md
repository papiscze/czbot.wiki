# 🛠️ Moderační příkazy

Tento modul poskytuje sadu **základních moderačních nástrojů** pro efektivní správu vašeho Discord serveru. Všechny moderační akce jsou automaticky logovány do databáze, což umožňuje snadný přehled a audit.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl modul správně fungovat, ujistěte se, že bot má na vašem Discord serveru následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat a číst zprávy.
* **Posílat zprávy**: Aby bot mohl odesílat odpovědi na příkazy a oznámení.
* **Spravovat zprávy**: Pro příkaz `/clear`.
* **Vykopnout členy**: Pro příkaz `/kick`.
* **Zabanovat členy**: Pro příkaz `/ban`.
* **Umlčet členy**: Pro příkaz `/mute` (nastavení timeoutu).
* **Zpomalení chatu**: Pro příkaz `/slowmode`.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Zasílat soukromé zprávy (DM)**: Pro upozornění uživatelů o moderačních akcích.
* **Měnit úroveň ověření**: Pro automatické zvýšení verifikační úrovně při detekci raidu.
* **Spravovat kanály**: Pro vytváření a úpravu dynamických hlasových kanálů se statistikami.

---

## 💡 Co moderační modul umí?

* **Umlčení (timeout)**: Dočasně umlčí uživatele na celém serveru.
* **Smazání zpráv**: Rychle smaže zadaný počet zpráv v kanále.
* **Varování**: Upozorní uživatele a zaznamená varování do databáze.
* **Vyhození (kick)**: Odstraní uživatele ze serveru.
* **Zabanování (ban)**: Trvale zabanuje uživatele ze serveru.
* **Logování akcí**: Všechny moderační akce (mute, warn, kick, ban) jsou automaticky zaznamenány do databáze pro přehled a audit.
* **Odkaz na logy**: Poskytne přímý odkaz na webovou stránku se záznamy o varováních (předpokládá se externí webová aplikace).
* **Raid Prevence**: Automaticky detekuje a reaguje na náhlý příliv nových členů.
* **Automatické odpovědi (reakce na klíčová slova)**: Bot automaticky odpoví předdefinovanou zprávou, pokud uživatel napíše klíčové slovo.
* **Dynamické kanály se statistikami**: Vytváří a automaticky aktualizuje hlasové kanály, které zobrazují různé statistiky o serveru.

---

## 🚀 Jak používat moderační příkazy?

Všechny moderační příkazy jsou určeny **pouze pro moderátory serveru**.

### a. Umlčení uživatele: `/mute`
Dočasně omezí schopnost uživatele komunikovat na serveru.

* **Jak použít:**
    ```
    /mute user:<@uživatel> duration:<délka> reason:<důvod (volitelné)> log_to_db:<ano/ne (volitelné)>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete umlčet.
    * `duration`: Délka umlčení (např. `30m` pro 30 minut, `2h` pro 2 hodiny, `7d` pro 7 dní). Podporované jednotky jsou `m` (minuty), `h` (hodiny), `d` (dny).
    * `reason` (volitelné): Důvod umlčení.
    * `log_to_db` (volitelné): Zda má být akce **zaznamenána do databáze** (ModLog). Výchozí je **`True`** (Ano).
* **Příklad:**
    ```
    /mute user:@JanNovak duration:2h reason:Spamování v #general log_to_db:True
    ```

### b. Skupina příkazů pro smazání zpráv: `/clear`
Rychle a přesně smaže zprávy v kanále. Tato skupina příkazů umožňuje moderátorům vybrat, jakým způsobem chtějí zprávy smazat.

#### Jak používat:
Všechny příkazy začínají prefixem `/clear`. Discord vám automaticky nabídne dostupné možnosti.

#### Příkazy:

1.  **`/clear pocet`**: Smaže zadaný počet nejnovějších zpráv.
    * **Jak použít:**
        ```
        /clear pocet množství:<počet_zpráv>
        ```
    * **Parametry:**
        * `množství`: Počet zpráv, které chcete smazat (číslo 1-100).
    * **Příklad:**
        ```
        /clear pocet množství:50
        ```

2.  **`/clear od_zpravy`**: Smaže zprávy až do zadané zprávy (všechny novější).
    * **Jak použít:**
        ```
        /clear od_zpravy id:<ID_zprávy>
        ```
    * **Parametry:**
        * `id`: ID zprávy. Všechny zprávy, které byly odeslány po této zprávě, budou smazány.
    * **Příklad:**
        ```
        /clear od_zpravy id:1405140734314545218
        ```

3.  **`/clear uzivatel`**: Smaže zprávy od konkrétního uživatele.
    * **Jak použít:**
        ```
        /clear uzivatel uživatel:<@uživatel> množství:<max_počet_prohledání>
        ```
    * **Parametry:**
        * `uživatel`: Uživatel, jehož zprávy se mají smazat.
        * `množství` (volitelné): Maximální počet zpráv, které se prohledají, aby se našly zprávy od daného uživatele (výchozí hodnota je 50).
        * `log_to_db` (volitelné): Zda má být akce **zaznamenána do databáze** (ModLog). Výchozí je **`True`** (Ano).
    * **Příklad:**
        ```
        /clear uzivatel uživatel:@JanNovak množství:200
        ```

### c. Varování uživatele: `/warn`
Upozorní uživatele a zaznamená varování.

* **Jak použít:**
    ```
    /warn user:<@uživatel> reason:<důvod> log_to_db:<ano/ne (volitelné)>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete varovat.
    * `reason`: Důvod varování.
    * `log_to_db` (volitelné): Zda má být akce **zaznamenána do databáze** (ModLog). Výchozí je **`True`** (Ano).
* **Příklad:**
    ```
    /warn user:@PetraDvorakova reason:Nevhodné chování log_to_db:False
    ```

### c1. Historie trestů: `/warns`
Zobrazí seznam trestů (varování, kicky, bany) uživatele z databáze.

* **Jak použít:**
    ```
    /warns user:<@uživatel> scope:<rozsah (volitelné)>
    ```
* **Parametry:**
    * `user`: Uživatel, jehož historii chcete prověřit.
    * `scope` (volitelné): Rozsah hledání záznamů. Možnosti: **Pouze tento server** nebo **Všechny servery (globální)**. Výchozí je hledání pouze na aktuálním serveru.
* **Příklad:**
    ```
    /warns user:@PetraDvorakova scope:Všechny servery (globální)
    ```

### d. Vyhození uživatele: `/kick`
Odstraní uživatele ze serveru. Uživatel se může vrátit, pokud má pozvánku.

* **Jak použít:**
    ```
    /kick member:<@uživatel> reason:<důvod (volitelné)> delete_messages_days:<počet dní (volitelné)> log_to_db:<ano/ne (volitelné)>
    ```
* **Parametry:**
    * `member`: Uživatel, kterého chcete vykopnout.
    * `reason` (volitelné): Důvod vyhození.
    * `delete_messages_days` (volitelné): Množství zpráv, které mají být smazány (0, 1, 2, 7 dní).
    * `log_to_db` (volitelné): Zda má být akce **zaznamenána do databáze** (ModLog). Výchozí je **`True`** (Ano).
* **Příklad:**
    ```
    /kick member:@MichalKadlec reason:Opakované porušování pravidel delete_messages_days:1 log_to_db:True
    ```

### e. Zabanování uživatele: `/ban`
Trvale zabanuje uživatele ze serveru. Zabanovaný uživatel se nemůže vrátit.

* **Jak použít:**
    ```
    /ban user:<@uživatel> reason:<důvod (volitelné)> delete_messages_days:<počet dní (volitelné)> is_crossban:<ano/ne (volitelné)> log_to_db:<ano/ne (volitelné)>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete zabanovat.
    * `reason` (volitelné): Důvod zabanování.
    * `delete_messages_days` (volitelné): Množství zpráv, které mají být smazány (0, 1, 2, 7 dní).
    * `is_crossban` (volitelné): Nastavit také globální crossban (upozorní partnery)?
    * `log_to_db` (volitelné): Zda má být akce **zaznamenána do databáze** (ModLog). Výchozí je **`True`** (Ano).
* **Příklad:**
    ```
    /ban user:@EvaProchazkova reason:Těžké porušení TOS delete_messages_days:7 is_crossban:True log_to_db:True
    ```

### f. Zpomalení chatu `/slowmode`

Tento příkaz umožňuje **moderátorům** nastavit nebo vypnout pomalý režim v textovém kanále. Pomalý režim omezuje, jak často mohou uživatelé posílat zprávy v daném kanále, což pomáhá předcházet spamu nebo rychlému toku zpráv.

#### Jak používat:

* **Příkaz:** `/slowmode`
* **Parametry:**
    * `seconds` (povinné): Zadejte **počet sekund**, po které musí uživatelé počkat mezi odesíláním zpráv.
        * Pro **vypnutí** pomalého režimu zadejte `0`.
        * Discord limit je 6 hodin, takže hodnota musí být mezi `0` a `21600` sekundami.

#### Příklady:

* **Nastavení pomalého režimu na 10 sekund:**
    ```
    /slowmode seconds:10
    ```
    (Uživatelé pak mohou posílat zprávy každých 10 sekund.)

* **Vypnutí pomalého režimu:**
    ```
    /slowmode seconds:0
    ```
    (Pomalý režim bude v kanále vypnut.)

---

### g. Automatické odpovědi na zprávy: `/autoodpoved`

Tato skupina příkazů umožňuje **moderátorům** nastavit, spravovat a zobrazit automatické odpovědi bota na specifická klíčová slova. Odpovědi fungují nezávisle na každém serveru.

#### Jak používat:

* **Skupina příkazů:** `/autoodpoved` (všechny podřízené příkazy začínají tímto prefixem)
* **Oprávnění:** Všechny příkazy v této skupině jsou dostupné **pouze pro moderátory serveru**.

#### Příkazy:

1.  **`/autoodpoved add`**: Přidá nebo aktualizuje automatickou odpověď na klíčové slovo.
    * **Jak použít:**
        ```
        /autoodpoved add keyword:<klíčové_slovo> response:<odpověď_bota>
        ```
    * **Parametry:**
        * `keyword`: **Klíčové slovo** (jedno slovo nebo fráze), na které bot reaguje pouze pokud je zpráva přesně toto slovo nebo fráze, bez dalších slov či uvozovek. Bot ignoruje zprávy, které obsahují klíčové slovo jako součást jiné věty.
        * `response`: **Zpráva**, kterou bot odešle jako odpověď.
    * **Příklad:**
        ```
        /autoodpoved add keyword:praha response:Hlavní město České republiky.
        ```
        (Pokud uživatel napíše "praha" nebo "PRAHA" nebo "miluji prahu", bot odpoví "Hlavní město České republiky.")

2.  **`/autoodpoved remove`**: Odebere existující automatickou odpověď.
    * **Jak použít:**
        ```
        /autoodpoved remove keyword:<klíčové_slovo>
        ```
    * **Parametry:**
        * `keyword`: **Klíčové slovo**, které chcete odebrat.
    * **Příklad:**
        ```
        /autoodpoved remove keyword:praha
        ```

3.  **`/autoodpoved list`**: Zobrazí seznam všech nastavených automatických odpovědí na daném serveru.
    * **Jak použít:**
        ```
        /autoodpoved list
        ```
    * **Co se stane:** Bot zobrazí embed se seznamem klíčových slov a jejich přiřazených odpovědí.

---

### **h. Správa DISBOARD Připomínek: `/bumpalert`**

Tento příkaz umožňuje moderátorům **plně spravovat** automatickou připomínku pro DISBOARD bump po uplynutí cooldownu. Umožňuje nastavit vlastní text připomínky, funkci zapnout, vypnout, nebo zobrazit aktuální stav.

#### **Příkaz: `/bumpalert <status> [text]`**

| Parametr | Typ | Povinný | Popis |
| :--- | :--- | :--- | :--- |
| **`status`** | Text | Ano | Primární akce, kterou chcete provést. Použijte: **`on`**, **`off`**, **`reset`**, nebo **`info`**. |
| **`text`** | Text | Ne | Volitelný text připomínky (max. 2000 znaků). Použije se pouze tehdy, pokud je `status` nastaven na **`on`** (pro uložení nového textu). |

#### **Použití**

| Akce | Příklad použití | Popis a výsledek |
| :--- | :--- | :--- |
| **Zobrazit stav** | `/bumpalert info` | Zobrazí, jestli je funkce **zapnutá** nebo **vypnutá** a jaký text se aktuálně použije. |
| **Zapnout funkci** | `/bumpalert on` | **Zapne** funkci (`disboard_bump = 1`) a ponechá **aktuálně uložený text** (nebo výchozí, pokud žádný není). |
| **Nastavit & Zapnout** | `/bumpalert on text: Nezapomeňte na bump! 🎉` | **Zapne** funkci a **uloží** zadaný text jako novou připomínku. |
| **Použít výchozí** | `/bumpalert reset` | **Zapne** funkci a **nastaví** standardní, výchozí text robota. |
| **Vypnout funkci** | `/bumpalert off` | **Vypne** funkci (`disboard_bump = 0`) a **vymaže** uložený vlastní text z databáze. |

---

### i. Správa kanálů se statistikami: `/statistiky`

Tato skupina příkazů umožňuje **moderátorům** nastavit dynamické hlasové kanály, jejichž název se bude automaticky aktualizovat s různými statistikami serveru.

> **⚠️ Důležité:** Aktualizace názvů kanálů se provádí automaticky každých **10 minut**. Změna v počtech členů nebo rolí se tak neprojeví okamžitě, ale s malým zpožděním.

#### Jak používat:

* **Skupina příkazů:** `/statistiky`
* **Oprávnění:** Všechny příkazy jsou dostupné **pouze pro moderátory serveru s oprávněním "Spravovat kanály"**.

#### Příkazy:

1.  **`/statistiky nastavit`**: Nastaví hlasový kanál, který bude zobrazovat vybranou statistiku.
    * **Jak použít:**
        ```
        /statistiky nastavit channel:<hlasový_kanál> action:<typ_statistiky> role:<role (volitelné)>
        ```
    * **Parametry:**
        * `channel`: **Hlasový kanál**, jehož název se bude dynamicky měnit.
        * `action`: **Typ statistiky**, kterou chcete zobrazit. Můžete vybrat z možností:
            * `Počet členů`: Zobrazí celkový počet členů na serveru.
            * `Počet botů`: Zobrazí celkový počet botů na serveru.
            * `Počet rolí`: Zobrazí celkový počet rolí na serveru.
            * `Počet lidí s rolí`: Zobrazí počet uživatelů s konkrétní rolí. Pokud vyberete tuto možnost, musíte vyplnit i parametr `role`.
        * `role` (volitelné): **Role**, jejíž počet členů se bude počítat. Tento parametr je povinný, pokud je `action` nastaveno na `Počet lidí s rolí`.
    * **Příklady:**
        ```
        /statistiky nastavit channel:👥-počet-členů action:Počet členů
        /statistiky nastavit channel:🤖-počet-botů action:Počet botů
        /statistiky nastavit channel:🏷️-moderátoři action:Počet lidí s rolí role:Moderátor
        ```

2.  **`/statistiky odstranit`**: Odstraní statistiku z daného hlasového kanálu. Kanál se vrátí do normálního stavu (bude odemčen a přestane se aktualizovat).
    * **Jak použít:**
        ```
        /statistiky odstranit channel:<hlasový_kanál>
        ```
    * **Parametry:**
        * `channel`: **Hlasový kanál**, ze kterého chcete statistiku odstranit.
    * **Příklad:**
        ```
        /statistiky odstranit channel:👥-počet-členů
        ```

---

## 🚨 Raid prevence

Tento modul slouží k **automatické detekci a reakci na potenciální útoky (raidy)** na váš Discord server, které se projevují náhlým nárůstem počtu nových členů.

---

### ⚙️ Jak funguje detekce raidu?

Raid prevence monitoruje **rychlost připojování nových uživatelů** na server. Máte k dispozici dva klíčové parametry pro nastavení citlivosti detekce:

* **`RAID_THRESHOLD`**: Definuje **počet uživatelů** (aktuálně: **20 uživatelů**), kteří se musí připojit.
* **`RAID_TIME_WINDOW`**: Určuje **časové okno v sekundách** (aktuálně: **30 sekund**), ve kterém je monitorován počet připojení.

**Detekce probíhá takto:** Pokud se během `RAID_TIME_WINDOW` sekund připojí `RAID_THRESHOLD` nebo více uživatelů, bot vyhodnotí situaci jako potenciální raid.

**Příklad:** S výchozím nastavením (10 uživatelů za 30 sekund) spustí bot alarm, pokud se 10 nebo více nových členů připojí na server během půl minuty.

---

### 🚀 Automatické akce při detekci raidu

Jakmile je raid detekován, bot automaticky provede následující kroky, aby ochránil váš server:

1.  **Upozornění moderátorů**:
    * Bot odešle **naléhavou zprávu s `@here` zmínkou** do kanálu, který je nastaven pro upozornění na raidy (pomocí příkazu `/raid setalertchannel`). Tato zpráva bude obsahovat embed s informacemi o detekovaném raidu a doporučenými akcemi.
    * **Důležité**: Pro správné fungování upozornění musí být nastaven **kanál pro raid upozornění**. Pokud není, bot nemůže upozornění odeslat.

2.  **Zvýšení verifikační úrovně serveru**:
    * Bot okamžitě změní **úroveň ověřování serveru na "Nejvyšší" (Highest)**. To znamená, že noví uživatelé, kteří se chtějí připojit, budou muset mít ověřené telefonní číslo na svém Discord účtu. Tím se výrazně omezí nával spamovacích botů a nově vytvořených účtů.
    * Bot poté odešle zprávu do kanálu pro raid upozornění (pokud je nastaven), že úroveň ověřování byla změněna.

---

### 🛠️ Jak používat příkazy pro Raid prevenci?

Příkazy pro správu raid prevence jsou určeny **pouze pro moderátory serveru**.

### a. Nastavení kanálu pro upozornění na raidy: `/raid setalertchannel`
Nastaví kanál, kam budou odesílána upozornění o detekovaných raidech.

* **Jak použít:**
    ```
    /raid setalertchannel channel:<#kanál>
    ```
* **Parametry:**
    * `channel`: Textový kanál, který chcete nastavit pro upozornění na raidy.
* **Příklad:**
    ```
    /raid setalertchannel channel:#mod-log
    ```

### b. Odstranění kanálu pro upozornění na raidy: `/raid removealertchannel`
Odstraní nastavený kanál pro upozornění na raidy. Po odstranění nebudou žádná upozornění o raidech zasílána.

* **Jak použít:**
    ```
    /raid removealertchannel
    ```

### c. Resetování módu detekce raidu: `/raid resetmode`

Pokud byl detekován raid a automatické akce byly spuštěny, bot přejde do stavu `raid_mode_active = True`. To zabrání opakovaným upozorněním na tentýž raid. Jakmile je situace pod kontrolou, **administrátor** musí tento mód ručně resetovat.

* **Jak použít:**
    ```
    /raid resetmode
    ```
* **Co se stane:**
    * Bot vynuluje interní sledování připojení a deaktivuje `raid_mode_active` flag.
    * Umožní tak detekci budoucích raidů.
    * **Důležité upozornění**: Tento příkaz **NEVRACÍ verifikační úroveň serveru** do původního stavu. Tu musí moderátoři nastavit zpět ručně přes nastavení serveru v Discordu, nebo pokud máte jiný příkaz pro správu verifikační úrovně.
* **Oprávnění:** Tento příkaz mohou použít **pouze uživatelé s oprávněním Administrátora**.