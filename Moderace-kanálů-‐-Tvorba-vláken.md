# 💬 Vlákna a Moderace kanálů

Tento modul nabízí pokročilé nástroje pro správu diskusí na vašem serveru pomocí **vláken (threads)**. Má tři hlavní funkce:
1.  **Automatické vytváření vláken k textovým zprávám**, s možností nastavení úvodního textu.
2.  **Automatické vytváření vláken k fotkám a médiím**, s moderací obsahu, která zajišťuje, že se v daném kanále publikují pouze obrázky, videa nebo odkazy na média, a diskuze probíhá výhradně ve vláknech.
3.  **Automatické reakce**, které umožňují botovi okamžitě reagovat na zprávy v kanálu vybranými emoji.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla funkce vláken správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat nové zprávy.
* **Posílat zprávy**: Aby bot mohl odeslat úvodní zprávu do vlákna (u textových zpráv) a varovné zprávy (u vláken k fotkám/médiím).
* **Spravovat vlákna**: Toto je **klíčové oprávnění** pro obě funkce. Bez něj bot nemůže vytvářy, spravovat ani archivovat vlákna.
* **Spravovat zprávy**: Pro funkci "Vlákna k fotkám a médiím" je toto oprávnění nezbytné, aby bot mohl mazat zprávy, které neodpovídají nastaveným pravidlům (textové zprávy bez příloh/odkazů).
* **Přidávat reakce**: Nezbytné pro modul automatických reakcí.
* **Číst historii zpráv**: Aby bot mohl načíst zprávy a zkontrolovat jejich obsah.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).

---

## 💡 Co umí modul vláken?

### Funkce pro textové zprávy (s úvodním textem)

* **Automatické vytváření vláken**: Ke každé nové zprávě v nastaveném kanálu bot automaticky vytvoří vlákno.
* **Vlastní úvodní zpráva**: Můžete definovat text, který bot automaticky vloží jako první zprávu do každého nově vytvořeného vlákna.
* **Dynamický název vlákna**: Název vlákna automaticky obsahuje jméno autora původní zprávy pro lepší přehlednost (např. `Vlákno uživatele [jméno autora]`).

### Funkce pro fotky a média (s moderací obsahu)

* **Automatické vytváření vláken k médiím**: Bot vytvoří vlákno pod zprávami, které obsahují **obrázky, videa (přílohy)** nebo **odkazy na podporované mediální platformy** (YouTube, Twitch, Instagram, TikTok).
* **Moderace kanálu**: V nastavených kanálech jsou povoleny **pouze zprávy s přílohami (fotky, videa) nebo mediálními odkazy**. Všechny ostatní textové zprávy jsou automaticky smazány a autor je upozorněn, aby pro diskuzi použil vlákno.
* **Výjimky pro role**: Můžete definovat role (např. moderátoři), kterým bot zprávy mazat nebude, i když pošlou jen text. **Při nastavování lze nyní uvést až 3 role současně.**
* **Vlákno pro diskuzi**: Vytvořená vlákna slouží jako místo pro diskuzi k danému mediálnímu obsahu, udržují hlavní kanál čistý a přehledný.
* **Dynamický název vlákna**: Název vlákna je generován podle typu obsahu a autora (např. `Diskuze k příspěvku od [jméno autora]` nebo `Diskuze k odkazu [jméno autora]`).

### Funkce pro automatické reakce

* **Automatické emoji**: Bot na každou novou zprávu v kanálu okamžitě přidá vámi zvolená emoji. Ideální pro hlasování nebo potvrzení přečtení.

---

## 🚀 Jak používat modul vláken?

Všechny příkazy pro správu vláken jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat tato nastavení.

### 1. Nastavení vláken k textovým zprávám

Tato sada příkazů slouží k automatickému vytváření vláken pod **každou** zprávou v kanálu a vkládání úvodního textu.

#### a. Nastavení úvodního textu pro vlákna: `/vlaknatext add`

