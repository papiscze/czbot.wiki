## 🎉 Modul Počítání

Modul **Počítání** umožňuje členům serveru zapojit se do jednoduché, ale zábavné hry, kde se střídají v psaní čísel v daném kanále. Cílem je dosáhnout co nejvyššího čísla. Tento modul je skvělým způsobem, jak podpořit aktivitu a interakci v komunitě.

---

### ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Počítání** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru a v kanálech následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanál, ve kterém probíhá počítání.
* **Spravovat zprávy** (`manage_messages`): **Klíčové oprávnění!** Bot potřebuje toto oprávnění, aby mohl mazat chybné zprávy (např. špatné číslo, ne-číselné zprávy nebo zprávu od stejného uživatele dvakrát za sebou).
* **Posílat zprávy**: Bot potřebuje odesílat zprávy s upozorněním na chyby a s informacemi o resetu počítání.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (např. `/pocitani nastavit`).

---

### 💡 Co modul umí?

* **Start/Nastavení hry**: Umožňuje nastavit, ve kterém kanále bude hra probíhat, a spustit ji.
* **Úprava pravidel**: Umožňuje upravit pravidla hry, aniž by se musela resetovat.
* **Přizpůsobitelné chybové akce**:
    * **Akce pro špatné číslo**: Můžete si vybrat, zda se po špatném čísle hra **restartuje** nebo se jen zobrazí **upozornění** a hra pokračuje.
    * **Akce pro dvojitý příspěvek**: Můžete si vybrat, zda se po příspěvku od stejného uživatele dvakrát za sebou hra **restartuje** nebo se zobrazí jen **upozornění**.
    * **Akce pro ne-číselný příspěvek**: Můžete si vybrat, zda se hra po ne-číselné zprávě **restartuje**, zobrazí **upozornění** nebo se zpráva **ignoruje**.
* **Automatický restart**: Po každé chybě, kde je zvolena akce `reset`, se počítání automaticky restartuje od čísla **1**.
* **Správa databáze**: Bot si automaticky pamatuje aktuální číslo, posledního uživatele a kanál pro každý server, aby hra pokračovala i po restartu bota.
* **Zrušení hry**: Umožňuje trvale zrušit hru a vymazat veškerá data pro daný server.

---

### 🚀 Jak používat modul?

Modul Počítání používá **slash příkazy** (`/`). Pro správu hry jsou tyto příkazy omezeny na uživatele s oprávněním `Spravovat zprávy` (`manage_messages`).

#### Základní použití: `/pocitani [podpříkaz]`

#### 1. Spuštění/Nastavení hry: `/pocitani nastavit` 🎯

Tento příkaz určí, ve kterém kanále bude probíhat počítací hra a jaká budou pravidla pro chyby.

* **Příkaz:** `/pocitani nastavit`
* **Parametry:**
    * `channel` (povinné): Kanál, kde se má hra spustit.
    * `wrong_number_action` (volitelné): Akce při napsání špatného čísla.
        * `reset`: Hra se restartuje.
        * `upozornění`: Hra pokračuje, ale s varováním.
        * `ignorovat`: Zpráva se nechá, nic se nestane.
    * `double_post_action` (volitelné): Akce při poslání dvou zpráv za sebou.
        * `reset`: Hra se restartuje.
        * `upozornění`: Hra pokračuje, ale s varováním.
    * `non_number_action` (volitelné): Akce při napsání ne-číselné zprávy.
        * `reset`: Hra se restartuje.
        * `upozornění`: Zobrazí se varování, ale hra pokračuje.
        * `ignorovat`: Zpráva se nechá, nic se nestane.

* **Příklady:**
    * `/pocitani nastavit #pocitaci-kanal` (Spustí hru v kanále `#pocitaci-kanal` s výchozími pravidly - `reset` pro všechny chyby).
    * `/pocitani nastavit channel:#pocitaci-kanal wrong_number_action:upozornění non_number_action:ignorovat` (Špatná čísla hru nerestartují a ne-číselné zprávy se ignorují).

#### 2. Úprava pravidel: `/pocitani edit` 🖊️

Tento příkaz umožňuje změnit pravidla hry, aniž by se resetovalo aktuální číslo.

* **Příkaz:** `/pocitani edit`
* **Parametry:**
    * `wrong_number_action` (volitelné): Akce při napsání špatného čísla.
        * `reset`, `upozornění`, `ignorovat`
    * `double_post_action` (volitelné): Akce při poslání dvou zpráv za sebou.
        * `reset`, `upozornění`
    * `non_number_action` (volitelné): Akce při napsání ne-číselné zprávy.
        * `reset`, `upozornění`, `ignorovat`

* **Příklady:**
    * `/pocitani edit wrong_number_action:upozornění` (Změní pravidlo pro špatná čísla na `upozornění`, ostatní pravidla zůstanou stejná).
    * `/pocitani edit double_post_action:upozornění non_number_action:reset` (Upraví pravidla pro obě chyby najednou).

#### 3. Restartování hry: `/pocitani reset` 🔄

Tento příkaz okamžitě resetuje počítací hru zpět na číslo **1**.

* **Příkaz:** `/pocitani reset`
* **Parametry:** Žádné.

* **Příklad:**
    * `/pocitani reset` (Hra se resetuje a další číslo musí být **1**.)

#### 4. Zrušení hry: `/pocitani smazat` 🗑️

Tento příkaz trvale ukončí hru na serveru a smaže veškerá data z databáze. Hra už nebude v daném kanále fungovat, dokud ji znovu nespustíte.

* **Příkaz:** `/pocitani smazat`
* **Parametry:** Žádné.

* **Příklad:**
    * `/pocitani smazat` (Hra je zrušena a již nefunguje.)

#### 5. Zobrazení informací: `/pocitani info` ❓

Tento příkaz zobrazí aktuální stav hry (aktuální číslo a kanál, ve kterém se počítá) a také aktuálně nastavená pravidla.

* **Příkaz:** `/pocitani info`
* **Parametry:** Žádné.

* **Příklad:**
    * `/pocitani info` (Bot odpoví, např. "Počítání běží v kanálu `#pocitaci-kanal`. Aktuální číslo je **158**.\n\nPravidla chyb: 'Špatné číslo' -> **reset**, 'Dvojitá zpráva' -> **upozornění**, 'Ne-číselná zpráva' -> **upozornění**.")

---

### Chování a interakce:

* **Pravidla hry**: Uživatelé musí posílat zprávy obsahující pouze jedno číslo, které je o 1 vyšší než to poslední.
* **Oznámení chyb**: Pokud uživatel poruší pravidlo, bot zareaguje podle nastavených pravidel pro daný typ chyby.
* **Automatické akce**: Všechny akce, které mají za následek smazání zprávy nebo resetování hry, se provedou automaticky.

---

Šťastnou hru! 🎮