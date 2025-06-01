# 🎙️ Modul Dočasných Hlasových Kanálů (TempVoice)

Tento modul přináší na váš Discord server dynamickou funkcionalitu **dočasných hlasových kanálů**. Uživatelé si mohou automaticky vytvářet své vlastní hlasové místnosti, které se samy smažou, jakmile z nich odejde tvůrce (nebo poslední uživatel, pokud je tvůrce pryč). To je skvělé pro spontánní schůzky, herní session nebo jakékoli chvíle, kdy potřebujete rychlý a efektivní hlasový prostor.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `TempVoice` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Zobrazit kanály** / **Číst zprávy**: Bot potřebuje vidět textové kanály pro příjem příkazů a hlasové kanály pro sledování uživatelů.
* **Připojit se**: I když se bot nepřipojuje do hlasových kanálů, toto oprávnění je často nutné pro manipulaci s hlasovými kanály.
* **Spravovat kanály** (`manage_channels`): **Toto je klíčové oprávnění!** Bot ho potřebuje k vytváření nových hlasových kanálů, nastavování oprávnění na nich a jejich mazání.
* **Přesouvat členy**: Aby bot mohl přesunout uživatele do nově vytvořeného dočasného kanálu.
* **Ztlumit členy** (`mute_members`): Umožňuje tvůrci dočasného kanálu ztlumit ostatní členy ve svém kanálu.
* **Odhlučnit členy** (`deafen_members`): Umožňuje tvůrci dočasného kanálu odhlučnit ostatní členy ve svém kanálu.

**Důležité**: Pro správné fungování by **role bota měla být v seznamu rolí serveru výše než role členů**, aby mohl efektivně spravovat oprávnění kanálů a přesouvat uživatele.

---

## 💡 Co modul umí?

* **Automatické vytváření kanálů**: Uživatelé se jednoduše připojí do předem nastaveného hlasového kanálu (nazýváme ho "vytvářecí kanál") a bot automaticky vytvoří nový, prázdný, soukromý hlasový kanál.
* **Vlastnictví kanálu**: Uživatel, který kanál vytvořil, se stane jeho "vlastníkem" a získá plná oprávnění pro správu tohoto kanálu (např. přesouvání, ztlumení/odhlučnění členů, úprava názvu/limitu uživatelů kanálu).
* **Soukromí kanálu**: Nově vytvořený kanál je ve výchozím nastavení **skrytý pro `@everyone`** (všechny role) a viditelný pouze pro jeho tvůrce. Vlastník pak může pozvat další uživatele nebo změnit oprávnění kanálu podle potřeby.
* **Automatické mazání**: Když tvůrce (vlastník) dočasného kanálu kanál opustí, kanál je automaticky smazán. Pokud kanál opustí všichni uživatelé a tvůrce už tam není, kanál se také smaže.
* **Persistentní nastavení**: Nastavení "vytvářecího" kanálu je uloženo v databázi, takže zůstane zachováno i po restartu bota.
* **Prevence duplicit**: Pokud uživatel již má aktivní dočasný kanál, bude do něj přesunut namísto vytvoření nového, aby se zabránilo zbytečnému vytváření kanálů.

---

## 🧠 Jak modul funguje v pozadí?

1.  **Tabulka `temp_voice_channels` v databázi**:
    * Modul používá MySQL databázi k uložení ID "vytvářecího" kanálu pro každý Discord server. Tabulka `temp_voice_channels` uchovává `guild_id` (ID serveru) a `create_channel_id` (ID hlasového kanálu, který slouží jako vstupní bod pro vytváření dočasných kanálů).
    * Tato tabulka se automaticky vytvoří při prvním spuštění modulu, pokud ještě neexistuje.
