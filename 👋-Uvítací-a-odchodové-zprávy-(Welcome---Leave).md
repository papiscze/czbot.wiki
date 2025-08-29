# 👋 Uvítací a odchodové zprávy

Náš bot může automaticky vítat nové členy a oznamovat odchod těch stávajících. To pomáhá udržet server přátelský a informovaný. Nyní si navíc můžete vybrat, jestli se zprávy o odchodu budou posílat do stejného kanálu, nebo do jiného, určeného speciálně pro tyto účely.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce uvítacích a odchodových zpráv správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat, a také v rámci celého serveru:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět kanál, kam má posílat zprávy.
* **Posílat zprávy**: Aby bot mohl odesílat uvítací a odchodové zprávy.
* **Vkládat odkazy**: Není přímo nutné pro tuto funkci, ale dobré mít pro celkovou funkčnost bota.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).

---

## 💡 Co umí modul uvítacích/odchodových zpráv?

* **Automatické přivítání nových členů**: Bot automaticky pošle zprávu, když se někdo připojí k vašemu serveru. Zpráva obsahuje zmínku o novém členovi, jeho ID a stáří jeho Discord účtu.
* **Oznámení o odchodu členů**: Bot informuje, když někdo opustí server, s jeho jménem a ID.
* **Vyhrazené kanály pro zprávy**: Můžete si zvolit konkrétní textový kanál, kam se budou posílat uvítací zprávy, a volitelně i jiný kanál pro zprávy o odchodu.

---

## 🚀 Jak používat uvítací a odchodové zprávy?

Všechny příkazy pro nastavení uvítacích a odchodových zpráv jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat nastavení zpráv na serveru.

### 1. Nastavení uvítacího a odchodového kanálu: `/welcome set`

Tento příkaz nastaví, do kterého kanálu bot bude posílat uvítací zprávy. Navíc můžete volitelně určit i jiný kanál pro zprávy o odchodu.

* **Jak použít:** Napište do chatu `/welcome set` a Discord vám nabídne pole k vyplnění:
    * `welcome_channel`: Vyberte **textový kanál**, kam se mají posílat uvítací zprávy.
    * `leave_channel` (volitelný): Vyberte **jiný textový kanál**, kam se budou posílat zprávy o odchodu. Pokud tento parametr necháte prázdný, budou se zprávy o odchodu posílat do stejného kanálu jako uvítací zprávy.

* **Příklady:**
    ```
    /welcome set welcome_channel:#uvitaci-zpravy
    ```
    * Co se stane: Bot potvrdí, že kanál `#uvitaci-zpravy` byl nastaven pro oba typy zpráv.

    ```
    /welcome set welcome_channel:#prichody leave_channel:#odchody
    ```
    * Co se stane: Bot potvrdí, že uvítací zprávy se budou posílat do `#prichody` a zprávy o odchodu do `#odchody`.

---

### 2. Zobrazení aktuálního nastavení: `/welcome show`

Tento příkaz vám ukáže, které kanály jsou aktuálně nastaveny pro uvítací a odchodové zprávy.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /welcome show
    ```
* **Co se stane:** Bot vám odpoví, který kanál je nastaven (nebo že žádný kanál není nastaven). Pokud máte nastavený samostatný kanál pro odchody, zobrazí se i on.

---

### 3. Odstranění kanálů: `/welcome remove`

Pokud chcete přestat používat tuto funkci, tento příkaz odstraní nastavení uvítacího i odchodového kanálu najednou.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /welcome remove
    ```
* **Co se stane:** Bot potvrdí, že obě nastavení kanálů byla odstraněna. Poté už nebude posílat žádné zprávy o příchodech nebo odchodech.

---

### 4. Co se stane, když se někdo připojí nebo odejde?

* **Příklad uvítací zprávy (když se někdo připojí):**
    ```
    NovyClen dorazil k nám na server. User ID: 123456789012345678 | Stáří účtu: 30 dní
    ```

* **Příklad odchodové zprávy (když někdo odejde):**
    ```
    JmenoUzivatele odešel z tohoto serveru, čus! User ID: 123456789012345678
    Počet členů nyní: 123
    ```

---

Doufáme, že vám tento průvodce pomůže efektivně využívat funkce našeho bota! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.