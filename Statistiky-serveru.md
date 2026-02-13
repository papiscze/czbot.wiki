# Modul Statistiky

Tato příručka vám pomůže pochopit, jak náš Discord bot sbírá data o aktivitě na vašem serveru a jak můžete tyto statistiky využít pro lepší správu komunity.

---
## Co modul statistik dělá?

Modul statistik automaticky sbírá data o dění na vašem Discord serveru. Zaznamenává důležité události, abyste získali přehled o aktivitě členů. Díky tomu můžete snadno zjistit:

* **Jak moc se na serveru píše**
* **Kteří členové jsou nejaktivnější**
* **Které textové kanály jsou nejpoužívanější**
* **Kolik lidí se připojí nebo odejde ze serveru**
* **Kolik členů je aktuálně online**

Všechna data jsou sbírána automaticky, takže nemusíte nic nastavovat.

---

## Jaké události bot zaznamenává?

Bot sleduje a ukládá následující typy událostí:

* **Odeslání zpráv**: Každá zpráva odeslaná členem serveru (boti se nezapočítávají).
* **Připojení a odchody členů**: Záznamy o nových členech, kteří se připojí, a o členech, kteří server opustí.
* **Aktivita ve hlasových kanálech**: Bot zaznamenává, kdy členové vstoupí do hlasového kanálu a kdy ho opustí, aby mohl vypočítat, jak dlouho v něm byli.
* **Online stavy**: Data o aktuálním rozdělení uživatelů podle jejich online statusu.

---

## Jak zobrazit statistiky serveru?

Pro zobrazení statistik serveru použijte příkaz:

### `/stats show`

Tento příkaz zobrazí přehledné statistiky serveru přímo v Discordu. Můžete si vybrat časové období pomocí volitelného parametru `period`:

| Příkaz | Časové období | Popis |
| :--- | :--- | :--- |
| `/stats show` | **Posledních 24 hodin** | Základní přehled o aktivitě za poslední den (výchozí). |
| `/stats show period:7d` | **Posledních 7 dní** | Týdenní přehled aktivity na serveru. |
| `/stats show period:30d` | **Poslední měsíc** | Měsíční přehled (cca 30 dní). |
| `/stats show period:all` | **Celková doba** | Kompletní statistiky od prvního spuštění modulu. |

---

## Co uvidíte ve statistikách?

Když použijete příkaz `/stats show`, bot vám pošle přehlednou zprávu (tzv. "Embed") s následujícími informacemi:

* **Celkem členů (aktuálně)**: Aktuální počet členů na serveru.
* **Online stavy (aktuálně)**: Rozdělení členů podle jejich online statusu v reálném čase.
* **Aktivita serveru**:
    * **Připojení**: Kolik nových členů přišlo v daném období.
    * **Odpojení**: Kolik členů odešlo v daném období.
    * **Zprávy celkem**: Celkový počet zpráv odeslaných v daném období.
* **🏆 Top 3 kanály (podle zpráv)**: Seznam tří nejaktivnějších textových kanálů.
* **👑 Top 3 uživatelé (podle zpráv)**: Seznam tří nejaktivnějších členů.

Všechny časy a data ve statistikách jsou zobrazeny v **Pražské časové zóně**.

---

## Správa modulu (pro administrátory)

Konfigurační příkazy určené pro správu sběru dat (vyžadují oprávnění **Spravovat server**).

| Příkaz | Akce | Popis |
| :--- | :--- | :--- |
| `/stats enable` | **Zapnutí** | Aktivuje modul a spustí monitorování aktivity serveru. |
| `/stats disable` | **Vypnutí** | Deaktivuje sběr nových dat. Stávající data zůstanou uložena. |
| `/stats reset` | **Smazání dat** | **⚠️ Trvale odstraní** veškeré uložené statistiky z databáze. |

---

Doufáme, že vám modul statistik pomůže lépe porozumět aktivitě na vašem serveru a dělat informovanější rozhodnutí o jeho správě!