2.  **Sledování změn hlasového stavu (`on_voice_state_update`)**:
    * Bot nepřetržitě monitoruje události `on_voice_state_update`, které se spustí, když se uživatel připojí, odpojí nebo změní hlasový kanál.
    * **Vytvoření kanálu**: Když se uživatel připojí do hlasového kanálu, který je nastaven jako `create_channel_id` pro daný server:
        * Bot nejprve ověří, zda uživatel již nemá aktivní dočasný kanál. Pokud ano, přesune ho do existujícího kanálu.
        * Pokud ne, vytvoří nový hlasový kanál ve stejné kategorii jako "vytvářecí" kanál.
        * Název nového kanálu je automaticky nastaven jako `🎙️ [Jméno uživatele]'s Channel`.
        * Oprávnění kanálu jsou nastavena tak, že `@everyone` (všechny role) kanál nevidí, a tvůrci kanálu jsou přidělena oprávnění pro správu kanálu (např. přesouvání členů, ztlumení).
        * Uživatel je následně přesunut do nově vytvořeného kanálu.
        * Interně si bot udržuje slovník `self.temp_channels = {channel_id: creator_id}` pro sledování aktivních dočasných kanálů a jejich tvůrců.
    * **Smazání kanálu**: Když uživatel opustí hlasový kanál:
        * Pokud byl kanál dočasný a odpojil se z něj jeho tvůrce, kanál je automaticky smazán.
        * Pokud všichni uživatelé opustí dočasný kanál a tvůrce již není přítomen, kanál se také smaže.
3.  **Zpracování chyb**: Modul obsahuje robustní zpracování chyb pro situace, jako je nedostatek oprávnění k vytváření nebo mazání kanálů, a informuje uživatele o případných problémech.

---

## 🚀 Jak používat modul?

### 1. Správa kanálu pro vytváření (pouze pro Moderátory)

#### a. Nastavení "vytvářecího" kanálu: `/voicetempset`
Tento příkaz nastaví konkrétní hlasový kanál, do kterého se uživatelé budou připojovat, aby si vytvořili svůj dočasný kanál.

* **Jak použít:**
    ```
    /voicetempset kanal_id:<ID_hlasoveho_kanalu>
    ```
* **Parametry:**
    * `kanal_id`: **ID** hlasového kanálu, který bude sloužit jako vstupní bod. Pro získání ID kanálu povolte v Discordu "**Režim vývojáře**" (nastavení uživatele -> Pokročilé -> Režim vývojáře), poté klikněte pravým tlačítkem na hlasový kanál a zvolte "**Kopírovat ID**".
* **Příklad:**
    ```
    /voicetempset kanal_id:123456789012345678
    ```
    * Bot odpoví: `Kanál 'NázevKanálu' (ID: '123456789012345678') byl úspěšně nastaven jako kanál pro vytváření dočasných hlasových kanálů pro tento server.`

#### b. Zrušení nastavení "vytvářecího" kanálu: `/voicetempremove`
Tento příkaz odstraní nastavení kanálu pro vytváření dočasných hlasových kanálů pro daný server. Tím se funkce dočasných kanálů deaktivuje.

* **Jak použít:**
    ```
    /voicetempremove
    ```
* **Příklad:**
    ```
    /voicetempremove
    ```
    * Bot odpoví: `Nastavení kanálu pro vytváření dočasných hlasových kanálů bylo úspěšně odstraněno pro tento server. Funkce je nyní deaktivována.`

#### c. Zobrazení aktuálního nastavení kanálu: `/voicetempshow`
Zobrazí, který kanál je aktuálně nastaven pro vytváření dočasných hlasových kanálů na serveru.

* **Jak použít:**
    ```
    /voicetempshow
    ```
* **Příklad:**
    ```
    /voicetempshow
    ```
    * Bot odpoví: `Aktuální kanál pro vytváření dočasných hlasových kanálů pro tento server je: 'Vytvoř si Kanál' (ID: '123456789012345678')` nebo informaci, že kanál není nastaven.

### 2. Používání dočasných kanálů (pro všechny členy)

* **Vytvoření kanálu**: Jednoduše se **připojte** do hlasového kanálu, který byl nastaven jako "vytvářecí" (pomocí `/voicetempset`). Bot automaticky vytvoří nový hlasový kanál a přesune vás do něj.
* **Správa kanálu**: Jako tvůrce kanálu máte plnou kontrolu nad svým dočasným kanálem. Můžete:
    * **Přesouvat** ostatní členy do svého kanálu.
    * **Ztlumit** nebo **odhlučnit** členy.
    * **Změnit název kanálu** (pokud máte oprávnění `Spravovat kanály` na serveru).
    * **Měnit oprávnění kanálu** (např. nastavit ho jako veřejný, pokud máte oprávnění `Spravovat kanály` na serveru).
* **Smazání kanálu**: Jednoduše **opusťte** svůj dočasný hlasový kanál. Jakmile z něj odejdete, kanál bude automaticky odstraněn.

---