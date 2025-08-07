# ⏰ Pokročilé plánované zprávy

Náš bot nyní využívá pokročilý plánovací modul, který vám umožňuje vytvářet zprávy s mnohem větší flexibilitou, než dříve. Můžete nastavit jednorázové zprávy, zprávy opakující se v pevném intervalu, nebo dokonce použít komplexní CRON výrazy pro specifická časová pravidla.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce pokročilých plánovaných zpráv správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat, a také v rámci celého serveru:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět kanál, kam má posílat zprávy.
* **Posílat zprávy**: Aby bot mohl odesílat naplánované zprávy.
* **Vkládat odkazy**: Není přímo nutné pro tuto funkci, ale dobré mít pro celkovou funkčnost bota.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.

---

## 💡 Co umí pokročilý modul plánovaných zpráv?

* **Jednorázové plánování**: Naplánujte zprávu, která se odešle v přesně daný den a čas. Po odeslání se úloha automaticky smaže.
* **CRON plánování**: Naplánujte zprávy s maximální přesností a flexibilitou pomocí CRON výrazů. Můžete nastavit opakování na specifický den v měsíci, den v týdnu (např. každou první středu v měsíci) nebo přesný čas.
* **Intervalové plánování**: Nastavte zprávy, které se opakují po pevném časovém intervalu (např. každých 5 minut, 12 hodin, nebo 3 dny).
* **Jednoduchá správa**: Můžete snadno vypsat všechny naplánované zprávy a odstranit ty, které už nepotřebujete.
* **Dynamická oprávnění**: **Běžní uživatelé** spravují pouze své vlastní zprávy, zatímco **moderátoři** mají plnou kontrolu nad všemi naplánovanými zprávami na serveru.

---

## 🚀 Jak používat pokročilý modul plánovaných zpráv?

Všechny příkazy jsou sdruženy pod skupinou `/planzpravu` pro lepší přehlednost.

### 1. Naplánování nové zprávy: `/planzpravu`

Máte na výběr ze tří typů plánování: **JEDNORÁZOVÉ**, **CRON** a **INTERVAL**.

#### A. Naplánování jednorázové zprávy: `/planzpravu pridat_jednorazovou`

Tento příkaz slouží k nastavení zprávy, která se odešle pouze jednou v přesně daný čas. Je ideální pro připomenutí jednorázové události. Abyste se vyhnul chybám při zadávání, je čas rozdělen na **dvě samostatné položky**.

* **Jak použít:** Napište do chatu `/planzpravu pridat_jednorazovou` a vyplňte pole:
    * `datum`: Zadejte **datum** ve formátu **YYYY-MM-DD** (např. `2025-08-07`).
    * `cas`: Zadejte **čas** ve formátu **HH:MM** (např. `08:03`).
    * `channel`: Vyberte **textový kanál**, kam má být zpráva odeslána.
    * `zprava`: Zde zadejte **text zprávy**. Pro nový řádek použijte `|` (svislou čáru).

* **Příklad příkazu:**
    ```
    /planzpravu pridat_jednorazovou datum:2025-08-07 cas:08:03 channel:#oznameni zprava:Schůzka začíná v 08:03!
    ```
* **Co se stane:** Bot potvrdí naplánování jednorázové zprávy a zobrazí její unikátní **ID**. Po odeslání v určený čas bude úloha automaticky odstraněna.

---

#### B. Naplánování zprávy pomocí CRON výrazu: `/planzpravu pridat_cron`

Tento příkaz slouží k nastavení pokročilých plánů pro opakované zprávy pomocí CRON výrazů. Na rozdíl od jednorázové zprávy se tato úloha bude opakovat podle zadaného schématu, dokud ji ručně neodstraníte.

* **Jak použít:** Napište do chatu `/planzpravu pridat_cron` a vyplňte pole:
    * `cron_vyraz`: Zadejte **CRON výraz** (např. `0 12 * * 3#1`).
    * `channel`: Vyberte **textový kanál**, kam má být zpráva odeslána.
    * `zprava`: Zde zadejte **text zprávy**. Pro nový řádek použijte `|`.

* **Příklady CRON výrazů:**
    | Cron výraz          | Význam                                              |
    | :------------------ | :-------------------------------------------------- |
    | `0 10 * * *`        | **Každý den v 10:00.** |
    | `0 12 * * 1-5`      | **Každé pondělí až pátek ve 12:00.** |
    | `0 8 * * sun`       | **Každou neděli v 8:00.** (Místo `0` nebo `7` lze použít i `sun`) |
    | `*/15 * * * *`      | **Každých 15 minut.** |
    | `0 10 1 * *`        | **První den v každém měsíci v 10:00.** |
    | `0 10 1,15 * *`     | **1. a 15. den v každém měsíci v 10:00.** |
    | `0 12 * 10 3#1`     | **První středa v říjnu ve 12:00.** |
    
* **Příklad příkazu:**
    ```
    /planzpravu pridat_cron cron_vyraz:0 12 * * 3#1 channel:#obecny zprava:Dnes je první středa v měsíci!
    ```
* **Co se stane:** Bot potvrdí, že zpráva byla naplánována a zobrazí její unikátní **ID**.

---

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
        /planzpravu pridat_interval hodiny:12 channel:#obecny zprava:Poludnova zprava!
        ```
    * **Příklad 3 (jednou za 3 dny a 6 hodin):**
        ```
        /planzpravu pridat_interval dny:3 hodiny:6 channel:#obecny zprava:Opakovana zprava s delsim intervalem.
        ```

* **Co se stane:** Bot potvrdí naplánování zprávy s unikátním **ID**.

---

### 2. Výpis naplánovaných zpráv: `/planzpravu list`

Tento příkaz vám ukáže seznam všech naplánovaných zpráv na serveru.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /planzpravu list
    ```
* **Co se stane:**
    * **Běžní uživatelé** uvidí pouze zprávy, které sami naplánovali.
    * **Moderátoři** uvidí všechny naplánované zprávy na serveru.
    * U každé zprávy uvidíte její **ID**, autora a čas dalšího spuštění.

---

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

---

Věříme, že s tímto pokročilým modulem pro plánování zpráv bude správa serveru ještě efektivnější! Pokud narazíte na problémy, neváhejte se obrátit na podporu.