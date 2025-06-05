# 🖼️ Modul Vodoznak s vlastním textem na obrázky

Tento modul umožňuje uživatelům **přidávat dynamické vodoznaky na obrázky**, které nahrají na server. Vodoznak automaticky obsahuje informace o serveru, jméně nahrávajícího uživatele a volitelný vlastní text, který uživatel zadá. Je to skvělý způsob, jak ochránit autorská práva nebo přidat kontext k vizuálnímu obsahu.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `Vodoznak` fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Zobrazit kanály** / **Číst zprávy**: Bot potřebuje vidět textové kanály pro příjem příkazů.
* **Posílat zprávy**: Aby bot mohl odeslat zpracovaný obrázek s vodoznakem a případné chybové zprávy.
* **Připojit soubory**: Nezbytné pro odesílání obrázků.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako je `/vodoznak`).

---

## 💡 Co modul umí?

* **Přidání vodoznaku na obrázek**: Jednoduše nahrajte obrázek a bot k němu přidá textový vodoznak.
* **Dynamický vodoznak**: Vodoznak automaticky obsahuje:
    * Název serveru, na kterém byl obrázek nahrán.
    * Jméno uživatele, který obrázek nahrál.
* **Volitelný vlastní text**: Můžete přidat i svůj vlastní popisný text, který se stane součástí vodoznaku.
* **Automatické škálování**: Velikost a pozice vodoznaku se automaticky přizpůsobí rozměrům obrázku, aby byl vždy dobře čitelný a nepřekrýval důležité části obrázku.
* **Pozadí vodoznaku**: Vodoznak má lehké, průhledné tmavé pozadí pro lepší čitelnost na různých typech obrázků.

---

## 🚀 Jak používat modul?

Modul `Vodoznak` má jeden jednoduchý slash příkaz, který mohou používat **všichni členové serveru**.

### 1. Přidání vodoznaku k obrázku: `/vodoznak`

Tento příkaz vám umožní nahrát obrázek a nechat ho automaticky opatřit vodoznakem.

* **Jak použít:** Napište do chatu `/vodoznak` a Discord vám nabídne pole k vyplnění:
    * `image_file`: Klikněte na toto pole a **přiložte obrázek** (pouze soubor obrázku, ne odkaz).
    * `custom_text` (volitelné): Zde můžete zadat **krátký text**, který bude přidán do vodoznaku jako doplňující informace (např. "Moje kresba", "Letní krajina", "Produkt X").

* **Příklad 1 (bez vlastního textu):**
    1.  Napište `/vodoznak`.
    2.  U pole `image_file` přiložte soubor obrázku z vašeho počítače.
    3.  Pole `custom_text` nechte prázdné.
    4.  Stiskněte Enter.

    *Co se stane:* Bot vám odešle zpět váš obrázek s vodoznakem ve formátu:
    `Obrázek nahrán na server [NázevServeru], Autor: [VašeJménoDiscordu]`

* **Příklad 2 (s vlastním textem):**
    1.  Napište `/vodoznak`.
    2.  U pole `image_file` přiložte soubor obrázku z vašeho počítače.
    3.  Do pole `custom_text` zadejte například: `První zkušební obrázek`
    4.  Stiskněte Enter.

    *Co se stane:* Bot vám odešle zpět váš obrázek s vodoznakem ve formátu:
    `Obrázek nahrán na server [NázevServeru], Autor: [VašeJménoDiscordu]. Popis: První zkušební obrázek`

---

Doufáme, že se vám modul Vodoznak bude líbit a pomůže vám s ochranou a sdílením vašich obrázků! Pokud máte nějaké dotazy, neváhejte se zeptat administrátorů serveru.