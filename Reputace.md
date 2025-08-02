# ⭐ Systém reputace

Náš bot nabízí jednoduchý systém reputace, kde si členové serveru mohou vzájemně udělovat kladné nebo záporné body. Je to skvělý způsob, jak ocenit uživatele za jejich přínos, nebo upozornit na nevhodné chování.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla reputace správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Posílat zprávy**: Aby bot mohl odesílat potvrzení o udělení reputace.
* **Vkládat odkazy**: Aby bot mohl správně zobrazovat uživatele (zmínky).
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).
* **Používat externí emoji**: Není nutné pro funkčnost, ale zlepší vizuální stránku zpráv (např. ⭐, 👎).

---

## 💡 Co umí systém reputace?

* **Udělovat kladné body**: Oceňte uživatele za pomoc, vtip nebo cokoliv pozitivního.
* **Udělovat záporné body**: Použijte s rozvahou k vyjádření nesouhlasu s chováním uživatele.
* **Časové omezení**: Reputaci můžete udělit jen jednou za **12 hodin**, abyste zabránili zneužívání systému.
* **Žebříček reputace**: Podívejte se, kdo má na serveru nejvyšší reputaci!

---

## 🚀 Jak používat systém reputace?

Systém reputace může používat **každý člen** serveru. Je to jednoduché a interaktivní.

### 1. Přidání kladné reputace: `/reputace plus`

Použijte tento příkaz, abyste někomu udělili pozitivní bod reputace.

* **Jak použít:** Napište do chatu `/reputace plus` a Discord vám nabídne pole k vyplnění:

    * `user`: Vyberte **uživatele**, kterému chcete přidat reputaci.

* **Příklad:**
    ```
    /reputace plus user:@Jana
    ```
* **Co se stane:** Bot potvrdí, že jste uživateli `Jana` udělili kladný bod reputace.

    * **Důležité:**
        * Nemůžete si dát reputaci sami sobě.
        * Můžete udělit reputaci jen jednou za **12 hodin**. Pokud se pokusíte udělit reputaci dříve, bot vás upozorní, za jak dlouho můžete znovu.

---

### 2. Přidání záporné reputace: `/reputace minus`

Použijte tento příkaz, abyste někomu udělili záporný bod reputace. **Používejte s rozvahou!**

* **Jak použít:** Napište do chatu `/reputace minus` a Discord vám nabídne pole k vyplnění:

    * `user`: Vyberte **uživatele**, kterému chcete odebrat reputaci.

* **Příklad:**
    ```
    /reputace minus user:@Pavel
    ```
* **Co se stane:** Bot potvrdí, že jste uživateli `Pavel` udělili záporný bod reputace.

    * **Důležité:**
        * Nemůžete si dát reputaci sami sobě.
        * Můžete udělit reputaci jen jednou za **12 hodin**. Pokud se pokusíte udělit reputaci dříve, bot vás upozorní, za jak dlouho můžete znovu.

---

### 3. Zobrazení žebříčku reputace: `/reputace top`

Podívejte se, kdo má na serveru nejvyšší reputaci!

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /reputace top
    ```
* **Co se stane:** Bot zobrazí žebříček uživatelů s nejvyšší reputací. Pokud je seznam dlouhý, můžete listovat mezi stránkami pomocí tlačítek **"⬅️"** a **"➡️"** pod zprávou.

---

Doufáme, že se vám bude systém reputace líbit a pomůže udržovat pozitivní atmosféru na vašem serveru! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.