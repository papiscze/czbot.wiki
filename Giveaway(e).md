# 🎉 Modul Giveaway

Modul **Giveaway** umožňuje administrátorům serveru snadno spravovat a organizovat soutěže (giveawaye) přímo na Discordu. Poskytuje komplexní sadu funkcí pro spouštění, ukončování, opětovné losování a seznam aktivních giveawayů, včetně podpory pro požadované role a minimální úrovně (pokud je integrován systém úrovní bota).

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Giveaway** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru a v kanálech, kde se giveawaye spouštějí, následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanály, aby mohl detekovat příkazy a spravovat zprávy s giveawayi.
* **Posílat zprávy**: Bot potřebuje posílat zprávy o spuštění, ukončení a výsledcích giveawayů.
* **Nahrát soubory**: I když tento modul přímo nenahrává soubory, je to obecně dobré oprávnění pro bota.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako je `/giveaway`).
* **Spravovat zprávy** (`manage_messages`): **Klíčové oprávnění!** Je vyžadováno pro spouštění, ukončování a reroll giveawayů, protože bot potřebuje upravovat zprávy a spravovat reakce.
* **Přidávat reakce**: Bot potřebuje přidávat reakci 🎁 k giveaway zprávě.
* **Číst historii zpráv**: Bot potřebuje číst historii zpráv pro zjištění reakcí účastníků.
* **Odesílat zprávy do soukromých zpráv (DM)**: Pro informování uživatelů, kteří nesplňují požadavky giveawaye.

---

## 💡 Co modul umí?

* **Spouštění nových giveawayů**: Rychle nastavte soutěž s určenou dobou trvání, počtem vítězů a cenou.
* **Požadavky na účastníky**:
    * **Požadovaná role**: Omezte účast na uživatele, kteří mají specifickou roli.
    * **Minimální úroveň**: Omezte účast na uživatele s minimální úrovní (vyžaduje integraci s `xp` cogem bota).
* **Automatické ukončení**: Giveawaye se automaticky ukončí po uplynutí nastavené doby.
* **Předčasné ukončení**: Možnost ručně ukončit giveaway kdykoli.
* **Reroll vítězů**: Pokud se z jakéhokoli důvodu potřebují vybrat noví vítězové, modul to umožní.
* **Seznam aktivních giveawayů**: Získejte přehled o všech probíhajících soutěžích na serveru.
* **Automatická správa databáze**: Bot automaticky vytváří a volitelně maže databázové tabulky pro giveawaye při připojení/opuštění serveru.
* **Zaznamenávání účastníků**: Bot automaticky zaznamenává uživatele, kteří kliknou na reakci 🎁, a kontroluje jejich oprávnění.

---

## 🚀 Jak používat modul?

Modul Giveaway používá **hybridní příkazy**, což znamená, že fungují jako **slash příkazy** (`/`) i jako **prefixové příkazy** (pokud má váš bot prefix, např. `!giveaway`). Pro administraci jsou tyto příkazy omezeny na uživatele s oprávněním `Spravovat zprávy`.

### Základní použití: `/giveaway [podpříkaz]` nebo `!giveaway [podpříkaz]`

### 1. Spuštění nového giveawaye: `/giveaway start`

Tento příkaz spustí novou soutěž v zadaném nebo aktuálním kanále.

* **Příkaz:** `/giveaway start`
* **Parametry:**
    * `duration` (povinné): Doba trvání giveawaye. Podporované formáty:
        * `s` pro sekundy (např. `30s`)
        * `m` pro minuty (např. `10m`)
        * `h` pro hodiny (např. `1h`)
        * `d` pro dny (např. `7d`)
        * Lze kombinovat (např. `1h30m`, `3d12h`). Pokud zadáte jen číslo (např. `60`), bere se to jako sekundy.
    * `winners` (povinné): Počet vítězů. Musí být kladné celé číslo.
    * `prize` (povinné): Název ceny giveawaye (např. "VIP Role", "Minecraft Klíč").
    * `channel` (volitelné): Kanál, kde se má giveaway spustit. Pokud není zadán, spustí se v aktuálním kanále.
    * `required_role` (volitelné): Role, kterou musí mít uživatelé pro účast. Zmíněte roli nebo zadejte její ID.
    * `min_level` (volitelné): Minimální úroveň, kterou musí mít uživatelé pro účast. Vyžaduje, aby byl na botovi načten `xp` cog s funkcí `get_user_level`.

* **Příklady:**
    * `!giveaway start 1h 1 Nitro Boost` (Giveaway na Nitro Boost na 1 hodinu s 1 vítězem v aktuálním kanále)
    * `/giveaway start duration:3d winners:3 prize:Steam Hra channel:#souteze required_role:@Věrný-člen min_level:10` (Giveaway na Steam hru na 3 dny s 3 vítězi v kanále `#souteze`, pouze pro uživatele s rolí "Věrný-člen" a minimální úrovní 10)

### 2. Předčasné ukončení giveawaye: `/giveaway end`

Tento příkaz okamžitě ukončí zadaný giveaway a vybere vítěze.

* **Příkaz:** `/giveaway end`
* **Parametry:**
    * `message_id` (povinné): **ID zprávy** giveawaye, který chcete ukončit. ID zprávy najdete v zápatí embedu giveawaye (např. "Giveaway ID: 1234567890").

* **Příklad:** `/giveaway end message_id:123456789012345678`

### 3. Opětovné vylosování vítězů: `/giveaway reroll`

Tento příkaz vybere nové vítěze pro již ukončený giveaway.

* **Příkaz:** `/giveaway reroll`
* **Parametry:**
    * `message_id` (povinné): **ID zprávy** giveawaye, pro který chcete vybrat nové vítěze.

* **Příklad:** `!giveaway reroll 123456789012345678`

### 4. Zobrazení aktivních giveawayů: `/giveaway seznam`

Tento příkaz zobrazí seznam všech probíhajících giveawayů na serveru.

* **Příkaz:** `/giveaway seznam`
* **Parametry:** Žádné.

* **Příklad:** `/giveaway seznam`

---

### Chování a interakce:

* **Účast v giveawayi**: Uživatelé se účastní kliknutím na reakci 🎁 pod zprávou giveawaye. Bot automaticky přidá nebo odebere jejich účast v databázi.
* **Kontrola oprávnění**: Pokud uživatel klikne na reakci, ale nesplňuje požadavky (role, úroveň), bot automaticky odstraní jeho reakci a pokusí se mu poslat soukromou zprávu s vysvětlením, proč se nemůže zúčastnit.
* **Oznámení vítězů**: Po ukončení giveawaye bot odešle zprávu do kanálu giveawaye s oznámením vítězů a změní embed původní zprávy.
* **Chybové zprávy**: Bot bude informovat o neplatných vstupech nebo chybách při komunikaci s databází.

---

Doufáme, že tento modul vám usnadní pořádání soutěží na vašem serveru! V případě jakýchkoli problémů se ujistěte, že bot má všechna potřebná oprávnění.