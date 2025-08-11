# 📩 Systém zpětné vazby a návrhů

Tento modul nabízí robustní systém pro sběr **anonymní zpětné vazby** a **veřejných návrhů** od uživatelů vašeho serveru. Je to skvělý způsob, jak získat cenné podněty a nápady od komunity.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl modul správně fungovat, ujistěte se, že bot má na vašem Discord serveru následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat a číst zprávy.
* **Posílat zprávy**: Aby bot mohl odesílat odpovědi na příkazy a oznámení do kanálů.
* **Posílat zprávy do vláken**: Pokud jsou kanály pro zpětnou vazbu/návrhy nastaveny jako vlákna.
* **Spravovat zprávy**: Pro správu reakcí u návrhů.
* **Číst historii zpráv**: Pro získávání a úpravu zpráv s návrhy.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.

---

## 💡 Co systém zpětné vazby a návrhů umí?

### 1. Systém zpětné vazby

* **Anonymní zpětná vazba**: Umožňuje uživatelům posílat zpětnou vazbu bez odhalení jejich identity.
* **Dedikovaný kanál**: Nastavení specifického kanálu, kam se bude veškerá anonymní zpětná vazba odesílat.

### 2. Systém návrhů

* **Veřejné návrhy**: Umožňuje uživatelům odesílat návrhy, které jsou veřejně zobrazeny a mohou být hodnoceny reakcemi (👍/👎).
* **Dedikovaný kanál**: Nastavení specifického kanálu, kam se budou veškeré návrhy odesílat.
* **Správa návrhů moderátory**: Moderátoři mohou schválit nebo zamítnout návrh s uvedením důvodu, a status návrhu se automaticky aktualizuje.

---

## 🚀 Jak používat systém zpětné vazby a návrhů?

Nastavení kanálů pro zpětnou vazbu a návrhy je určeno **pouze pro moderátory serveru**. Běžní uživatelé mohou používat pouze příkazy pro odesílání zpětné vazby a návrhů.

### 1. Systém zpětné vazby

#### a. Nastavení kanálu pro zpětnou vazbu: `/feedback nastavit` (MOD)
Nastaví kanál, do kterého budou odesílány anonymní zpětné vazby.

* **Jak použít:**
    ```
    /feedback nastavit channel:<#kanál>
    ```
* **Parametry:**
    * `channel`: Textový kanál, který bude sloužit pro příjem zpětné vazby.
* **Příklad:**
    ```
    /feedback nastavit channel:#feedback
    ```

#### b. Odeslání anonymní zpětné vazby: `/feedback poslat` (UŽIVATEL)
Odešle vaši zprávu anonymně do nastaveného kanálu zpětné vazby.

* **Jak použít:**
    ```
    /feedback poslat message:<vaše zpráva>
    ```
* **Parametry:**
    * `message`: Text vaší zpětné vazby.
* **Příklad:**
    ```
    /feedback poslat message:Bot je skvělý, ale mohl by mít více příkazů pro hudbu.
    ```
* **Co se stane:** Bot odešle vaši zprávu jako embed do nastaveného kanálu pro zpětnou vazbu, přičemž vaše jméno nebude zobrazeno.

#### c. Odebrání kanálu pro zpětnou vazbu: `/feedback odstranit` (MOD)
Deaktivuje systém zpětné vazby a odstraní nastavený kanál.

* **Jak použít:**
    ```
    /feedback odstranit
    ```
* **Co se stane:** Bot potvrdí odstranění kanálu pro zpětnou vazbu.

### 2. Systém návrhů

#### a. Nastavení kanálu pro návrhy: `/setsuggestionchannel` (MOD)
Nastaví kanál, do kterého budou odesílány veřejné návrhy.

* **Jak použít:**
    ```
    /setsuggestionchannel channel:<#kanál>
    ```
* **Parametry:**
    * `channel`: Textový kanál, který bude sloužit pro příjem návrhů.
* **Příklad:**
    ```
    /setsuggestionchannel channel:#návrhy-serveru
    ```

#### b. Odeslání návrhu: `/suggest` (UŽIVATEL)
Odešle váš návrh do nastaveného kanálu pro návrhy. Návrh bude zobrazen s vaším jménem a bude možné na něj reagovat 👍 nebo 👎.

* **Jak použít:**
    ```
    /suggest suggestion:<váš návrh>
    ```
* **Parametry:**
    * `suggestion`: Text vašeho návrhu.
* **Příklad:**
    ```
    /suggest suggestion:Navrhuji přidat nový kanál pro memy.
    ```
* **Co se stane:** Bot odešle váš návrh jako embed do nastaveného kanálu. Pod zprávu se automaticky přidají reakce 👍 a 👎.

#### c. Schválení nebo zamítnutí návrhu: `/suggestion` (MOD)
Moderátoři mohou pomocí tohoto příkazu schválit nebo zamítnout konkrétní návrh.

* **Jak použít:**
    ```
    /suggestion suggestion_id:<ID_zprávy_návrhu> action:<schválit/zamítnout> response:<důvod_rozhodnutí>
    ```
* **Parametry:**
    * `suggestion_id`: **ID zprávy** s návrhem, kterou chcete spravovat. Toto ID najdete kliknutím pravým tlačítkem na zprávu a vybráním "Kopírovat ID zprávy" (musíte mít povolený Developer Mode v nastavení Discordu).
    * `action`: Vyberte `schválit` nebo `zamítnout`.
    * `response`: Důvod pro schválení nebo zamítnutí návrhu.
* **Příklad:**
    ```
    /suggestion suggestion_id:123456789012345678 action:schválit response:Skvělý nápad, implementujeme!
    ```
    nebo
    ```
    /suggestion suggestion_id:987654321098765432 action:zamítnout response:Již existuje podobný kanál.
    ```
* **Co se stane:** Bot aktualizuje původní zprávu s návrhem, změní její titulek a barvu podle statusu (zelená pro schválené, červená pro zamítnuté) a přidá vaši odpověď a jméno moderátora. Odstraní také reakce 👍/👎.