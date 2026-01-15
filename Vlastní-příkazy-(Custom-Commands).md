# 💡 Modul Vlastních Příkazů (Custom Commands)

Tento modul umožňuje správcům serveru vytvářet vlastní textové příkazy s předem definovanou odpovědí. Je to ideální nástroj pro automatizaci odpovědí na časté dotazy, sdílení odkazů nebo vytváření zábavných reakcí, které nejsou součástí základní výbavy bota.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `CustomCommands` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Odesílat zprávy**: Bot musí být schopen odpovědět na vyvolaný příkaz.
* **Číst zprávy / Zobrazit kanály**: Bot musí vidět zprávy uživatelů, aby mohl detekovat prefix `!`.
* **Spravovat zprávy** (volitelné): Pokud chcete, aby bot po vyvolání příkazu smazal původní zprávu uživatele (pro zachování čistoty chatu).

---

## 💡 Co modul umí?

* **Dynamické vytváření**: Příkazy lze vytvářet, upravovat a mazat v reálném čase bez nutnosti restartovat bota.
* **Webový Dashboard**: Plná integrace s webovým rozhraním, kde můžete pohodlně spravovat příkazy v přehledné tabulce.
* **Auditní stopa**: U každého příkazu se ukládá ID a jméno autora a také datum vytvoření/úpravy.
* **Podpora Markdownu**: Odpovědi bota mohou obsahovat standardní Discord formátování (tučné písmo, odkazy, emoji).
* **Inteligentní synchronizace**: Příkazy jsou uloženy v centrální databázi, takže jsou okamžitě dostupné na Discordu i na webu.
* **Prevence duplicit**: Bot hlídá, aby nevznikly dva příkazy se stejným názvem na jednom serveru.

---

## 🧠 Jak modul funguje v pozadí?

1. **Detekce zpráv (`on_message`)**:
    * Bot sleduje každou zprávu, která začíná prefixem `!` (nastavitelný prefix).
    * Pokud zpráva odpovídá registrovanému názvu v databázi pro daný server, bot okamžitě odešle přidruženou odpověď.
2. **Databázová vrstva**:
    * Modul využívá tabulku `custom_commands` s unikátním klíčem složeným z `guild_id` a `command_name`.
    * Při uložení z webu se využívá operace `ON DUPLICATE KEY UPDATE`, která zajistí, že se existující příkaz přepíše, místo aby vznikla chyba.
3. **Webová integrace**:
    * Backend ověřuje přes Discord OAuth2, zda má přihlášený uživatel na daném serveru práva administrátora, než mu dovolí příkazy měnit.
    * Do databáze se automaticky propisuje `global_name` uživatele, který změnu provedl, pro snadný dohled.

---

## 🚀 Jak používat modul?

Správa příkazů probíhá dvěma způsoby: přes Discord Slash příkazy nebo přes Webový Dashboard.

### 1. Správa v Discordu (pouze pro Administrátory)

Modul používá skupinu příkazů `/command`.

#### a. Zobrazení seznamu příkazů: `/command list`
Zobrazí přehledný seznam všech vlastních příkazů nastavených pro tento server včetně jejich odpovědí.

* **Příklad výstupu:**
    > **Vlastní příkazy serveru:**
    > • `!web` — https://czbot.cz
    > • `!ip` — mc.server.cz

#### b. Odstranění příkazu: `/command delete`
Umožňuje rychle smazat nepotřebný příkaz přímo z chatu.

* **Použití:** `/command delete nazev:<název_příkazu>`
* **Příklad:** `/command delete nazev:test`

#### c. Přidání/Úprava příkazu: `/command add`
Umožňuje vytvořit nový příkaz nebo změnit odpověď u stávajícího přímo z Discordu.

* **Použití:** `/command add nazev:<název> odpoved:<text_reakce>`
* **Parametry:**
    * `nazev`: Slovo, na které má bot reagovat (bez vykřičníku).
    * `odpoved`: Text, který bot vypíše.
* **Příklad:** `/command add nazev:pravidla odpoved:Pravidla najdeš v kanálu #info.`
---

### 2. Správa přes Webový Dashboard (Doporučeno)

Pro komplexní správu navštivte sekci **Vlastní příkazy** na webovém dashboardu bota.

1. **Přihlášení**: Přihlaste se pomocí svého Discord účtu.
2. **Výběr serveru**: Z rozbalovacího menu vyberte server, který chcete spravovat.
3. **Vytvoření/Úprava**:
    * Do pole **Příkaz** zadejte název (bez vykřičníku).
    * Do pole **Odpověď** zadejte text, který má bot poslat.
    * Klikněte na **Uložit**.
4. **Přehled**: V tabulce pod formulářem vidíte, kdo a kdy příkaz naposledy upravil.

---

### 3. Vyvolání příkazu (pro všechny členy)

Kdokoli na serveru může použít vlastní příkaz zadáním prefixu `!` následovaného názvem příkazu.

* **Vstup:** `!web`
* **Odpověď bota:** `Navštivte naše stránky na https://czbot.cz`