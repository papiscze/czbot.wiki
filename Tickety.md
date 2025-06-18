# 🎫 Modul Ticket Systému

Tento modul přináší na váš Discord server organizovaný a efektivní způsob, jak uživatelé mohou kontaktovat moderátory a administrátory s dotazy, problémy nebo nahlášeními. Namísto soukromých zpráv nebo přeplněných kanálů, Ticket Systém vytváří **soukromá vlákna**, kde může probíhat diskuse mezi uživatelem a týmem podpory.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `TicketSystem` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Zobrazit kanály** / **Číst zprávy**: Bot potřebuje vidět textové kanály pro příjem příkazů a interakcí s panelem.
* **Posílat zprávy**: Bot potřebuje posílat zprávy do kanálu s panelem a do nově vytvořených ticket vláken.
* **Spravovat zprávy**: Pro mazání starých panelových zpráv při aktualizaci.
* **Spravovat vlákna** (`manage_threads`): **Toto je klíčové oprávnění!** Bot ho potřebuje k vytváření nových soukromých vláken ticketů, k jejich archivaci a zamykání.
* **Číst historii zpráv**: Pro získání obsahu ticket vlákna pro funkci exportu do PDF.
* **Připojit se** (volitelné, ale doporučené): Ačkoli se bot nepřipojuje do hlasových kanálů, je to často potřebné pro manipulaci s kanály obecně.
* **Vkládat odkazy**: Pro správné zobrazení embedů.
* **Připojit soubory**: Pro odesílání exportovaných PDF souborů.

**Důležité**: Pro správné fungování by **role bota měla být v seznamu rolí serveru výše než role členů**, aby mohl efektivně spravovat oprávnění kanálů a vláken.

---

## 💡 Co modul umí?

* **Centralizovaný panel**: Uživatelé zakládají tickety kliknutím na tlačítko v předem nastaveném textovém kanále.
* **Soukromá vlákna**: Každý nový ticket se vytvoří jako **soukromé vlákno** v určené kategorii. Toto vlákno je viditelné pouze pro zakladatele ticketu a pro definovanou roli moderátorů.
* **Automatické ukládání**: Informace o každém ticketu (kdo ho založil, kdy, téma, ID vlákna) jsou uloženy v databázi.
* **Ochrana proti spamu**: Uživatelé nemohou mít současně otevřeno více ticketů, což zabraňuje přetížení systému.
* **Téma ticketu**: Uživatelé při zakládání ticketu zadají krátké téma, což pomáhá moderátorům rychle pochopit povahu dotazu.
* **Uzavírání ticketů**: Moderátoři (nebo zakladatel ticketu) mohou ticket uzavřít kliknutím na tlačítko ve vlákně ticketu. Uzavřené tickety jsou automaticky archivovány a uzamčeny.
* **Export do PDF**: Moderátoři (nebo zakladatel ticketu) mohou exportovat celou konverzaci z ticket vlákna do PDF souboru pro záznamy.
* **Persistentní panel**: Nastavení ticket panelu (kanál, zpráva) je uloženo, takže tlačítko pro zakládání ticketů zůstane funkční i po restartu bota.
* **Konfigurace přes příkazy**: Všechna nastavení (zapnutí/vypnutí, nastavení panelu, kategorie, role moderátorů) se spravují jednoduchými slash příkazy.

---

## 🧠 Jak modul funguje v pozadí?

1.  **Tabulka `tickets` v databázi**:
    * Modul používá MySQL databázi k ukládání informací o jednotlivých ticketech. Tabulka `tickets` uchovává `ticket_id` (ID vlákna ticketu), `guild_id` (ID serveru), `user_id` (ID uživatele, který ticket založil), `channel_id` (ID rodičovského textového kanálu, ve kterém se vlákno nachází), `created_at`, `is_closed`, `closed_by`, `closed_at` a `topic`.
    * Tato tabulka se automaticky vytvoří při prvním spuštění modulu, pokud ještě neexistuje.
2.  **Nastavení v `guild_settings`**:
    * Nastavení ticket systému (jako je `ticket_module_enabled`, `ticket_category_id`, `ticket_moderator_role_id`, `ticket_panel_channel_id`, `ticket_panel_message_id`) jsou uložena v tabulce `guild_settings`. Tato tabulka je spravována `XPCog` modulem a `TicketSystem` modul z ní pouze čte a zapisuje data.
