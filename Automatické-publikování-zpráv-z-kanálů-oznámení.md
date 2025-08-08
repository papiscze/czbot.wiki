# 📢 Automatické publikování zpráv z kanálů oznámení

Tento modul vám umožňuje automaticky **zveřejňovat (publish)** zprávy z vybraných Discord **kanálů oznámení (Announcement Channels)**. Když je zpráva zveřejněna, může být automaticky šířena na jiné servery, které váš kanál oznámení sledují. To je ideální pro důležité novinky, aktualizace a oznámení, které chcete rychle rozšířit.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce automatického publikování zpráv správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět zprávy v kanálech oznámení.
* **Spravovat webhooky/kanály**: Může být potřeba pro plnou funkčnost kanálů oznámení (i když explicitně není potřeba pro `message.publish()`, obecně pomáhá správné funkci bota v těchto kanálech).
* **Posílat zprávy**: Aby bot mohl odesílat zprávy (i když zde spíše *zveřejňuje* než *odesílá*).
* **Spravovat zprávy / Publikovat zprávy**: Toto je **klíčové oprávnění** pro tuto funkci. Bez něj bot nemůže zprávy zveřejňovat.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).

---

## 💡 Co umí modul automatického publikování?

* **Automatické zveřejňování**: Jakmile je zpráva odeslána do sledovaného kanálu oznámení, bot ji automaticky zveřejní.
* **Snadné nastavení**: Jednoduché příkazy pro přidávání a odebírání kanálů ze sledování.
* **Přehled sledovaných kanálů**: Můžete si kdykoli zkontrolovat, které kanály bot automaticky zveřejňuje.

---

## 🚀 Jak používat modul automatického publikování?

Všechny příkazy pro správu automatického publikování jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat nastavení pro důležité kanály oznámení.

### 1. Přidání kanálu k automatickému publikování: `/publishadd`

Tento příkaz řekne botovi, aby automaticky zveřejňoval všechny zprávy odeslané do vybraného kanálu oznámení.

* **Jak použít:** Napište do chatu `/publishadd` a Discord vám nabídne pole k vyplnění:

    * `channel`: Vyberte **kanál oznámení** (Announcement Channel), který chcete přidat. Ujistěte se, že se jedná o skutečný kanál oznámení, který umožňuje publikování.

* **Příklad:**
    ```
    /publishadd channel:#důležité-oznámení
    ```
* **Co se stane:** Bot potvrdí, že kanál `#důležité-oznámení` byl přidán k automatickému zveřejňování. Od této chvíle budou všechny nové zprávy v tomto kanálu automaticky publikovány.

---

### 2. Odebrání kanálu z automatického publikování: `/publishremove`

Použijte tento příkaz, pokud nechcete, aby bot automaticky zveřejňoval zprávy z určitého kanálu oznámení.

* **Jak použít:** Napište do chatu `/publishremove` a zadejte:

    * `channel`: Vyberte **kanál oznámení**, který chcete odebrat ze sledování.

* **Příklad:**
    ```
    /publishremove channel:#staré-oznámení
    ```
* **Co se stane:** Bot potvrdí, že kanál `#staré-oznámení` byl odebrán z automatického zveřejňování. Nové zprávy v tomto kanálu už nebudou automaticky publikovány.

---

### 3. Zobrazení seznamu sledovaných kanálů: `/publishlist`

Tento příkaz vám ukáže, které kanály oznámení váš server aktuálně sleduje pro automatické publikování.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /publishlist
    ```
* **Co se stane:** Bot vypíše seznam všech kanálů, které má server nastavené pro automatické publikování. Pokud nejsou sledovány žádné kanály, bot vám to oznámí.

---

### Jak to funguje v praxi?

Jakmile je kanál přidán do seznamu sledovaných (`/publishadd`), bot bude **naslouchat všem novým zprávám** v tomto kanálu. Pokud je odeslána nová zpráva (a není to zpráva od bota a nebyla již dříve zveřejněna), bot automaticky zavolá funkci pro zveřejnění zprávy.

Pokud má bot správná oprávnění (zejména "Spravovat zprávy" nebo "Publikovat zprávy") a kanál je skutečně kanál oznámení, zpráva se objeví jako "Zveřejněná" a bude dostupná pro sledování jinými servery.

_Pokud se jedná o zprávu od bota (bot vloží do kanálu oznámení zprávu) - Taková zpráva se automaticky nepublikuje. Automatická publikace zpráv se pouze týká odeslaných zpráv od uživatelů._

---

Doufáme, že vám tento modul pomůže s efektivním šířením důležitých oznámení! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.