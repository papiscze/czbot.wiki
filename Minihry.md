# 🎉 Modul Minihry (Minigames)

Modul **Minihry** sdružuje sadu jednoduchých, ale zábavných her navržených k podpoře aktivity a interakce mezi členy serveru. Od počítání čísel v řadě až po Slovní fotbálek – tento modul je skvělý pro oživení komunity.

---

### ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Minihry** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru a v kanálech následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanály s aktivními hrami.
* **Spravovat zprávy** (`manage_messages`): **Klíčové oprávnění pro Počítání!** Bot jej potřebuje k mazání chybných zpráv v rámci hry Počítání.
* **Posílat zprávy**: Bot potřebuje odesílat zprávy (výsledky, upozornění, chyby).
* **Používat externí emoji** / **Přidat reakce**: Pro reakce na zprávy (např. v Hádání čísel a Slovním fotbálku).
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (např. `/hra` a `/pocitani`).

---

## 🎲 Hra 1: Počítání (Counting Game)

Jednoduchá, ale návyková hra, kde se členové střídají v psaní čísel s cílem dosáhnout co nejvyššího čísla.

### 💡 Co modul Počítání umí?

* **Start/Nastavení hry**: Umožňuje nastavit, ve kterém kanále bude hra probíhat, a spustit ji.
* **Úprava pravidel**: Umožňuje upravit pravidla hry, aniž by se musela resetovat.
* **Přizpůsobitelné chybové akce**: Můžete si vybrat, zda se po chybě hra **restartuje** nebo se jen zobrazí **upozornění** a hra pokračuje.
* **Automatický restart**: Po každé chybě s akcí `reset` se počítání automaticky restartuje od čísla **1**.
* **Správa databáze**: Bot si pamatuje aktuální číslo, posledního uživatele a kanál.
* **Zrušení hry**: Umožňuje trvale zrušit hru a vymazat veškerá data pro daný server.

### 🚀 Jak používat Počítání?

Správu hry Počítání zajišťuje skupina příkazů `/pocitani`. Tyto příkazy jsou omezeny na uživatele s oprávněním `Spravovat zprávy` (`manage_messages`).

#### Základní použití: `/pocitani [podpříkaz]`

| Podpříkaz | Popis | Omezení |
| :--- | :--- | :--- |
| **`/pocitani nastavit`** | Určí kanál a nastaví pravidla pro novou hru. | `manage_messages` |
| **`/pocitani edit`** | Změní pravidla hry (akce při chybách) bez resetování čísla. | `manage_messages` |
| **`/pocitani reset`** | Okamžitě resetuje počítání zpět na číslo **1**. | `manage_messages` |
| **`/pocitani smazat`** | Trvale ukončí hru na serveru a smaže data. | `manage_messages` |
| **`/pocitani info`** | Zobrazí aktuální stav hry (číslo, kanál, pravidla). | Všichni |

#### Podrobnější parametry pro Nastavení/Editaci:

| Parametr | Typ chyby | Dostupné akce | Doporučená volba |
| :--- | :--- | :--- | :--- |
| `wrong_number_action` | Špatné číslo (např. napsání 5 po 3) | `reset`, `upozornění`, `ignorovat` | **reset** |
| `double_post_action` | Dvojitý příspěvek (dvakrát za sebou) | `reset`, `upozornění` | **reset** |
| `non_number_action` | Ne-číselná zpráva (text, emoji) | `reset`, `upozornění`, `ignorovat` | **ignorovat** |

**Příklad:**
* `/pocitani nastavit channel:#pocitaci-kanal wrong_number_action:upozornění non_number_action:ignorovat`

---

## 🎮 Hra 2, 3 a 4: Rychlé hry

Tyto hry se spravují pod jednou skupinou příkazů `/hra`. Můžou běžet **současně** s Počítáním, ale **Hádání čísel** a **Slovní fotbal** mohou mít na serveru aktivní **jen jednu instanci** (v jednom kanále).

### Základní použití: `/hra [jméno_hry] [akce]`

| Hra | Popis |
| :--- | :--- |
| **Kámen, Nůžky, Papír** (`/hra kamen`) | Hráč hraje proti botovi pomocí tlačítek. |
| **Hádání čísel** (`/hra cislo`) | Hráč hádá tajné číslo v zadaném rozsahu. |
| **Slovní fotbal** (`/hra fotbal`) | Perzistentní hra, kde hráči střídavě posílají slova, která začínají na poslední písmeno předchozího slova. |

### 1. Kámen, Nůžky, Papír: `/hra kamen` 🪨📄✂️

* **Použití:** `/hra kamen`
* **Mechanika:** Bot odešle embed s tlačítky. Hráč kliknutím vybere a bot okamžitě určí výsledek.
* **Pravidla:** Jednoduchá hra jeden na jednoho s botem.

### 2. Hádání čísel: `/hra cislo` 🔢

Tato hra vyžaduje explicitní spuštění a zastavení. Probíhá v jednom konkrétním kanále.

* **Spuštění:** `/hra cislo akce:start minimum:1 maximum:100`
    * (Volitelné) `minimum` a `maximum` definují hádací rozsah.
* **Zastavení:** `/hra cislo akce:stop`
    * Zastaví hru a oznámí tajné číslo a počet pokusů.
* **Mechanika:** Uživatelé v kanále píší čísla. Bot dává zpětnou vazbu (`🔼` - vyšší, `🔽` - nižší) a dynamicky zobrazuje aktuální rozmezí.

### 3. Slovní fotbálek: `/hra fotbal` 🐍

Perzistentní hra, která pokračuje i po restartu bota, dokud není explicitně zastavena. Spravovat (start/stop/reset) mohou jen uživatelé s oprávněním `Spravovat server`.

* **Spuštění:** `/hra fotbal action:start` (Spustí hru v kanále, odkud byl příkaz zadán.)
* **Resetování:** `/hra fotbal action:reset` (Smaže aktuální slovo a začíná se od nuly, ale hra zůstane aktivní v kanále.)
* **Zastavení:** `/hra fotbal action:stop` (Ukončí hru a smaže data z databáze.)
* **Pravidla:**
    * Hráč nemůže napsat dvě slova za sebou.
    * Každé nové slovo musí začínat na poslední písmeno slova předchozího.
    * **ČESKÁ PRAVIDLA (Fallback):** Pokud poslední slovo končí na **problematický český znak** (např. *á, é, í, ó, ú, ý, ů, ě, ť, ď, ň*), další slovo musí začínat **předposledním písmenem** z předchozího slova. Bot okamžitě po tahu problematickým slovem odešle informaci, jakým písmenem se má pokračovat.

---

Šťastnou hru! 🎮