3.  **Naslouchání interakcím (`on_interaction` a `on_modal_submit`)**:
    * Bot aktivně naslouchá interakcím z Discord tlačítek a modálních oken.
    * **Založení ticketu**: Když uživatel klikne na tlačítko "Založit nový Ticket" (v `TicketPanelView`), bot mu zobrazí modální okno (`TicketModal`) pro zadání tématu. Po odeslání modalu (`on_modal_submit`):
        * Bot ověří, zda uživatel již nemá otevřený ticket.
        * Vytvoří nové **soukromé vlákno** v nastavené kategorii (`ticket_category_id`).
        * Nastaví název vlákna s uživatelským jménem a tématem.
        * Do vlákna přidá zakladatele a pingne definovanou roli moderátorů (`ticket_moderator_role_id`).
        * Uloží detaily ticketu do tabulky `tickets`.
        * Odešle do vlákna embed s informacemi a tlačítky pro "Zavřít Ticket" a "Export do PDF".
    * **Akce ve vlákně ticketu**: Tlačítka "Zavřít Ticket" a "Export do PDF" (`TicketThreadView`) mají své vlastní `custom_id` a jsou obsluhována v rámci `on_interaction`.
        * **Zavřít Ticket**: Změní stav ticketu na "uzavřený" v databázi a archivuje/uzamkne vlákno.
        * **Export do PDF**: Získá historii zpráv z vlákna, vygeneruje z ní HTML a poté PDF soubor pomocí `wkhtmltopdf` (musí být nainstalován na serveru, kde bot běží). Vygenerované PDF je odesláno do vlákna a dočasný soubor je smazán.
4.  **Zpracování chyb**: Modul obsahuje robustní zpracování chyb pro situace, jako je nedostatek oprávnění k vytváření/mazání kanálů/vláken, problémy s databází, nebo chybějící konfigurace.

---

## 🚀 Jak používat modul?

### 1. Konfigurace Ticket Systému (pouze pro Administrátory)

#### a. Zapnutí/Vypnutí Ticket Systému a zobrazení stavu: `/ticketconfig`
Tento příkaz spravuje celkovou aktivaci/deaktivaci ticket systému na serveru a umožňuje zkontrolovat jeho aktuální nastavení.

* **Jak použít:**
    ```
    /ticketconfig action:<on|off|status>
    ```
* **Parametry:**
    * `action`:
        * `on`: Zapne ticket systém.
        * `off`: Vypne ticket systém a zároveň resetuje nastavení panelu.
        * `status`: Zobrazí aktuální stav ticket systému a jeho konfiguraci (nastavený kanál panelu, kategorii ticketů, roli moderátorů).
* **Příklad:**
    ```
    /ticketconfig action:on
    ```
    * Bot odpoví: `✅ Ticket systém byl zapnut. Pro nastavení panelu použijte /ticketpanel.`

### 2. Správa Ticket Panelu (pouze pro Administrátory)

#### a. Nastavení nebo resetování Ticket Panelu: `/ticketpanel`
Tento příkaz slouží k nastavení kanálu, kde bude zobrazeno tlačítko pro zakládání ticketů, a také k definování kategorie, do které se budou tickety vytvářet, a role moderátorů.

* **Jak použít:**
    ```
    /ticketpanel action:<setup|reset|status> [panel_channel:<kanál>] [ticket_category:<kategorie>] [moderator_role:<role>]
    ```
* **Parametry:**
    * `action`:
        * `setup`: Nastaví nový ticket panel. **Vyžaduje** `panel_channel`, `ticket_category` a `moderator_role`.
        * `reset`: Smaže stávající panelovou zprávu a resetuje veškerá nastavení panelu v databázi.
        * `status`: (Lze použít také `/ticketconfig status` pro komplexnější přehled.)
    * `panel_channel`: **Textový kanál**, kde bude bot odesílat zprávu s tlačítkem "Založit nový Ticket".
    * `ticket_category`: **Kategorie**, ve které se budou vytvářet soukromá vlákna ticketů. V této kategorii musí být alespoň jeden textový kanál, aby bot mohl vlákna vytvářet.
    * `moderator_role`: **Role**, jejíž členové budou mít přístup k soukromým vláknům ticketů a budou moci tickety spravovat.
* **Příklad nastavení:**
    ```
    /ticketpanel action:setup panel_channel:#podpora ticket_category:Tickets moderator_role:@Moderator
    ```
    * Bot odpoví: `✅ Ticket panel byl úspěšně nastaven v kanále #podpora. Tickety se budou tvořit ve vláknech v kategorii Tickets. Role moderátorů ticketů: @Moderator.`
* **Příklad resetu:**
    ```
    /ticketpanel action:reset
    ```
    * Bot odpoví: `✅ Ticket panel byl resetován a smazán.`

### 3. Používání Ticket Systému (pro všechny členy)

* **Založení ticketu**: Přejděte do kanálu, který byl nastaven jako "kanál s ticket panelem" (pomocí `/ticketpanel setup`). Klikněte na tlačítko **"Založit nový Ticket"**. Objeví se modální okno, do kterého zadejte krátké téma vašeho dotazu nebo problému.
* **Komunikace v ticketu**: Po založení se automaticky vytvoří soukromé vlákno. Bot vás do něj přesune a vy můžete začít komunikovat s týmem podpory. Vlákno je viditelné pouze pro vás a moderátory.
* **Uzavření ticketu**: Až bude váš problém vyřešen, klikněte na tlačítko **"Zavřít Ticket"** uvnitř ticket vlákna. Tím se ticket označí jako uzavřený a vlákno se archivuje.