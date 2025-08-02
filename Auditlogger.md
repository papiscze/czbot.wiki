# 🤖 Discord Audit Logger Modul

Tento modul slouží k detailnímu logování různých událostí, které se dějí na vašem Discord serveru. Poskytuje přehledné záznamy o změnách zpráv, uživatelů, rolí, kanálů a dalších důležitých akcí, což pomáhá udržovat pořádek a sledovat dění na serveru.

---

## 💡 Co modul umí?

Modul dokáže logovat širokou škálu událostí, rozdělených do kategorií pro lepší přehlednost:

### Události zpráv
* 🗑️ **Smazané zprávy** (`message_delete`): Loguje smazané zprávy s jejich obsahem, autorem a kanálem.
* ✍️ **Upravené zprávy** (`message_edit`): Zaznamenává úpravy zpráv, včetně původního a nového obsahu, autora a kanálu.

### Události uživatelů a moderace
* 👋 **Připojení uživatele** (`member_join`): Loguje nové členy, kteří se připojili na server.
* 🚶 **Odchod uživatele** (`member_leave`): Zaznamenává členy, kteří opustili server.
* 👤 **Úprava uživatele** (role/nick) (`member_update`): Sleduje změny přezdívek a rolí uživatelů.
* 🚫 **Zabanování uživatele** (`member_ban`): Loguje zabanování uživatele, včetně moderátora a důvodu.
* ✅ **Odbanování uživatele** (`member_unban`): Zaznamenává odbanování uživatele, včetně moderátora a důvodu.
* 👢 **Vyhození uživatele** (`member_kick`): Loguje vyhození uživatele ze serveru, včetně moderátora a důvodu.
* ⏱️ **Timeout uživatele** (`member_timeout`): Sleduje udělení a zrušení timeoutu pro uživatele, včetně moderátora a důvodu.
* 🔇 **Ztlumení mikrofonu uživatele** (server mute) (`member_server_mute`): Zaznamenává serverové ztlumení mikrofonu uživatele moderátorem.
* 🔊 **Odtlumení mikrofonu uživatele** (server unmute) (`member_server_unmute`): Loguje odtlumení mikrofonu uživatele moderátorem.
* 🔕 **Ztlumení sluchátek uživatele** (server deafen) (`member_server_deafen`): Sleduje serverové ztlumení sluchátek uživatele moderátorem.
* 🔔 **Odtlumení sluchátek uživatele** (server undeafen) (`member_server_undeafen`): Zaznamenává odtlumení sluchátek uživatele moderátorem.

### Události hlasových kanálů a fází
* 🎤 **Hlasové aktivity** (`voice_state_update`): Sleduje připojení, odpojení a přesuny uživatelů v hlasových kanálech, stejně jako self-mute/deafen/stream/video.
* 🎙️ **Pódium vytvořeno** (`stage_instance_create`): Loguje vytvoření nové fáze.
* ✖️ **Pódium smazáno** (`stage_instance_delete`): Zaznamenává smazání fáze.
* 📝 **Pódium upraveno** (`stage_instance_update`): Sleduje úpravy existujících fází (např. změna tématu, soukromí).

### Události rolí a kanálů
* ✨ **Vytvoření role** (`role_create`): Loguje vytvoření nové role.
* 💥 **Smazání role** (`role_delete`): Zaznamenává smazání role.
* ➕ **Vytvoření kanálu** (`channel_create`): Loguje vytvoření nového textového, hlasového nebo jiného kanálu.
* ➖ **Smazání kanálu** (`channel_delete`): Zaznamenává smazání kanálu.
* ✏️ **Úprava kanálu** (`channel_update`): Sleduje úpravy existujících kanálů (např. název, téma, kategorie).

### Události serveru a pozvánek
* ⚙️ **Úprava serveru** (`guild_update`): Loguje změny nastavení serveru (název, ikona, vlastník).
* 😀 **Úprava emotikonů** (`emoji_update`): Zaznamenává přidání nebo odebrání emotikonů.
* 📨 **Vytvoření pozvánky** (`invite_create`): Loguje vytvoření nové pozvánky na server.
* 🗑️ **Smazání pozvánky** (`invite_delete`): Zaznamenává smazání pozvánky.
* 🔗 **Webhooky aktualizovány** (`webhooks_update`): Sleduje aktualizace webhooků v kanálu.

