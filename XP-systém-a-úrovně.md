# 🌟 XP Systém a Úrovně

Tento modul přináší na váš Discord server dynamický **systém zkušenostních bodů (XP)** a **úrovní (levelů)**. Uživatelé získávají XP za aktivitu v textových a hlasových kanálech, postupují na vyšší úrovně a mohou soutěžit o přední místa v žebříčku. Systém je plně konfigurovatelný a ukládá data do databáze, což zajišťuje jejich trvalost.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl XP systém správně fungovat, ujistěte se, že bot má na vašem Discord serveru následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat textové zprávy a sledovat aktivitu v hlasových kanálech.
* **Posílat zprávy**: Aby bot mohl odesílat oznámení o postupu na úroveň a leaderboard.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Spravovat server** (`manage_guild`): **Pouze pro příkaz `/xp config`**, který umožňuje zapnout/vypnout XP systém pro celý server.
* **Spravovat zprávy** (`manage_messages`): **Pouze pro příkazy `/xp pridat_xp` a `/setxp`**, které umožňují moderátorům ručně spravovat XP a úrovně uživatelů.

---

## 💡 Co modul umí?

### 1. Získávání XP

* **XP za textové zprávy**: Uživatelé získávají XP za každou odeslanou zprávu (s cooldownem, aby se zabránilo spamu).
* **XP za hlasovou aktivitu**: Uživatelé získávají XP za každou minutu strávenou v hlasovém kanále, pokud nejsou ztlumení/hluchí a v kanále jsou alespoň dva uživatelé.
* **Progresivní XP pro úroveň**: Množství XP potřebné pro dosažení další úrovně se postupně zvyšuje s každou úrovní.

### 2. Sledování a Zobrazení Úrovní

* **Oznámení o postupu na úroveň**: Když uživatel dosáhne nové úrovně, bot automaticky odešle gratulační zprávu s informacemi o nové úrovni a progresi k další.
* **Příkaz `/rank`**: Zobrazí aktuální úroveň, celkové XP a progresi k další úrovni pro vás nebo pro jiného uživatele.
* **Příkaz `/xptop`**: Zobrazí žebříček top uživatelů s nejvíce XP na serveru, s podporou stránek pro snadné procházení.

### 3. Správa XP Systému (pro Moderátory/Administrátory)

* **Zapnutí/Vypnutí XP systému**: Administrátoři mohou XP systém povolit nebo zakázat pro celý server.
* **Ruční přidání XP**: Moderátoři mohou ručně přidat XP body konkrétnímu uživateli.
* **Ruční nastavení úrovně**: Moderátoři mohou ručně nastavit úroveň konkrétnímu uživateli.

---

## 🧠 Jak XP systém funguje v pozadí?

* **Trvalé ukládání dat (MySQL)**: Všechny uživatelské XP a úrovně jsou uloženy v databázi MySQL. Pro každý server se vytvoří samostatná tabulka, což zajišťuje, že data jsou oddělená pro každý server zvlášť.
* **Cooldown pro zprávy**: Aby uživatelé nemohli zneužívat systém XP spamováním, je nastaven cooldown (výchozí: 60 sekund) mezi získáváním XP za zprávy.
* **Sledování hlasové aktivity**: Bot pravidelně (výchozí: každých 60 sekund) kontroluje aktivitu uživatelů v hlasových kanálech a přiděluje jim XP.
* **Výpočet úrovní**: Úroveň je počítána na základě celkového XP uživatele pomocí vzorce, která vyžaduje více XP pro vyšší úrovně.
* **Leaderboard**: Data pro žebříček jsou načítána přímo z databáze a řazena podle XP, s omezením na prvních 100 záznamů pro efektivitu.

---

## 🚀 Jak používat modul?

### 1. Správa XP Systému (pouze pro Administrátory)

#### a. Povolení/Zakázání XP systému: `/xp config`
Tento příkaz umožňuje administrátorům serveru zapnout nebo vypnout celý XP systém.

* **Jak použít:**
    ```
    /xp config status:<True/False> kanal:<kanál>
    ```
* **Parametry:**
    * `status`: Zvolte `True` pro povolení nebo `False` pro zakázání XP systému.
    * `kanal`: Zvolte kanál, kam bude bot zasílat oznámení o zvýšení úrovně. Bez zadání bot zasílá oznámení do kanálu poslední odeslané zprávy uživatele.
* **Příklad:**
    ```
    /xp config status:True kanal:bot-commands
    ```
    * Bot odpoví: `XP systém byl na tomto serveru **povolen**! Uživatelé nyní budou sbírat XP.`

### 2. Uživatelské příkazy (pro všechny členy)

#### a. Zobrazení tvého ranku: `/xp rank`
Zobrazí tvou aktuální úroveň a množství XP. Můžeš se podívat i na rank jiného uživatele.

* **Jak použít:**
    ```
    /xp rank member:<@uživatel (volitelné)>
    ```
* **Parametry:**
    * `member` (volitelné): Uživatel, jehož rank chcete zobrazit. Pokud není zadán, zobrazí se váš rank.
* **Příklad:**
    ```
    /xp rank
    ```
    * Bot zobrazí embed s vaší úrovní, XP a progres barem.

#### b. Zobrazení XP žebříčku: `/xp top`
Zobrazí žebříček uživatelů s nejvíce XP na serveru.

* **Jak použít:**
    ```
    /xp top
    ```
* **Co se stane:** Bot odešle embed s top uživateli. Pokud je uživatelů více než 10, objeví se tlačítka pro procházení stránek.

### 3. Moderační příkazy (pouze pro Moderátory)

#### a. Přidání XP uživateli: `/xp pridat_xp`
Ručně přidá zadané množství XP bodů konkrétnímu uživateli.

* **Jak použít:**
    ```
    /xp pridat_xp uzivatel:<@uživatel> mnozstvi:<počet_xp>
    ```
* **Parametry:**
    * `uzivatel`: Uživatel, kterému chcete přidat XP.
    * `mnozstvi`: Počet XP bodů k přidání (musí být kladné číslo).
* **Příklad:**
    ```
    /xp pridat_xp uzivatel:@JanNovak mnozstvi:500
    ```
    * Bot potvrdí přidání XP a informuje o nové úrovni, pokud k ní došlo.

#### b. Nastavení úrovně uživateli: `/xp nastavit_uroven`
Ručně nastaví úroveň konkrétnímu uživateli. XP body se automaticky přepočítají na základě nastavené úrovně.

* **Jak použít:**
    ```
    /xp nastavit_uroven uzivatel:<@uživatel> uroven:<číslo_úrovně>
    ```
* **Parametry:**
    * `uzivatel`: Uživatel, kterému chcete nastavit úroveň.
    * `uroven`: Číslo úrovně, na kterou chcete uživatele nastavit (nemůže být záporné).
* **Příklad:**
    ```
    /xp nastavit_uroven uzivatel:@PetraDvorakova uroven:5
    ```
    * Bot potvrdí nastavení úrovně a celkové XP.

---