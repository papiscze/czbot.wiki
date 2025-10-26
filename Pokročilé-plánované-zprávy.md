# ⏰ Pokročilé plánované zprávy

Náš bot nyní využívá pokročilý plánovací modul, který vám umožňuje vytvářet zprávy s mnohem větší flexibilitou než dříve. Můžete nastavit jednorázové zprávy, zprávy opakující se v pevném intervalu, nebo dokonce použít komplexní CRON výrazy pro specifická časová pravidla.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce pokročilých plánovaných zpráv správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat, a také v rámci celého serveru:

* **Číst zprávy / Zobrazit kanály** – bot musí mít přístup ke kanálu.
* **Posílat zprávy** – pro odesílání naplánovaných zpráv.
* **Vkládat odkazy** – volitelné, pro zajištění správného formátování.
* **Používat příkazy aplikací** – aby bot mohl reagovat na `/slash` příkazy.

---

## 💡 Co umí pokročilý modul plánovaných zpráv?

* **Jednorázové plánování** – zpráva se odešle pouze jednou a poté se úloha smaže.
* **CRON plánování** – zprávy se opakují podle CRON výrazu, např. každý pondělí, první středu v měsíci apod.
* **Intervalové plánování** – opakované zprávy po definovaném časovém intervalu (např. každých 5 minut, 12 hodin, nebo 3 dny).
* **Jednoduchá správa** – snadný výpis a odstranění naplánovaných zpráv.
* **Dynamická oprávnění** – běžní uživatelé spravují své vlastní zprávy, moderátoři mají plnou kontrolu nad všemi naplánovanými zprávami.

---

## 🚀 Jak používat pokročilý modul plánovaných zpráv?

Všechny příkazy jsou sdruženy pod skupinou `/planzpravu`.

### 1. Naplánování nové zprávy

Typy plánování: **JEDNORÁZOVÉ**, **CRON**, **INTERVAL**.

#### A. Jednorázová zpráva: `/planzpravu pridat_jednorazovou`

* **Popis:** Naplánuje zprávu, která se odešle jednou.
* **Parametry:**
  * `datum` – ve formátu **YYYY-MM-DD** (např. `2025-08-07`)
  * `cas` – ve formátu **HH:MM** (např. `08:03`)
  * `channel` – textový kanál, kam se má zpráva odeslat
  * `zprava` – text zprávy, nový řádek lze zadat pomocí `|`
* **Příklad:**
    ```
    /planzpravu pridat_jednorazovou datum:2025-08-07 cas:08:03 channel:#oznameni zprava:Schůzka začíná v 08:03!
    ```
* **Výsledek:** Bot potvrdí naplánování a zobrazí unikátní **ID**.

***

#### B. Naplánování zprávy pomocí CRON výrazu: `/planzpravu pridat_cron`

Tento příkaz slouží k nastavení pokročilých plánů pro opakované zprávy pomocí CRON výrazů. Na rozdíl od jednorázové zprávy se tato úloha bude opakovat podle zadaného schématu, dokud ji ručně neodstraníte.

**⚠️ Upozornění:** V námi používaném APScheduleru platí, že **pondělí = 0**, úterý = 1, středa = 2, čtvrtek = 3, pátek = 4, sobota = 5, neděle = 6.  

