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

---

## Jak zobrazit statistiky serveru?

Pro zobrazení statistik serveru použijte jednoduchý příkaz:

### `/stats`

Tento příkaz zobrazí přehledné statistiky serveru přímo v Discordu. Můžete si vybrat časové období, za které chcete statistiky vidět:

* **`/stats` (bez dalšího textu)**: Zobrazí statistiky za **posledních 24 hodin**.
* **`/stats period:Posledních 7 dní`**: Zobrazí statistiky za **posledních 7 dní**.
* **`/stats period:Poslední měsíc`**: Zobrazí statistiky za **poslední měsíc** (přibližně 30 dní).
* **`/stats period:Celková doba`**: Zobrazí statistiky za **celou dobu**, co bot sbírá data na serveru.

---

## Co uvidíte ve statistikách?

Když použijete příkaz `/stats`, bot vám pošle přehlednou zprávu (tzv. "Embed") s následujícími informacemi:

* **Celkem členů (aktuálně)**: Aktuální počet členů na serveru.
* **Online stavy (aktuálně)**: Rozdělení členů podle jejich online statusu (online, neaktivní, nerušit, offline) v reálném čase.
* **Aktivita serveru**:
    * **Připojení**: Kolik nových členů přišlo v daném období.
    * **Odpojení**: Kolik členů odešlo v daném období.
    * **Zprávy celkem**: Celkový počet zpráv odeslaných v daném období.
* **🏆 Top 3 kanály (podle zpráv)**: Seznam tří nejaktivnějších textových kanálů s počtem zpráv v daném období.
* **👑 Top 3 uživatelé (podle zpráv)**: Seznam tří nejaktivnějších členů s počtem odeslaných zpráv v daném období.
* **Sběr dat**: Informace o tom, od kdy bot začal sbírat data.

Všechny časy a data ve statistikách jsou zobrazeny v **Pražské časové zóně**, abyste měli co nejpřesnější přehled o dění na serveru.

---

Doufáme, že vám modul statistik pomůže lépe porozumět aktivitě na vašem serveru a dělat informovanější rozhodnutí o jeho správě!