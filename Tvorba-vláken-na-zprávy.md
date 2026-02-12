# 💬 Vlákna a Moderace kanálů

Tento modul nabízí pokročilé nástroje pro správu diskusí na vašem serveru pomocí **vláken (threads)** a automatických interakcí. Má tři hlavní funkce:
1.  **Automatické vytváření vláken k textovým zprávám**, s možností nastavení úvodního textu.
2.  **Automatické vytváření vláken k fotkám a médiím**, s moderací obsahu, která zajišťuje, že se v daném kanále publikují pouze obrázky, videa nebo odkazy na média, a diskuze probíhá výhradně ve vláknech.
3.  **Automatické reakce**, které umožňují botovi okamžitě reagovat na zprávy v kanálu vybranými emoji.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce vláken a reakcí správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat nové zprávy.
* **Posílat zprávy**: Aby bot mohl odeslat úvodní zprávu do vlákna a varovné zprávy.
* **Spravovat vlákna**: Toto je **klíčové oprávnění**. Bez něj bot nemůže vytvářet ani spravovat vlákna.
* **Spravovat zprávy**: Nezbytné pro mazání zpráv, které neodpovídají pravidlům (textové zprávy bez médií).
* **Přidávat reakce**: Nutné pro funkci automatických reakcí.
* **Číst historii zpráv**: Aby bot mohl načíst zprávy a zkontrolovat jejich obsah.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.

---

## 💡 Co umí modul vláken a reakcí?

### Funkce pro textové zprávy (s úvodním textem)
* **Automatické vytváření vláken**: Ke každé nové zprávě v nastaveném kanálu bot automaticky vytvoří vlákno.
* **Vlastní úvodní zpráva**: Můžete definovat text, který bot automaticky vloží jako první zprávu do každého nově vytvořeného vlákna.

### Funkce pro fotky a média (s moderací obsahu)
* **Automatické vytváření vláken k médiím**: Bot vytvoří vlákno pod zprávami s přílohami nebo odkazy (YouTube, Twitch, Instagram, TikTok).
* **Moderace kanálu**: Jsou povoleny pouze zprávy s médii. Ostatní textové zprávy jsou smazány, **pokud autor nemá přidělenou roli s výjimkou**.
* **Výjimky pro role**: Můžete nastavit role (např. moderátoři), kterým bot texty mazat nebude.
* **Volitelná tvorba vláken**: Můžete se rozhodnout, zda chcete u médií jen mazat text, nebo i tvořit vlákna (příkaz `/vlakna setthreads`).

### Funkce automatických reakcí
* **Okamžitá interakce**: Bot na každou zprávu v kanálu přidá nastavená emoji.
* **Chybová hlášení**: Pokud bot nemá v kanálu práva na reakce, automaticky o tom pošle zprávu do vašeho logovacího kanálu.

---

## 🚀 Jak používat modul?

Všechny příkazy pro správu jsou určeny **pouze pro moderátory serveru**.

### 1. Nastavení vláken k textovým zprávám

* **Aktivace a text**: `/vlaknatext add channel:<#kanál> text:<váš text>`
    * Pro nový řádek použijte `\n`.
* **Seznam**: `/vlakna textlist` - Vypíše kanály s aktivním textovým vláknem.
* **Odebrání**: `/vlakna textremove channel:<#kanál>`

### 2. Nastavení vláken k fotkám a médiím

* **Aktivace moderace**: `/vlakna add channel:<#kanál> tvorba_vlakna:True/False`
    * Parametr `tvorba_vlakna` určuje, zda se pod každou fotkou založí vlákno.
* **Nastavení výjimek**: `/vlakna role akce:Pridat/Odebrat channel:<#kanál> role:@role`
    * Umožní vybraným rolím psát textové zprávy bez smazání.
* **Změna chování vláken**: `/vlakna setthreads channel:<#kanál> povolit_tvorbu:True/False`
    * Změní nastavení tvorby vláken u již existující moderace.
* **Seznam**: `/vlakna list` - Ukáže moderované kanály, stav vláken a seznam rolí s výjimkou.
* **Odebrání**: `/vlakna remove channel:<#kanál>`

### 3. Nastavení automatických reakcí

* **Přidání reakce**: `/reakce add channel:<#kanál> emoji:<emoji>`
    * Bot začne na každou zprávu v kanálu přidávat toto emoji.
* **Seznam reakcí**: `/reakce list` - Přehled všech nastavených reakcí na serveru.
* **Odebrání**: `/reakce remove channel:<#kanál> emoji:<emoji>`

---

### Jak to funguje v praxi?

#### Pro fotky a média s moderací
Pokud je kanál přidán pomocí `/vlakna add`, bot naslouchá novým zprávám:
1.  **Zpráva obsahuje média**: Bot vytvoří vlákno (pokud je to povoleno).
2.  **Zpráva je čistý text**:
    * Bot zkontroluje, zda má autor roli nastavenou v `/vlakna role`.
    * Pokud **má** výjimku: Zpráva zůstane v kanálu.
    * Pokud **nemá** výjimku: Bot zprávu smaže a pošle autorovi upozornění do soukromé zprávy (DM).

#### Pro automatické reakce
Bot se pokusí přidat emoji hned po odeslání zprávy uživatelem. Pokud bot narazí na chybu (např. mu někdo odebral práva v konkrétním kanálu), pošle upozornění administrátorům do logu, aby věděli, kde je potřeba práva opravit.

---

Doufáme, že vám tento komplexní modul pomůže efektivněji spravovat diskuse a udržovat pořádek na vašem serveru!