### Události vláken a plánovaných událostí
* 💬 **Vlákno vytvořeno** (`thread_create`): Loguje vytvoření nového vlákna.
* ✏️ **Vlákno upraveno** (`thread_update`): Sleduje úpravy existujících vláken.
* ❌ **Vlákno smazáno** (`thread_delete`): Zaznamenává smazání vlákna.
* 🗓️ **Událost vytvořena** (`scheduled_event_create`): Loguje vytvoření nové plánované události serveru.
* ✍️ **Událost upravena** (`scheduled_event_update`): Sleduje úpravy plánovaných událostí.
* 🗑️ **Událost smazána** (`scheduled_event_delete`): Zaznamenává smazání plánované události.

### Nastavení: Aktivity bota
* ⚡** Použití příkazů**: Zaznamenává použití příkazů u czbota uživateli.
---

## 🧠 Jak modul funguje v pozadí?

Modul funguje na principu Discord událostí (event listenerů) a databáze pro ukládání nastavení.

1.  **Discord Events:** Modul poslouchá specifické události, které nastanou na Discord serveru (např. smazání zprávy, připojení uživatele, změna role).
2.  **Audit Logy:** Pro moderátorské akce (jako je ban, kick, timeout nebo server mute/deafen) modul využívá **Discord Audit Logy**. To mu umožňuje zjistit, kdo akci provedl (moderátor) a jaký byl důvod, pokud byl uveden. Pro přístup k audit logům potřebuje bot oprávnění `Spravovat server`.
3.  **Databáze:** Pro každou guildu (server) ukládá modul nastavení, které auditní události jsou povoleny a do kterých kanálů mají být logy posílány. Tato nastavení jsou perzistentní i po restartu bota.
4.  **Odesílání logů:** Když dojde k události, kterou má modul logovat, zkontroluje nastavení pro daný server. Pokud je logování povoleno pro daný typ události a je nastaven kanál, modul vytvoří přehlednou embed zprávu a odešle ji do určeného textového kanálu.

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
    * **2. Rozbalovací menu (Výběr události):** Po výběru kategorie se vám v tomto menu zobrazí **konkrétní typy událostí** patřící do vybrané kategorie (např. "Smazané zprávy", "Připojení uživatele", "Vyhození uživatele", "Timeout uživatele", "Ztlumení uživatele"). Po výběru konkrétní události se aktivují tlačítka pro danou událost.
* **Tlačítka:**
    * **Zapnout / Změnit kanál**: Otevře se modalové okno, kam zadáte **název** nebo **ID** textového kanálu, kam se mají logy pro vybranou událost odesílat.
        * **Jak zadat kanál do modalu:** Zadejte buď celý název kanálu (např. `obecne-logy`) nebo jeho numerické ID (např. `123456789012345678`).
    * **Vypnout**: Vypne logování pro aktuálně vybraný typ události.
    * **Přepnout globální logování**: Přepne celkové logování pro server (zapnuto/vypnuto). Pokud je globální logování vypnuto, nebudou se odesílat žádné logy, bez ohledu na individuální nastavení kanálů.

### 2. Sledování logů

Po nastavení auditních kanálů bot automaticky začne odesílat logy pro vybrané události do určených kanálů. Všechny logy jsou odesílány ve formátu přehledných **embed zpráv**, které obsahují relevantní detaily k události (např. kdo, co, kdy, kde, jaké změny atd.).

Tímto způsobem získáte detailní přehled o dění na vašem Discord serveru a udržíte si kontrolu nad důležitými akcemi.

---

## 🔒 Požadovaná oprávnění bota

Pro plnou funkčnost modulu, zejména pro zjišťování moderátorů u akcí jako ban, kick, timeout nebo server mute/deafen, potřebuje bot následující oprávnění na Discord serveru:

* **`Zobrazit audit log` (View Audit Log):** Nezbytné pro čtení Discord Audit Logů a zjišťování podrobností o moderátorských akcích.
* **`Spravovat kanály` (Manage Channels):** Pro logování událostí týkajících se kanálů.
* **`Spravovat role` (Manage Roles):** Pro logování událostí týkajících se rolí.
* **`Spravovat server` (Manage Guild):** Obecné oprávnění, které zahrnuje `Zobrazit audit log` a je doporučeno pro správné fungování mnoha aspektů modulu.
* **`Odesílat zprávy` (Send Messages):** V kanálech, kam mají být logy odesílány.
* **`Vložit odkazy` (Embed Links):** Pro zobrazení logů v přehledných embed zprávách.

Doporučuje se udělit botovi roli s těmito oprávněními, ideálně administrátorskou roli, pokud to bezpečnostní zásady serveru dovolují.