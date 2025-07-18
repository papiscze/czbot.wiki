# 📊 Modul Auditních Logů (AuditLogger)

Tento modul poskytuje komplexní systém auditování a logování akcí, které probíhají na vašem Discord serveru. Zaznamenává širokou škálu událostí, od změn zpráv a uživatelů, přes moderátorské akce, až po úpravy serveru a kanálů. Veškeré zaznamenané informace jsou přehledně odesílány do předem definovaných textových kanálů, což umožňuje administrátorům a moderátorům sledovat důležité dění na serveru.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `AuditLogger` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Zobrazit kanály** / **Číst zprávy**: Bot potřebuje vidět textové kanály, aby mohl do nich odesílat logy.
* **Odesílat zprávy**: Klíčové oprávnění pro posílání logovacích embed zpráv do nastavených kanálů.
* **Vložit odkazy** (`embed_links`): Nutné pro zobrazení zpráv ve formátu embedu, který je přehlednější.
* **Spravovat server** (`manage_guild`): Doporučeno pro přístup k auditním logům pro události jako banování/odbanování uživatelů, kde se zjišťuje moderátor a důvod akce. Bot potřebuje toto oprávnění, aby mohl číst Discord Audit Log.
* **Číst historii zpráv**: Potřebné pro logování smazaných a upravených zpráv (pokud je potřeba získat starý obsah).

**Důležité**: Pokud bot nemá potřebná oprávnění k odesílání zpráv do nastaveného logovacího kanálu, nebude schopen odesílat logy a v konzoli bota se může objevit chybová hláška `discord.Forbidden`.

---

## 💡 Co modul umí?

Modul `AuditLogger` dokáže logovat širokou škálu událostí. Pro každou událost si můžete nastavit **specifický textový kanál**, kam se budou logy odesílat, nebo ji úplně vypnout.

Zde je seznam podporovaných typů událostí:

* **Zprávy:**
    * 🗑️ **Smazané zprávy** (`message_delete`)
    * ✍️ **Upravené zprávy** (`message_edit`)
* **Uživatelé:**
    * 👋 **Připojení uživatele** (`member_join`)
    * 🚶 **Odchod uživatele** (`member_leave`)
    * 👤 **Úprava uživatele** (role/přezdívka) (`member_update`)
* **Hlasové kanály:**
    * 🎤 **Hlasové aktivity** (připojení, odpojení, přesun, ztlumení/odhlučnění) (`voice_state_update`)
* **Role:**
    * ✨ **Vytvoření role** (`role_create`)
    * 💥 **Smazání role** (`role_delete`)
* **Kanály:**
    * ➕ **Vytvoření kanálu** (`channel_create`)
    * ➖ **Smazání kanálu** (`channel_delete`)
    * ✏️ **Úprava kanálu** (`channel_update`)
* **Server:**
    * ⚙️ **Úprava serveru** (`guild_update`)
    * 😀 **Úprava emotikonů** (`emoji_update`)
* **Moderátorské akce:**
    * 🚫 **Zabanování uživatele** (`member_ban`)
    * ✅ **Odbanování uživatele** (`member_unban`)
* **Pozvánky:**
    * 📨 **Vytvoření pozvánky** (`invite_create`)
    * 🗑️ **Smazání pozvánky** (`invite_delete`)
* **Webhooky:**
    * 🔗 **Webhooky aktualizovány** (`webhooks_update`)
* **Fáze (Stage Channels):**
    * 🎙️ **Fáze vytvořena** (`stage_instance_create`)
    * ✖️ **Fáze smazána** (`stage_instance_delete`)
    * 📝 **Fáze upravena** (`stage_instance_update`)
* **Vlákna (Threads):**
    * 💬 **Vlákno vytvořeno** (`thread_create`)
    * ✏️ **Vlákno upraveno** (`thread_update`)
    * ❌ **Vlákno smazáno** (`thread_delete`)
* **Plánované události (Scheduled Events):**
    * 🗓️ **Událost vytvořena** (`scheduled_event_create`)
    * ✍️ **Událost upravena** (`scheduled_event_update`)
    * 🗑️ **Událost smazána** (`scheduled_event_delete`)

---

## 🧠 Jak modul funguje v pozadí?

