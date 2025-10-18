# 🌐 Lokalizace a jazyková nastavení (Localization and Language Settings)

Tento modul umožňuje uživatelům a administrátorům serveru nastavit preferovaný jazyk, ve kterém s nimi bude bot komunikovat. Jazyk lze nastavit buď **globálně pro celý server** (nastavení má přednost pro všechny, kteří nemají nastavený osobní jazyk), nebo **osobně pro jednotlivé uživatele**.

---

## 🇨🇿 Česká Dokumentace

### ⚙️ Správa jazyka

Všechny příkazy pro správu jazyka jsou sdruženy pod hlavním příkazem `/lokalizace`.

#### 1. Nastavení jazyka pro celý server

Tento příkaz mohou používat pouze **administrátoři** s oprávněním `Spravovat server`. Nastavený jazyk bude použit pro všechny zprávy, které bot odesílá do veřejných kanálů, a jako výchozí jazyk pro všechny členy.

* **Příkaz**: `/lokalizace server`
* **Popis**: Nastaví výchozí jazyk bota pro daný server.
* **Parametry**:
    * `kod_jazyka`: Vyberte nový kód jazyka ze seznamu (např. **Čeština (cs)** nebo **English (en)**).
* **Příklad použití**:
    ```
    /lokalizace server kod_jazyka:cs
    ```
* **Odpověď bota (při úspěchu)**:
    ```
    ✅ Jazyk pro Server byl úspěšně nastaven na CS.
    ```

#### 2. Nastavení osobního jazyka pro uživatele

Tento příkaz může použít **kterýkoli uživatel** k nastavení svého vlastního, osobního preferovaného jazyka. Osobní nastavení **přepisuje** nastavení serveru.

* **Příkaz**: `/lokalizace uzivatel`
* **Popis**: Nastaví váš osobní jazyk pro interakci s botem.
* **Parametry**:
    * `kod_jazyka`: Vyberte nový kód jazyka ze seznamu (např. **Čeština (cs)** nebo **English (en)**).
* **Příklad použití**:
    ```
    /lokalizace uzivatel kod_jazyka:en
    ```
* **Odpověď bota (ephemeralní, vidíte jen vy)**:
    ```
    ✅ Jazyk pro Vás byl úspěšně nastaven na EN.
    ```

---

## 🇬🇧 English Documentation

### ⚙️ Language Management

All language management commands are grouped under the main command `/localization`.

#### 1. Set Server Language

This command can only be used by **administrators** with the `Manage Server` permission. The set language will be used for all messages the bot sends to public channels and as the default language for all members.

* **Command**: `/localization server`
* **Description**: Sets the bot's default language for the entire server.
* **Parameters**:
    * `language_code` (`kod_jazyka`): Select the new language code from the list (e.g., **Čeština (cs)** or **English (en)**).
* **Usage Example**:
    ```
    /localization server language_code:en
    ```
* **Bot's Response (on success)**:
    ```
    ✅ Language for Server has been successfully set to EN.
    ```

#### 2. Set Personal User Language

This command can be used by **any user** to set their own, personal preferred language. Personal settings **override** the server setting.

* **Command**: `/localization user`
* **Description**: Sets your personal language for bot interactions.
* **Parameters**:
    * `language_code` (`kod_jazyka`): Select the new language code from the list (e.g., **Čeština (cs)** or **English (en)**).
* **Usage Example**:
    ```
    /localization user language_code:cs
    ```
* **Bot's Response (ephemeral, visible only to you)**:
    ```
    ✅ Language for You has been successfully set to CS.
    ```