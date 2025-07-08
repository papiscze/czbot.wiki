# 🎫 Systém tiketů

Náš bot nabízí komplexní systém tiketů, který umožňuje členům serveru snadno kontaktovat moderátory nebo administrátory s dotazy, problémy či žádostmi. Tikety jsou vytvářeny jako **soukromá vlákna**, což zajišťuje diskrétní a efektivní komunikaci.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl systém tiketů správně fungovat, ujistěte se, že bot má na vašem Discord serveru a v příslušných kanálech následující **oprávnění**:

* **Spravovat kanály** (Manage Channels): Nezbytné pro vytváření, archivaci a zamykání vláken.
* **Vytvářet soukromá vlákna** (Create Private Threads): Nutné pro založení soukromých tiketů.
* **Posílat zprávy** (Send Messages): Aby bot mohl odesílat úvodní zprávy a potvrzení.
* **Vkládat odkazy** (Embed Links): Pro správné zobrazení informací o tiketu v embedech.
* **Používat příkazy aplikací** (Use Application Commands): Aby bot mohl reagovat na `/slash` příkazy.
* **Číst historii zpráv** (Read Message History): Pro správné fungování perzistentního tlačítka po restartu bota.
* **Spravovat role** (Manage Roles): Pro kontrolu hierarchie rolí při pingu.
* **Číst zprávy/Zobrazit kanál** (Read Messages/View Channels): Bot musí vidět kanály, ve kterých má pracovat.

---

## 💡 Co umí systém tiketů?

* **Soukromá vlákna**: Každý tiket je samostatné soukromé vlákno, viditelné jen uživateli, botovi a pingnuté roli.
* **Dva způsoby vytvoření**:
    * Pomocí **slash příkazu** `/ticket create_manual`.
    * Kliknutím na **tlačítko** v definovaném kanále.
* **Automatické pingování**: Při vytvoření nového tiketu je pingnuta předem nastavená role.
* **Správa moderátory**: Moderátoři mohou tikety spravovat, prohlížet si seznam otevřených tiketů a uzavírat je.
* **Perzistentní tlačítko**: Tlačítko pro vytvoření tiketu zůstává funkční i po restartu bota.

---

## 🚀 Jak používat systém tiketů?

Systém tiketů má jak **uživatelské**, tak **moderátorské** příkazy.

### Příkazy pro moderátory (Moderator Commands)

Tyto příkazy vyžadují oprávnění **Spravovat kanály** nebo **Spravovat role**.

#### 1. Nastavení systému tiketů: `/ticket setup`

Tento příkaz inicializuje systém tiketů na serveru.

* **Jak použít:** Napište do chatu `/ticket setup` a vyplňte parametry:
    * `ticket_parent_channel`: Vyberte **textový kanál**, ve kterém se budou vytvářet **soukromá vlákna** tiketů.
    * `ping_role`: Vyberte **roli**, která bude pingnuta v každém nově vytvořeném tiketu.
* **Příklad:**
    ```
    /ticket setup ticket_parent_channel:#podpora ping_role:@PodporaTým
    ```
* **Co se stane:** Bot potvrdí nastavení. Vlákna se budou zakládat v kanále `#podpora` a při každém novém tiketu bude pingnuta role `@PodporaTým`.

#### 2. Odeslání tlačítka pro tiket: `/ticket send_button_message`

Tento příkaz odešle do určeného kanálu zprávu s tlačítkem, které uživatelé mohou použít k vytvoření tiketu.

* **Předpoklad**: Systém tiketů musí být již nastaven pomocí `/ticket setup`.
* **Jak použít:** Napište do chatu `/ticket send_button_message` a vyplňte parametr:
    * `channel`: Vyberte **textový kanál**, kam má být odeslána zpráva s tlačítkem.
* **Příklad:**
    ```
    /ticket send_button_message channel:#vytvorit-tiket
    ```
* **Co se stane:** Bot odešle do kanálu `#vytvorit-tiket` embed zprávu s tlačítkem "Vytvořit nový tiket". Pokud již existovala jiná zpráva s tlačítkem na serveru, bude smazána.

#### 3. Zrušení nastavení systému tiketů: `/ticket remove_setup`

Tento příkaz odstraní veškerá nastavení tiketového systému pro váš server.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /ticket remove_setup
    ```
* **Co se stane:** Bot odstraní nastavení z databáze a cache. Pokud existovala zpráva s tlačítkem pro tiket, pokusí se ji smazat.

#### 4. Zobrazení seznamu otevřených tiketů: `/ticket list`

Tento příkaz zobrazí přehled všech aktivních (otevřených) tiketů na serveru.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /ticket list
    ```
* **Co se stane:** Bot zobrazí embed se seznamem otevřených tiketů, včetně uživatele, ID vlákna a části původní otázky.

#### 5. Uzavření tiketu: `/ticket close`

Tento příkaz slouží k uzavření konkrétního tiketu.

* **Jak použít:** Napište do chatu `/ticket close` a vyplňte parametr:
    * `thread_id`: Zadejte **ID vlákna** tiketu, který chcete uzavřít. ID vlákna najdete v seznamu přes `/ticket list` nebo v URL vlákna.
* **Příklad:**
    ```
    /ticket close thread_id:123456789012345678
    ```
* **Co se stane:** Bot označí tiket jako uzavřený v databázi, archivuje vlákno a zamkne jej, čímž zabrání další komunikaci.

---

### Příkazy pro uživatele (User Commands)

Tyto příkazy může používat **každý člen** serveru.

#### 1. Vytvoření tiketu manuálně: `/ticket create_manual`

Tento příkaz umožňuje uživatelům vytvořit tiket přímo pomocí slash příkazu.

* **Předpoklad**: Systém tiketů musí být nastaven moderátorem.
* **Jak použít:** Napište do chatu `/ticket create_manual` a vyplňte parametr:
    * `question`: Zadejte **vaši otázku nebo problém**, se kterým potřebujete pomoc.
* **Příklad:**
    ```
    /ticket create_manual question:Mám problém s rolí, nemohu vidět určité kanály.
    ```
* **Co se stane:** Bot vytvoří nové soukromé vlákno s vaší otázkou a upozorní nastavenou roli. Dostanete zprávu s odkazem na vaše nové vlákno.

#### 2. Vytvoření tiketu tlačítkem

Tento způsob je pro uživatele nejjednodušší, pokud moderátor nastavil a odeslal zprávu s tlačítkem.

* **Předpoklad**: Moderátor musel nastavit systém tiketů a odeslat zprávu s tlačítkem pomocí `/ticket send_button_message`.
* **Jak použít:** Přejděte do kanálu, kde je umístěna zpráva s tlačítkem a klikněte na tlačítko **"Vytvořit nový tiket"**. Zobrazí se vám modální okno, do kterého zadáte svou otázku.
* **Co se stane:** Po odeslání modálního okna bot vytvoří nové soukromé vlákno s vaší otázku a upozorní nastavenou roli. Dostanete zprávu s odkazem na vaše nové vlákno.

---

Doufáme, že systém tiketů usnadní komunikaci a správu problémů na vašem serveru. Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.