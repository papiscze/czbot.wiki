## 🎉 Modul Počítání

Modul **Počítání** umožňuje členům serveru zapojit se do jednoduché, ale zábavné hry, kde se střídají v psaní čísel v daném kanále. Cílem je dosáhnout co nejvyššího čísla. Tento modul je skvělým způsobem, jak podpořit aktivitu a interakci v komunitě.

---

### ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Počítání** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru a v kanálech následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanál, ve kterém probíhá počítání.
* **Spravovat zprávy** (`manage_messages`): **Klíčové oprávnění!** Bot potřebuje toto oprávnění, aby mohl mazat chybné zprávy (např. špatné číslo nebo zprávu od stejného uživatele dvakrát za sebou).
* **Posílat zprávy**: Bot potřebuje odesílat zprávy s upozorněním na chyby a s informacemi o resetu počítání.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (např. `/pocitani nastavit`).

---

### 💡 Co modul umí?

* **Start/Nastavení hry**: Umožňuje nastavit, ve kterém kanále bude hra probíhat, a spustit ji.
* **Automatická detekce chyb**:
    * **Špatné číslo**: Pokud uživatel napíše špatné číslo, bot zprávu smaže a upozorní na chybu.
    * **Dvojitý příspěvek**: Pokud se stejný uživatel pokusí poslat číslo dvakrát za sebou, bot zprávu smaže a hru restartuje.
* **Automatický restart**: Po každé chybě se počítání automaticky restartuje od čísla **1**.
* **Správa databáze**: Bot si automaticky pamatuje aktuální číslo, posledního uživatele a kanál pro každý server, aby hra pokračovala i po restartu bota.
* **Zrušení hry**: Umožňuje trvale zrušit hru a vymazat veškerá data pro daný server.

---

### 🚀 Jak používat modul?

Modul Počítání používá **slash příkazy** (`/`). Pro správu hry jsou tyto příkazy omezeny na uživatele s oprávněním `Spravovat zprávy` (`manage_messages`).

#### Základní použití: `/pocitani [podpříkaz]`

#### 1. Spuštění/Nastavení hry: `/pocitani nastavit` 🎯

Tento příkaz určí, ve kterém kanále bude probíhat počítací hra.

* **Příkaz:** `/pocitani nastavit`
* **Parametry:**
    * `channel` (povinné): Kanál, kde se má hra spustit.

* **Příklad:**
    * `/pocitani nastavit #pocitaci-kanal` (Spustí hru v kanále `#pocitaci-kanal`. Hra začíná od **1**.)

#### 2. Restartování hry: `/pocitani reset` 🔄

Tento příkaz okamžitě resetuje počítací hru zpět na číslo **1**.

* **Příkaz:** `/pocitani reset`
* **Parametry:** Žádné.

* **Příklad:**
    * `/pocitani reset` (Hra se resetuje a další číslo musí být **1**.)

#### 3. Zrušení hry: `/pocitani smazat` 🗑️

Tento příkaz trvale ukončí hru na serveru a smaže veškerá data z databáze. Hra už nebude v daném kanále fungovat, dokud ji znovu nespustíte.

* **Příkaz:** `/pocitani smazat`
* **Parametry:** Žádné.

* **Příklad:**
    * `/pocitani smazat` (Hra je zrušena a již nefunguje.)

#### 4. Zobrazení informací: `/pocitani info` ❓

Tento příkaz zobrazí aktuální stav hry (aktuální číslo a kanál, ve kterém se počítá).

* **Příkaz:** `/pocitani info`
* **Parametry:** Žádné.

* **Příklad:**
    * `/pocitani info` (Bot odpoví, např. "Počítání běží v kanálu `#pocitaci-kanal`. Aktuální číslo je **158**.")

---

### Chování a interakce:

* **Pravidla hry**: Uživatelé musí posílat zprávy obsahující pouze jedno číslo, které je o 1 vyšší než to poslední.
* **Oznámení chyb**: Pokud uživatel poruší pravidlo (napíše špatné číslo nebo dvakrát za sebou), bot **smaže zprávu** a pošle veřejnou zprávu, která informuje o chybě a restartu.
* **Nezúčastnění se**: Pokud uživatel pošle zprávu do počítacího kanálu, která není číslem, bot ji smaže a hra se restartuje.

---

Hodně štěstí! 🎮