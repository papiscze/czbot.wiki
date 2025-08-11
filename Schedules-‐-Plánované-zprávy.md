# ⏰ Plánované zprávy

Náš bot vám umožňuje naplánovat zprávy, které se mají automaticky odeslat v určitý čas do vybraného kanálu. Můžete nastavit jednorázové zprávy nebo zprávy, které se budou opakovat každý den nebo v konkrétní den v týdnu.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce plánovaných zpráv správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat, a také v rámci celého serveru:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět kanál, kam má posílat zprávy.
* **Posílat zprávy**: Aby bot mohl odesílat naplánované zprávy.
* **Vkládat odkazy**: Není přímo nutné pro tuto funkci, ale dobré mít pro celkovou funkčnost bota.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).

---

## 💡 Co umí modul plánovaných zpráv?

* **Jednorázové zprávy**: Odešlete zprávu v přesný čas a den, a už se nikdy neopakuje.
* **Opakované zprávy**: Nastavte zprávu, která se bude opakovat každý den nebo jen ve vybrané dny v týdnu. Můžete specifikovat, kolikrát se má zpráva opakovat.
* **Správa zpráv**: Můžete snadno vypsat všechny naplánované zprávy a odstranit ty, které už nepotřebujete.
* **Flexibilní nastavení času**: Zprávy se plánují s přesností na minuty.

---

## 🚀 Jak používat modul plánovaných zpráv?

S plánovanými zprávami můžete spravovat komunikaci na serveru efektivněji.

### 1. Naplánování nové zprávy: `/schedules schedule`

Tento příkaz slouží k nastavení nové naplánované zprávy.

* **Jak použít:** Napište do chatu `/schedules schedule` a Discord vám nabídne pole k vyplnění:

    * `zprava`: Zde zadejte **text zprávy**, který má být odeslán.
    * `channel`: Vyberte **textový kanál**, kam má být zpráva odeslána.
    * `time`: Zadejte **čas** ve formátu **HH:MM** (např. `14:30`).
    * `day_of_week`: Zadejte **den v týdnu**, kdy se má zpráva odeslat. Použijte anglické názvy dnů (`monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`) nebo `everyday` pro opakování každý den. Můžete použít i české ekvivalenty (např. `pondělí`, `každý den`).
    * `repeat`: Zadejte **počet opakování**.
        * `0`: Zpráva se odešle jen **jednou** a pak se smaže.
        * `1` a více: Zpráva se odešle zadaný počet opakování a poté se smaže.
        * `999` (nebo libovolné velké číslo): Pro prakticky nekonečné opakování.

* **Příklad jednorázové zprávy (v pátek ve 17:00):**
    ```
    /schedules schedule zprava:Dneska je pátek, užijte si víkend! channel:#obecny time:17:00 day_of_week:friday repeat:0
    ```
* **Příklad denní zprávy (každý den v 9:00, 10 opakování):**
    ```
    /schedules schedule zprava:Dobré ráno, přátelé! channel:#pozrav time:09:00 day_of_week:everyday repeat:10
    ```
* **Příklad týdenní zprávy (každé úterý ve 20:00, dokud ji nesmažete):**
    ```
    /schedules schedule zprava:Nezapomeňte na úterní schůzku! channel:#oznameni time:20:00 day_of_week:tuesday repeat:999
    ```
* **Co se stane:** Bot potvrdí, že zpráva byla naplánována, a zobrazí její unikátní **ID**. Toto ID si uložte, pokud budete chtít zprávu později odstranit nebo se na ni odkazovat.

---

### 2. Výpis naplánovaných zpráv: `/schedules list`

Tento příkaz vám ukáže seznam všech naplánovaných zpráv na serveru.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /schedules list
    ```
* **Co se stane:** Bot vypíše všechny naplánované zprávy.
    * **Běžní uživatelé** uvidí pouze zprávy, které sami naplánovali.
    * **Moderátoři** uvidí všechny naplánované zprávy na serveru, včetně informací o jejich autorech.
    * U každé zprávy uvidíte její **ID**, obsah zprávy, kanál, čas, den, počet zbývajících opakování a autora.

---

### 3. Odstranění naplánované zprávy: `/schedules remove`

Pokud už nepotřebujete, aby se zpráva automaticky odesílala, můžete ji tímto příkazem odstranit.

* **Jak použít:** Napište do chatu `/schedules remove` a zadejte:

    * `message_id`: **ID naplánované zprávy**, kterou chcete odstranit. Toto ID získáte pomocí příkazu `/schedules`.

* **Příklad:**
    ```
    /schedules remove message_id:abcdef12-3456-7890-abcd-ef1234567890
    ```
* **Co se stane:** Bot potvrdí, že zpráva s daným ID byla odstraněna.
    * **Důležité:** Zprávu může odstranit pouze její **autor** nebo **moderátor** serveru.

---

Doufáme, že vám modul plánovaných zpráv pomůže s efektivní komunikací na vašem serveru! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.