Tento příkaz aktivuje automatické vytváření vláken pod každou novou zprávou v daném kanálu a nastaví úvodní zprávu pro tato vlákna.

* **Jak použít:** Napište do chatu `/vlaknatext add` a Discord vám nabídne pole k vyplnění:
    * `channel`: Vyberte **textový kanál**, ve kterém chcete aktivovat automatické vytváření vláken.
    * `text`: Zadejte **text zprávy**, který bot odešle jako první zprávu do nového vlákna.
        * Pro **nový řádek** v textu použijte `\n`. Například: `Toto je první řádek.\nToto je druhý řádek.`

* **Příklad:**
    ```
    /vlaknatext add channel:#návrhy text:Děkujeme za váš nápad! Prosím, rozveďte ho v tomto vlákně.
    ```
* **Co se stane:** Bot potvrdí, že text pro vlákna byl nastaven. Od této chvíle budou pod každou novou zprávou v `#návrhy` automaticky vznikat vlákna s touto úvodní zprávou.
    * **Důležité:** Pokud je pro kanál již nastaven text, musíte ho nejprve odebrat pomocí `/vlakna textremove`, než budete moci nastavit nový.

#### b. Výpis kanálů s nastaveným textem pro vlákna: `/vlakna textlist`

Tento příkaz vám ukáže seznam všech kanálů, pro které je aktivováno automatické vytváření vláken s úvodním textem.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /vlakna textlist
    ```
* **Co se stane:** Bot vypíše všechny kanály s nastaveným textem pro vlákna a zobrazí i samotný text. Pokud nejsou žádné kanály nastaveny, bot vás na to upozorní.

#### c. Odebrání nastaveného textu pro vlákna: `/vlakna textremove`

Použijte tento příkaz, pokud už nechcete, aby bot automaticky vytvářel vlákna s úvodní zprávou v daném kanálu.

* **Jak použít:** Napište do chatu `/vlakna textremove` a zadejte:
    * `channel`: Vyberte **textový kanál**, ze kterého chcete automatické vytváření vláken odebrat.

* **Příklad:**
    ```
    /vlakna textremove channel:#návrhy
    ```
* **Co se stane:** Bot potvrdí, že nastavený text a tím i automatické vytváření vláken byly z kanálu odstraněny.

---

### 2. Nastavení vláken k fotkám a médiím (s moderací obsahu)

Tato sada příkazů slouží k automatickému vytváření vláken pod zprávami s obrázky/videy/odkazy a zároveň moderuje kanál tak, aby v něm byla povolena pouze média.

#### a. Přidání kanálu pro moderaci vláken k fotkám/médiím: `/vlakna add`

Tento příkaz aktivuje moderaci kanálu, kde se budou automaticky vytvářet vlákna pouze pod zprávami s přílohami nebo mediálními odkazy. Jakákoli jiná textová zpráva bude smazána.

* **Jak použít:** Napište do chatu `/vlakna add` a Discord vám nabídne pole k vyplnění:
    * `channel`: Vyberte **textový kanál**, který chcete nastavit pro tento typ moderace a vláken.
    * `tvorba_vlakna`: (Volitelné) Vyberte True/False, zda chcete, aby bot automaticky vytvářel pod médii vlákna.
    * `role1`, `role2`, `role3`: (Volitelné) Vyberte až tři role, které mají výjimku z moderace a bot jim nebude mazat textové zprávy.

* **Příklad:**
    ```
    /vlakna add channel:#obrázky-a-videa tvorba_vlakna:True role1:@Admin role2:@VIP
    ```
* **Co se stane:** Bot potvrdí, že kanál `#obrázky-a-videa` byl přidán k moderaci. Od této chvíle budou v tomto kanále povoleny pouze zprávy s médii, a pod nimi se (volitelně) budou vytvářet vlákna. Zároveň budou uloženy ID rolí s výjimkou.

#### c. Správa vláken a hromadná úprava výjimek: `/vlakna setthreads`

Umožňuje změnit chování tvorby vláken v kanálu, který už je v moderaci přidán, a hromadně spravovat seznam rolí s výjimkou pomocí akcí.