1.  **Tabulka `audit_settings` v databázi**:
    * Modul používá MySQL databázi k uložení nastavení logovacích kanálů pro každý Discord server.
    * Tabulka `audit_settings` obsahuje `guild_id` (ID serveru) jako primární klíč a sloupce pro ID kanálů pro každou z výše uvedených událostí (např. `channel_message_delete`, `channel_member_ban` atd.). Dále obsahuje sloupec `audit_enabled`, který globálně zapíná/vypíná logování pro daný server.
    * Tato tabulka se **automaticky vytvoří** při prvním spuštění modulu, pokud ještě neexistuje, a **automaticky se aktualizuje** o nové sloupce, když jsou přidány nové typy událostí.
2.  **Sledování událostí Discord API**:
    * Bot se registruje jako "listener" na různé události, které jsou vysílány Discord API (např. `on_message_delete`, `on_member_ban`, `on_channel_create` atd.).
    * Když dojde k události, bot zkontroluje nastavení pro daný server v interní cache (nebo v databázi, pokud není v cache).
    * Pokud je globální auditování zapnuto (`audit_enabled = TRUE`) a pro konkrétní typ události je nastaven kanál, bot vytvoří přehledný **embed** s detaily události.
    * Tento embed je poté odeslán do nastaveného logovacího textového kanálu.
3.  **Audit Log Discordu (pro bans/unbans)**:
    * Pro některé události (např. `member_ban`, `member_unban`) bot aktivně načítá data z **Discord Audit Logu serveru**. To mu umožňuje získat dodatečné informace, jako je jméno moderátora, který akci provedl, a případný důvod. Pro tuto funkci potřebuje bot oprávnění `Spravovat server`.
4.  **Uživatelské rozhraní (UI)**:
    * Modul poskytuje interaktivní uživatelské rozhraní (UI) pomocí `discord.ui.View` a `discord.ui.Modal`, které umožňuje administrátorům snadno spravovat nastavení logování přímo na Discordu, bez nutnosti editace kódu.

---

## 🚀 Jak používat modul?

### 1. Inicializace a nastavení (pouze pro Moderátory/Adminy)

Použijte slash příkaz `/audit_nastaveni` k otevření interaktivního menu pro správu auditních logů.

* **Příkaz:**
    ```
    /audit_nastaveni
    ```
* **Jak použít:**
    1.  Zadejte `/audit_nastaveni` do libovolného textového kanálu na serveru.
    2.  Bot vám pošle **efemérní zprávu** (viditelnou jen pro vás) s přehledem aktuálních nastavení a interaktivními komponentami (rozbalovací menu a tlačítka).
* **Interaktivní menu:**
    * **1. Rozbalovací menu (Výběr kategorie):** Zde si nejprve vyberete **kategorii událostí**, kterou chcete nastavit (např. "Zprávy", "Uživatelé a Moderace", "Kanály"). Po výběru kategorie se zpřístupní druhé menu.
    * **2. Rozbalovací menu (Výběr události):** Po výběru kategorie se vám v tomto menu zobrazí **konkrétní typy událostí** patřící do vybrané kategorie (např. "Smazané zprávy", "Připojení uživatele"). Po výběru konkrétní události se aktivují tlačítka pro danou událost.
* **Tlačítka:**
    * **Zapnout / Změnit kanál**: Otevře se modalové okno, kam zadáte **název** nebo **ID** textového kanálu, kam se mají logy pro vybranou událost odesílat.
        * **Jak zadat kanál do modalu:** Zadejte buď celý název kanálu (např. `obecne-logy`) nebo jeho numerické ID (např. `123456789012345678`).
    * **Vypnout**: Vypne logování pro aktuálně vybraný typ události.
    * **Přepnout globální logování**: Přepne celkové logování pro server (zapnuto/vypnuto). Pokud je globální logování vypnuto, nebudou se odesílat žádné logy, bez ohledu na individuální nastavení kanálů.

### 2. Sledování logů

Po nastavení auditních kanálů bot automaticky začne odesílat logy pro vybrané události do určených kanálů. Všechny logy jsou odesílány ve formátu přehledných **embed zpráv**, které obsahují relevantní detaily k události (např. kdo, co, kdy, kde, jaké změny atd.).

Tímto způsobem získáte detailní přehled o dění na vašem Discord serveru a udržíte si kontrolu nad důležitými akcemi.

---