# 🎫 Modul Ticket Systému

Tento modul přináší na váš Discord server organizovaný a efektivní způsob, jak uživatelé mohou kontaktovat moderátory a administrátory s dotazy, problémy nebo nahlášeními. Místo soukromých zpráv nebo přeplněných veřejných kanálů vytváří Ticket Systém **soukromá vlákna**, kde může probíhat diskuse mezi uživatelem a týmem podpory.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `TicketSystem` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Zobrazit kanály**: Bot potřebuje vidět textové kanály pro příjem příkazů a sledování interakcí s panelem.
* **Posílat zprávy**: Bot potřebuje posílat zprávy do kanálu s panelem a do nově vytvořených ticket vláken.
* **Spravovat zprávy**: Pro mazání starých zpráv s panelem, pokud se panel aktualizuje.
* **Spravovat vlákna** (`Manage Threads`): **Toto je klíčové oprávnění!** Bot ho potřebuje k vytváření nových soukromých vláken ticketů, k jejich archivaci a uzamykání.
* **Číst historii zpráv**: Aby mohl získat obsah ticket vlákna pro funkci exportu do PDF.
* **Vkládat odkazy**: Pro správné zobrazení informativních zpráv (embedů).
* **Připojit soubory**: Pro odesílání exportovaných PDF souborů.

**Důležité**: Pro správné fungování by **role bota měla být v seznamu rolí serveru umístěna výše než role členů**, aby mohl efektivně spravovat oprávnění kanálů a vláken.

---

## 💡 Co modul umí?

* **Centralizovaný panel**: Uživatelé zakládají tickety jednoduše kliknutím na tlačítko v předem nastaveném textovém kanále.
* **Soukromá vlákna**: Každý nový ticket se vytvoří jako **soukromé vlákno** v určené kategorii. Toto vlákno je viditelné pouze pro uživatele, který ticket založil, a pro členy definované role moderátorů.
* **Ochrana proti spamu**: Uživatelé nemohou mít současně otevřeno více ticketů, což zabraňuje zbytečnému zatížení vašeho týmu podpory.
* **Téma ticketu**: Při zakládání ticketu uživatel zadá krátké téma, což pomáhá moderátorům rychle pochopit povahu dotazu.
* **Uzavírání ticketů**: Po vyřešení problému mohou **moderátoři** (nebo **sám zakladatel ticketu**) ticket uzavřít kliknutím na tlačítko přímo ve vlákně ticketu. Tím se ticket označí jako vyřízený, vlákno se archivuje a uzamkne pro další komunikaci.
* **Export do PDF**: Pro účely evidence nebo sdílení mohou **moderátoři** (nebo **zakladatel ticketu**) snadno exportovat celou konverzaci z ticket vlákna do PDF souboru. Toto PDF obsahuje všechny zprávy, časy a odesílatele, což je skvělé pro záznamy.
* **Snadná konfigurace**: Všechna nastavení (zapnutí/vypnutí systému, nastavení panelu, kategorie pro tickety, role moderátorů) se spravují jednoduchými slash příkazy přímo v Discordu, bez nutnosti přístupu k databázi.

---

## 🚀 Jak používat modul?

### 1. Konfigurace Ticket Systému (pouze pro Administrátory)

#### a. Zapnutí/Vypnutí Ticket Systému a zobrazení stavu: `/ticketconfig`
Tento příkaz slouží k celkové aktivaci nebo deaktivaci ticket systému na vašem serveru a umožňuje zkontrolovat jeho aktuální nastavení.

* **Jak použít:**
    ```
    /ticketconfig action:<on|off|status>
    ```
* **Parametry:**
    * `action`:
        * `on`: **Zapne** ticket systém.
        * `off`: **Vypne** ticket systém a zároveň resetuje nastavení panelu.
        * `status`: **Zobrazí** aktuální stav ticket systému a jeho konfiguraci (nastavený kanál panelu, kategorii ticketů, roli moderátorů).
* **Příklad:**
    ```
    /ticketconfig action:on
    ```
    * Bot odpoví: `✅ Ticket systém byl zapnut. Pro nastavení panelu použijte /ticketpanel.`

### 2. Správa Ticket Panelu (pouze pro Administrátory)

#### a. Nastavení nebo resetování Ticket Panelu: `/ticketpanel`
Tento příkaz slouží k nastavení kanálu, kde bude zobrazeno tlačítko pro zakládání ticketů. Také zde definujete kategorii, do které se budou tickety vytvářet, a roli moderátorů, kteří k nim budou mít přístup.

* **Jak použít:**
    ```
    /ticketpanel action:<setup|reset> [panel_channel:<kanál>] [ticket_category:<kategorie>] [moderator_role:<role>]
    ```
* **Parametry:**
    * `action`:
        * `setup`: **Nastaví** nový ticket panel. **Vyžaduje** zadání `panel_channel`, `ticket_category` a `moderator_role`.
        * `reset`: **Smaže** stávající panelovou zprávu a resetuje veškerá nastavení panelu.
    * `panel_channel`: **Textový kanál**, kam bot odešle zprávu s tlačítkem "Založit nový Ticket".
    * `ticket_category`: **Kategorie**, ve které se budou vytvářet soukromá vlákna ticketů. Aby bot mohl vlákna vytvářet, musí v této kategorii existovat alespoň jeden textový kanál.
    * `moderator_role`: **Role**, jejíž členové budou mít přístup k soukromým vláknům ticketů a budou je moci spravovat.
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
* **Export konverzace (PDF)**: Pokud potřebujete uložit záznam o konverzaci, klikněte na tlačítko **"Export do PDF"** ve vlákně ticketu. Bot vygeneruje PDF soubor s celou historií chatu a odešle vám jej přímo do vlákna.

---