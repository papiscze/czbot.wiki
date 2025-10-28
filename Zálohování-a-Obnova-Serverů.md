# 💾 Zálohování a Obnova Serverů

Tento modul (Cog) umožňuje administrátorům vytvořit **šablonu struktury** celého Discord serveru. Jde o klíčový nástroj pro rychlou obnovu nastavení serveru v případě narušení (raidu), chybné konfigurace nebo při potřebě duplikovat strukturu komunity.

---

## ⚙️ Důležitá oprávnění bota

Pro správnou funkci musí mít bot na serveru maximální možná oprávnění. Doporučujeme mu udělit roli s oprávněním **Administrátor**, jelikož operace s kanály a rolemi jsou kritické. Minimální požadovaná oprávnění jsou:

* **Zobrazit kanály** a **Číst zprávy**
* **Spravovat role**: Pro uložení a vytvoření všech rolí.
* **Spravovat kanály**: Pro uložení a vytvoření všech kanálů a kategorií.
* **Používat příkazy aplikací**

---

## 💡 Co umí modul?

* **Záloha struktury**: Uloží detailní nastavení rolí, kanálů a kategorií serveru do JSON souboru na hostingu bota.
* **Obnova struktury**: Obnoví server podle uložené šablony, což je ideální pro opravu po závažném narušení.
* **Omezení Rate Limits**: Implementuje automatické pauzy (sleep) mezi vytvářením prvků, aby se zabránilo zablokování botem ze strany Discord API.
* **Prevence zneužití**: Příkaz pro obnovu je časově omezen a lze jej použít pouze **jednou za 24 hodin**, což zaručuje, že administrátor neprovede neúmyslně duplicitní či destruktivní operace.
* **Lokalizace**: Všechny zprávy jsou plně lokalizovány.

---

## 🚀 Jak modul používat?

Všechny příkazy jsou dostupné v rámci skupiny **`/backup`** a jsou určeny pouze pro uživatele s oprávněním **Administrátor**.

### 1. Vytvoření zálohy

* **Uložení struktury serveru**: `/backup save`
    * **Jak použít:** Napište `/backup save`.
    * **Co se uloží:** Názvy, oprávnění, barvy a nastavení všech **rolí** (kromě `@everyone`). Názvy, typy (text/hlas), kategorie a pozice všech **kanálů a kategorií**.
    * **Co se NEULOŽÍ:** Historie zpráv, seznam členů serveru (Membership), vlastní emoji, ikona serveru.
* **Příklad:**
    ```
    /backup save
    ```

### 2. Obnova ze zálohy

* **Obnovení struktury serveru**: `/backup restore`
    * **Jak použít:** Napište `/backup restore`.
    * **Upozornění:** Tento příkaz **NEODSTRANÍ** stávající kanály a role! Místo toho **PŘIDÁ** všechny prvky ze šablony. Pro čistou obnovu byste měli nejprve ručně smazat staré kanály a role.
    * **Časový limit:** Příkaz lze použít pouze **1x za 24 hodin** na server, aby se zabránilo přetížení API a neúmyslným změnám.
* **Příklad:**
    ```
    /backup restore
    ```

---

### Jak to funguje? 🤖

* **Ukládání dat**: Bot využívá Discord API k získání dat o rolích (včetně komplexních oprávnění, uložených jako velké číslo) a kanálech. Data jsou uložena v JSON souboru ve formátu `backup/servers/{guild_id}.json`.
* **Obnova dat**: Během obnovy bot čte JSON soubor a postupně vytváří role a kanály.
* **Prevence Rate Limits**: Po každé vytvořené roli a každém vytvořeném kanálu bot automaticky čeká **0.5 sekundy** (`asyncio.sleep(0.5)`) před odesláním dalšího požadavku na Discord. To je nezbytné pro zajištění plynulé a úspěšné operace, zejména na velkých serverech. ⚙️