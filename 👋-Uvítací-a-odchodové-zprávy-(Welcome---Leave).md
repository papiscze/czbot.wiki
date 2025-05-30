# 👋 Uvítací a odchodové zprávy

Náš bot může automaticky vítat nové členy a oznamovat odchod těch stávajících. To pomáhá udržet server přátelský a informovaný. Můžete si vybrat speciální kanál, kam se tyto zprávy budou posílat.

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
* **Vyhrazený kanál pro zprávy**: Můžete si zvolit konkrétní textový kanál, kam se všechny tyto zprávy budou posílat.

---

## 🚀 Jak používat uvítací a odchodové zprávy?

Všechny příkazy pro nastavení uvítacích a odchodových zpráv jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat nastavení zpráv na serveru.

### 1. Nastavení uvítacího kanálu: `/setwelcomechannel`

Tento příkaz nastaví, do kterého kanálu bot bude posílat uvítací a odchodové zprávy.

* **Jak použít:** Napište do chatu `/setwelcomechannel` a Discord vám nabídne pole k vyplnění:

    * `channel`: Vyberte **textový kanál** na vašem serveru, kam se mají tyto zprávy posílat.

* **Příklad:**
    ```
    /setwelcomechannel channel:#uvitaci-zpravy
    ```
* **Co se stane:** Bot potvrdí, že kanál `#uvitaci-zpravy` (nebo jiný, který jste vybrali) byl nastaven pro uvítací a odchodové zprávy.

---

### 2. Získání aktuálního uvítacího kanálu: `/getwelcomechannel`

Tento příkaz vám ukáže, který kanál je aktuálně nastaven pro uvítací a odchodové zprávy.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /getwelcomechannel
    ```
* **Co se stane:** Bot vám odpoví, který kanál je nastaven (např. "Aktuální welcome kanál je #uvitaci-zpravy.") nebo že žádný kanál není nastaven.

---

### 3. Odstranění uvítacího kanálu: `/removewelcomechannel`

Pokud chcete přestat používat funkci uvítacích a odchodových zpráv nebo změnit kanál, můžete tímto příkazem stávající nastavení zrušit.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /removewelcomechannel
    ```
* **Co se stane:** Bot potvrdí, že nastavený uvítací kanál byl odstraněn. Poté už nebude posílat žádné zprávy o příchodech nebo odchodech členů. Pokud chcete nastavit nový kanál, použijte `/setwelcomechannel` znovu.

---

### 4. Co se stane, když se někdo připojí nebo odejde?

* **Příklad uvítací zprávy (když se někdo připojí):**
    ```
    @NovyClen dorazil k nám na server. User ID: 123456789012345678 | Stáří účtu: 30 dní
    ```
    * **Vysvětlení:** Bot zmíní nového člena, zobrazí jeho unikátní Discord ID a informuje o stáří jeho Discord účtu (kolik dní je účet aktivní).

* **Příklad odchodové zprávy (když někdo odejde):**
    ```
    JmenoUzivatele odešel z tohoto serveru, čus! User ID: 123456789012345678
    ```
    * **Vysvětlení:** Bot oznámí jméno uživatele, který opustil server, a jeho Discord ID.

---

Doufáme, že vám tento průvodce pomůže efektivně využívat funkce uvítacích a odchodových zpráv našeho bota! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.