* **Jak použít:** Napište `/vlakna setthreads` a Discord vám nabídne pole k vyplnění:
    * `channel`: Vyberte moderovaný kanál.
    * `akce`: Vyberte typ úpravy rolí (Přidat vybrané / Odebrat vybrané / Nahradit vše / Smazat vše).
    * `povolit_tvorbu`: Nastavte True/False pro automatickou tvorbu vláken.
    * `role1`, `role2`, `role3`: Role, kterých se vybraná akce týká.

* **Co se stane:** Bot aktualizuje nastavení v databázi i mezipaměti a potvrdí změnu zprávou s aktuálním přehledem stavu vláken a seznamem rolí s výjimkou.

#### d. Výpis moderovaných kanálů: `/vlakna list`

Tento příkaz zobrazí přehled všech kanálů, které bot v současnosti moderuje pro média.

* **Jak použít:** Jednoduše napište do chatu `/vlakna list`.
* **Co se stane:** Bot vypíše názvy všech moderovaných kanálů, informaci o tom, zda v nich tvoří vlákna, a seznam všech rolí, které mají v daných kanálech udělenou výjimku.

#### e. Odebrání kanálu z moderace: `/vlakna remove`

Pokud chcete moderaci média kanálu úplně zrušit.

* **Jak použít:** Napište `/vlakna remove` a zadejte:
    * `channel`: Vyberte kanál, který chcete z moderace odebrat.

---

### 3. Nastavení automatických reakcí

Umožňuje botovi automaticky reagovat na každou zprávu v kanálu.

#### a. Přidání reakce: `/reactions add`
* **Jak použít:** Napište `/reactions add` a zadejte `channel` a `emoji`.
* **Co se stane:** Bot potvrdí přidání. Každá nová zpráva v tomto kanálu dostane tuto reakci.

#### b. Výpis reakcí: `/reactions list`
* **Jak použít:** Napište `/reactions list`. Bot ukáže přehled všech nastavených reakcí na serveru.

#### c. Odebrání reakce: `/reactions remove`
* **Jak použít:** Napište `/reactions remove` a zadejte `channel` a `emoji`.

---

### Jak funguje automatické vytváření vláken v praxi?

#### Pro textové zprávy (s úvodním textem)
Jakmile je kanál nastaven pomocí `/vlaknatext add`, bot bude **naslouchat všem novým zprávám** v tomto kanálu. Pro každou novou zprávu (která není od bota a již nemá přidělené vlákno) bot:
1.  Vytvoří nové vlákno pod touto zprávou s názvem `Vlákno uživatele [jméno autora]`.
2.  Odešle do nově vytvořeného vlákna vámi definovaný úvodní text.
Tato funkce je perfektní pro kanály podpory, nápady, návrhy nebo FAQ, kde každá původní zpráva zahajuje samostatnou diskusi.

#### Pro fotky a média (s moderací obsahu)
Pokud je kanál přidán pomocí `/vlakna add`, bot bude **naslouchat všem novým zprávám** v tomto kanálu a:
* **Pokud zpráva obsahuje přílohy (obrázky, videa) nebo podporovaný mediální odkaz**, bot pod ní automaticky vytvoří vlákno (pokud je to povoleno). Název vlákna bude `Diskuze k příspěvku od [jméno autora]` nebo `Diskuze k odkazu [jméno autora]`. Toto vlákno slouží pro veškerou diskuzi k danému mediálnímu obsahu.
* **Pokud zpráva neobsahuje přílohy ani podporovaný mediální odkaz**, bot zkontroluje, zda autor nemá roli s výjimkou. Pokud nemá, bot tuto zprávu **automaticky smaže** a upozorní autora v soukromé zprávě (DM), že v tomto kanále jsou povoleny pouze snímky obrazovky, videa nebo odkazy, a že pro diskuzi má použít vlákna.

---

Doufáme, že vám tento komplexní modul pomůže efektivněji spravovat diskuse a udržovat pořádek na vašem serveru! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.