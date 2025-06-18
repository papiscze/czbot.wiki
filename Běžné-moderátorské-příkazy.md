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
* **Číst historii zpráv**: Pro příkaz `/logs`.
* **Zpomalení chatu**: Pro příkaz `/slowmode`
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Zasílat soukromé zprávy (DM)**: Pro upozornění uživatelů o moderačních akcích.

---

## 💡 Co moderační modul umí?

* **Umlčení (timeout)**: Dočasně umlčí uživatele na celém serveru.
* **Smazání zpráv**: Rychle smaže zadaný počet zpráv v kanále.
* **Varování**: Upozorní uživatele a zaznamená varování do databáze.
* **Vyhození (kick)**: Odstraní uživatele ze serveru.
* **Zabanování (ban)**: Trvale zabanuje uživatele ze serveru.
* **Logování akcí**: Všechny moderační akce (mute, warn, kick, ban) jsou automaticky zaznamenány do databáze pro přehled a audit.
* **Odkaz na logy**: Poskytne přímý odkaz na webovou stránku se záznamy o varováních (předpokládá se externí webová aplikace).

---

## 🚀 Jak používat moderační příkazy?

Všechny moderační příkazy jsou určeny **pouze pro moderátory serveru**.

### a. Umlčení uživatele: `/mute`
Dočasně omezí schopnost uživatele komunikovat na serveru.

* **Jak použít:**
    ```
    /mute user:<@uživatel> duration:<délka> reason:<důvod (volitelné)>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete umlčet.
    * `duration`: Délka umlčení (např. `30m` pro 30 minut, `2h` pro 2 hodiny, `7d` pro 7 dní). Podporované jednotky jsou `m` (minuty), `h` (hodiny), `d` (dny).
    * `reason` (volitelné): Důvod umlčení.
* **Příklad:**
    ```
    /mute user:@JanNovak duration:2h reason:Spamování v #general
    ```

### b. Smazání zpráv: `/clear`
Rychle smaže zadaný počet nejnovějších zpráv v kanále, kde je příkaz použit.

* **Jak použít:**
    ```
    /clear amount:<počet_zpráv>
    ```
* **Parametry:**
    * `amount`: Počet zpráv, které chcete smazat (číslo).
* **Příklad:**
    ```
    /clear amount:50
    ```

### c. Varování uživatele: `/warn`
Upozorní uživatele a zaznamená varování.

* **Jak použít:**
    ```
    /warn user:<@uživatel> reason:<důvod>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete varovat.
    * `reason`: Důvod varování.
* **Příklad:**
    ```
    /warn user:@PetraDvorakova reason:Nevhodné chování
    ```

### d. Vyhození uživatele: `/kick`
Odstraní uživatele ze serveru. Uživatel se může vrátit, pokud má pozvánku.

* **Jak použít:**
    ```
    /kick member:<@uživatel> reason:<důvod (volitelné)> delete_messages_days:<počet dní (volitelné)>
    ```
* **Parametry:**
    * `member`: Uživatel, kterého chcete vykopnout.
    * `reason` (volitelné): Důvod vyhození.
    * `delete_messages_days` (volitelné): Množství zpráv, které mají být smazány (0, 1, 2, 7 dní).
* **Příklad:**
    ```
    /kick member:@MichalKadlec reason:Opakované porušování pravidel delete_messages_days:1
    ```

### e. Zabanování uživatele: `/ban`
Trvale zabanuje uživatele ze serveru. Zabanovaný uživatel se nemůže vrátit.

* **Jak použít:**
    ```
    /ban user:<@uživatel> reason:<důvod (volitelné)> delete_messages_days:<počet dní (volitelné)>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete zabanovat.
    * `reason` (volitelné): Důvod zabanování.
    * `delete_messages_days` (volitelné): Množství zpráv, které mají být smazány (0, 1, 2, 7 dní).
* **Příklad:**
    ```
    /ban user:@EvaProchazkova reason:Těžké porušení TOS delete_messages_days:7
    ```

### f. Zobrazení posledních zpráv v kanálu: `/logs`
Zobrazí posledních 10 zpráv v kanálu, ve kterém je příkaz použit.

* **Jak použít:**
    ```
    /logs
    ```
* **Co se stane:** Bot vypíše posledních 10 zpráv s autorem a obsahem.

### g. Zobrazení odkazu na moderační logy: `/warns`
Poskytne odkaz na externí webovou stránku, kde jsou uloženy detailní záznamy o všech moderačních akcích.

* **Jak použít:**
    ```
    /warns
    ```
* **Co se stane:** Bot odešle odkaz na webovou stránku s moderačními logy. (Ujistěte se, že `base_url` je správně nastaveno v kódu bota, aby odkaz fungoval.)

### g. Zpomalení chatu `/slowmode`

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
