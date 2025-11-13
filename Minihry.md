# 🎉 Modul Minihry (Minigames)

Modul **Minihry** sdružuje sadu jednoduchých, ale zábavných her navržených k podpoře aktivity a interakce mezi členy serveru. Od perzistentních her až po rychlé interaktivní volby – tento modul je skvělý pro oživení komunity.

---

### ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Minihry** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru a v kanálech následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanály s aktivními hrami.
* **Posílat zprávy**: Bot potřebuje odesílat zprávy (výsledky, upozornění, chyby).
* **Používat externí emoji** / **Přidat reakce**: Pro reakce na zprávy (např. v Hádání čísel a Slovním řetězu).
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (např. `/hra`).
* **Spravovat zprávy** (`manage_messages`): **Doporučeno!** (Při budoucí implementaci hry Počítání by bylo klíčové pro mazání chybných zpráv). V současné implementaci se vyžaduje pro spuštění/zastavení Slovního řetězu.

---

## 🎮 Hry pod příkazem `/hra`

Tyto hry se spravují pod jednou skupinou příkazů `/hra`. Hry **Hádání čísel** a **Slovní řetěz** mohou mít na serveru aktivní **jen jednu instanci** (v jednom kanále).

### Základní použití: `/hra [jméno_hry] [akce]`

| Hra | Popis |
| :--- | :--- |
| **Kámen, Nůžky, Papír** (`/hra kamen`) | Hráč hraje proti botovi pomocí tlačítek. |
| **Hádání čísel** (`/hra cislo`) | Hráč hádá tajné číslo v zadaném rozsahu. |
| **Slovní řetěz** (`/hra fotbal`) | Perzistentní hra, kde hráči střídavě posílají slova, která navazují na poslední písmeno. |

### 1. Kámen, Nůžky, Papír: `/hra kamen` 🪨📄✂️

* **Použití:** `/hra kamen`
* **Mechanika:** Bot odešle embed s tlačítky. Hráč kliknutím vybere a bot okamžitě určí výsledek.
* **Pravidla:** Jednoduchá hra jeden na jednoho s botem. Hra je omezena časovým limitem.

---

### 2. Hádání čísel: `/hra cislo` 🔢

Tato hra vyžaduje explicitní spuštění a zastavení. Probíhá v jednom konkrétním kanále.

* **Spuštění:** `/hra cislo akce:start minimum:1 maximum:100`
    * (Volitelné) `minimum` a `maximum` definují hádací rozsah (max. do 10000).
* **Zastavení:** `/hra cislo akce:stop`
    * Zastaví hru a oznámí tajné číslo a počet pokusů.
* **Mechanika:** Uživatelé v kanále píší čísla. Bot dává zpětnou vazbu (`🔼` - vyšší, `🔽` - nižší) a dynamicky zobrazuje aktuální rozmezí.

---

### 3. Slovní řetěz: `/hra fotbal` 🐍

Perzistentní hra, která pokračuje i po restartu bota, dokud není explicitně zastavena. Spravovat (start/stop/reset) mohou jen uživatelé s oprávněním `Spravovat server` (`manage_guild`).

* **Spuštění:** `/hra fotbal action:start`
    * Spustí hru v kanále, odkud byl příkaz zadán.
* **Resetování:** `/hra fotbal action:reset`
    * Smaže aktuální slovo a začíná se od nuly, ale hra zůstane aktivní v kanále.
* **Zastavení:** `/hra fotbal action:stop`
    * Ukončí hru a smaže data z databáze.
* **Pravidla:**
    * Hráč nemůže napsat dvě slova za sebou.
    * Každé nové slovo musí začínat na poslední písmeno slova předchozího.
    * **ČESKÁ PRAVIDLA (Fallback):** Pokud poslední slovo končí na **problematický český znak** (např. *á, é, í, ó, ú, ý, ů, ě, ť, ď, ň*), další slovo musí začínat **předposledním písmenem** z předchozího slova. Bot okamžitě po tahu problematickým slovem odešle informaci, jakým písmenem se má pokračovat.