* **Online pomůcka pro tvorbu příkazu**: [na tomto odkazu](https://discord.com/channels/@me/1049389696872099840/1432089854757310705)
* **Jak použít:** Napište do chatu `/planzpravu pridat_cron` a vyplňte pole:
    * `cron_vyraz`: Zadejte **CRON výraz** (např. `0 12 * * 2` pro středu).
    * `channel`: Vyberte **textový kanál**, kam má být zpráva odeslána.
    * `zprava`: Zde zadejte **text zprávy**. Pro nový řádek použijte `|`.

| Den v týdnu | Číslo pro CRON |
| :--- | :--- |
| Pondělí | 0 |
| Úterý | 1 |
| Středa | 2 |
| Čtvrtek | 3 |
| Pátek | 4 |
| Sobota | 5 |
| Neděle | 6 |

* **Jak použít:** Napište do chatu `/planzpravu pridat_cron` a vyplňte pole:
    * `cron_vyraz`: Zadejte **CRON výraz** (např. `0 12 * * 2` pro středu).
    * `channel`: Vyberte **textový kanál**, kam má být zpráva odeslána.
    * `zprava`: Zde zadejte **text zprávy**. Pro nový řádek použijte `|`.

* **Příklady kompatibilních CRON výrazů:**
    | Cron výraz | Význam |
    | :--- | :--- |
    | `0 10 * * *` | každý den v 10:00 |
    | `0 12 * * 0-4` | každý pracovní den v 12:00 |
    | `0 8 * * 6` | každou neděli v 8:00 |
    | `*/15 * * * *` | každých 15 minut |
    | `0 10 1 * *` | první den v měsíci v 10:00 |
    | `0 10 1,15 * *` | 1. a 15. den v měsíci v 10:00 |
    | `59 11 1-7 * 2` | první středa v měsíci v 11:59 |
    | `0 12 * 10 2` | každá středa v říjnu ve 12:00 |

* **Příklad příkazu:**
    ```
    /planzpravu pridat_cron cron_vyraz:00 12 1-7 * 2 channel:#obecny zprava:Dnes je první středa v měsíci!
    ```
* **Co se stane:** Bot potvrdí, že zpráva byla naplánována a zobrazí její unikátní **ID**.

***

#### C. Naplánování zprávy pomocí intervalu: `/planzpravu pridat_interval`

Tento příkaz slouží k jednoduchému opakování zprávy po pevném časovém intervalu.

* **Jak použít:** Napište do chatu `/planzpravu pridat_interval` a vyplňte pole:
    * `dny`: Počet dní mezi odesláním (např. `2`).
    * `hodiny`: Počet hodin mezi odesláním (např. `12`).
    * `minuty`: Počet minut mezi odesláním (např. `30`).
    * `channel`: Vyberte **textový kanál**, kam má být zpráva odeslána.
    * `zprava`: Zde zadejte **text zprávy**. Pro nový řádek použijte `|`.

* **Příklady použití intervalů:**
    * **Příklad 1 (každých 5 minut):**
        ```
        /planzpravu pridat_interval minuty:5 channel:#obecny zprava:Tato zprava se opakuje kazdych 5 minut.
        ```
    * **Příklad 2 (každých 12 hodin):**
        ```
        /planzpravu pridat_interval hodiny:12 channel:#obecny zprava:Půlnoční zpráva!
        ```
    * **Příklad 3 (jednou za 3 dny a 6 hodin):**
        ```
        /planzpravu pridat_interval dny:3 hodiny:6 channel:#obecny zprava:Opakovaná zpráva s delším intervalem.
        ```

* **Co se stane:** Bot potvrdí naplánování zprávy s unikátním **ID**.

***

### 2. Výpis naplánovaných zpráv: `/planzpravu list`

Tento příkaz vám ukáže seznam všech naplánovaných zpráv na serveru.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /planzpravu list
    ```
* **Co se stane:**
    * **Běžní uživatelé** uvidí pouze zprávy, které sami naplánovali.
    * **Moderátoři** uvidí všechny naplánované zprávy na serveru.
    * U každé zprávy uvidíte její **ID**, autora, kanál, typ, obsah a čas dalšího spuštění.

***

### 3. Odstranění naplánované zprávy: `/planzpravu odebrat`

Pokud už nepotřebujete, aby se zpráva odesílala, můžete ji tímto příkazem odstranit.

* **Jak použít:** Napište do chatu `/planzpravu odebrat` a zadejte:
    * `job_id`: **ID naplánované zprávy**, kterou chcete odstranit. Toto ID získáte pomocí příkazu `/planzpravu list`.

* **Příklad:**
    ```
    /planzpravu odebrat job_id:abcdef12-3456-7890-abcd-ef1234567890
    ```
* **Co se stane:** Bot potvrdí, že zpráva s daným ID byla odstraněna.
    * **Důležité:** Zprávu může odstranit pouze její **autor** nebo **moderátor** serveru.

***

Věříme, že s tímto pokročilým modulem pro plánování zpráv bude správa serveru ještě efektivnější! Pokud narazíte na problémy, neváhejte se obrátit na podporu.