# 🤫 Modul Zpovědi (Anonymní Zprávy)

Modul **Zpovědi** umožňuje členům vašeho serveru posílat **plně anonymní zprávy** do předem určeného kanálu. Uživatelé k tomu využívají **soukromou konverzaci (DM)** s botem, což zajišťuje maximální diskrétnost.

---

### ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Zpovědi** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru a v cílovém kanále následující **oprávnění**:

* **Posílat zprávy** (`send_messages`): Bot musí posílat zprávy do cílového zpovědního kanálu.
* **Vkládat odkazy** (`embed_links`): **Klíčové oprávnění!** Bot odesílá zpovědi jako formátované **Embedy**, aby vypadaly přehledně.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (např. `/zpoved nastavit`).

---

### 💡 Co modul umí?

* **Plná anonymita pro komunitu**: Zprávy posílané do kanálu neobsahují žádné ID, jméno ani zmínku o odesílateli.
* **Cílení na libovolný server**: Uživatelé mohou z DM posílat zpovědi na jakýkoli server, na kterém je bot aktivní a má nastavený kanál.
* **Bezpečné nastavení**: Nastavení zpovědního kanálu je omezeno pouze na administrátory serveru.
* **Persistentní data**: Bot si pamatuje nastavený kanál pro každý server i po restartu.

---

### 🚀 Administrace a Použití

Modul používá dvě sady slash příkazů: jednu pro administraci (na serveru) a jednu pro odesílání (v DM).

#### Část 1: Administrace (Na Serveru)

Administrace běží pod skupinou příkazů `/zpoved`. Tyto příkazy jsou dostupné pouze uživatelům s oprávněním **Administrátor** (`administrator`).

#### 1. Nastavení kanálu: `/zpoved set` 🎯

Tento příkaz určí, který kanál bude sloužit pro zveřejňování anonymních zpovědí.

* **Příkaz:** `/zpoved set`
* **Parametry:**
    * `channel` (povinné): **Textový kanál**, do kterého se mají anonymní zpovědi posílat.

* **Příklad:**
    * `/zpoved set #tajemne-zpovedi` (Nastaví kanál `#tajemne-zpovedi` jako cílový.)

---

#### Část 2: Odesílání (V Soukromé Konverzaci s Botem - DM)

Odeslání zpovědi se provádí **výhradně** v DM konverzaci s botem pomocí **globálního** slash příkazu.

#### 2. Odeslání zpovědi: `/send [server_id] [zpověď]` ✉️

Tento příkaz umožňuje poslat zpověď na konkrétní server.

* **Příkaz:** `/send` (nebo `/send_confession`, záleží na synchronizaci)
* **Parametry:**
    * `server_id` (povinné): **ID serveru**, na který chcete zpověď poslat.
    * `zpověď` (povinné): Text samotné zpovědi.

* **Příklad:**
    * `/send server_id:312537229799063555 zpověď:Dnes jsem viděl, jak náš admin jí zmrzlinu vidličkou.`

---

### 🔑 Jak zjistit ID serveru?

ID serveru je nutné zadat v DM při odesílání zpovědi, aby bot věděl, kam zprávu doručit.

1.  **Aktivace vývojářského módu:**
    * Jděte do **Nastavení uživatele** (User Settings) > **Pokročilé** (Advanced).
    * Zapněte přepínač **Režim vývojáře** (Developer Mode).
2.  **Kopírování ID:**
    * Přejděte na Discord server, kam chcete poslat zpověď.
    * **Klikněte pravým tlačítkem myši** na název serveru v seznamu serverů.
    * V kontextovém menu vyberte možnost **Kopírovat ID**.
3.  **Použití:** Zkopírované číslo vložte do pole `server_id` v DM s botem.

---

### 🛡️ Anonymita a Zabezpečení

#### Anonymita pro Komunitu

* **Žádná identifikace**: Zprávy v cílovém kanále neobsahují žádné informace o odesílateli.
* **Náhodné ID**: Každá zpověď obdrží náhodné **Číslo zpovědi (např. #4567)**, které slouží pro snadnou referenci.

#### Důvěrnost dat (Provozovatel bota)

* **Logování dat**: Provozovatel bota (Vy) má přístup k **privátním logům a databázi**, které zaznamenávají **ID uživatele a čas odeslání** pro účely prevence zneužití (spam, výhružky, ilegální obsah).
* **Doporučení**: K těmto logům byste měl přistupovat **pouze** v případě porušení pravidel, aby byla zachována důvěra uživatelů. Z pohledu členů komunity je anonymita stoprocentně zaručena.