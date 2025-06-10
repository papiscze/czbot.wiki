# 🖼️ Vodoznak s vlastním textem na obrázky

Modul **Vodoznak** umožňuje uživatelům snadno přidat informativní vodoznak na obrázky přímo přes Discord. Tento vodoznak automaticky obsahuje informace o serveru a autorovi obrázku. Nově máte také možnost **automaticky vytvořit diskuzní vlákno** k odeslanému obrázku, což je skvělé pro udržení pořádku a cílené diskuze. Zajišťuje transparentnost, originalitu a organizaci sdílených obrázků.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Vodoznak** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanály, aby mohl detekovat příkazy.
* **Posílat zprávy**: Bot potřebuje posílat odpovědi a výsledné obrázky.
* **Nahrát soubory**: Bot potřebuje nahrát upravený obrázek zpět na Discord.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako je `/vodoznak`).
* **Spravovat vlákna** (`manage_threads`): **Toto je klíčové oprávnění pro novou funkci vláken!** Bot ho potřebuje k vytváření diskuzních vláken k odeslaným obrázkům.

---

## 💡 Co modul umí?

* **Přidání vodoznaku na obrázky**: Hlavní funkcí je přidání textového vodoznaku na jakýkoli přiložený obrázek.
* **Automatické informace**: Vodoznak automaticky zahrnuje:
    * Název serveru, kde byl obrázek nahrán.
    * Uživatelské jméno autora, který obrázek nahrál.
* **Volitelný vlastní text**: Uživatelé mohou k vodoznaku přidat i **vlastní popisný text**, například pro vysvětlení obsahu obrázku nebo další důležité detaily.
* **Dynamická velikost textu**: Velikost textu vodoznaku se automaticky přizpůsobuje velikosti obrázku, aby byl vždy čitelný a nepřekrýval příliš velkou část obrazu.
* **Transparentní pozadí vodoznaku**: Vodoznak má lehce transparentní černé pozadí, které zlepšuje jeho čitelnost na různých typech obrázků, aniž by je zcela zakrývalo.
* **Umístění v pravém dolním rohu**: Vodoznak je konzistentně umístěn v pravém dolním rohu obrázku s malým odsazením.
* **Automatické diskuzní vlákno (NOVÉ)**: Při odesílání obrázku si můžete zvolit, zda se má automaticky vytvořit diskuzní vlákno k danému příspěvku. To udržuje hlavní kanál čistý a umožňuje cílené diskuze pod konkrétním obrázkem.
* **Podpora pro běžné obrazové formáty**: Modul by měl pracovat s většinou standardních obrazových formátů, které Discord podporuje (např. BMP, GIF, PNG, JPG, WEBP).

---

## 🚀 Jak používat modul?

Modul Vodoznak používá jednoduchý **slash příkaz**, který může použít **kdokoli** na serveru.

### a. Přidání vodoznaku na obrázek: `/vodoznak`

Tento příkaz slouží k nahrání obrázku, přidání vodoznaku a volitelnému vytvoření diskuzního vlákna.

* **Jak použít:**
    1.  Napište do chatu `/vodoznak`.
    2.  Discord vám nabídne pole pro vyplnění:
        * `image_file`: Zde **připojte obrázek**, na který chcete vodoznak přidat. Klikněte na pole, a poté se objeví možnost "Přiložit soubor" nebo přetáhněte soubor přímo do tohoto pole. **Je nutné přiložit platný obrázek!**
        * `create_thread`: **Pravdivostní hodnota (True/False)**, zda se má k odeslanému obrázku vytvořit diskuzní vlákno. Zvolte **`True`** (Ano), pokud chcete, aby bot automaticky vytvořil nové vlákno pro diskuzi o obrázku, nebo **`False`** (Ne), pokud vlákno nechcete.
        * `custom_text` (volitelné): Zde můžete zadat **jakýkoli vlastní text**, který se přidá k automatickým informacím ve vodoznaku. Například "Moje nová kresba" nebo "Fotka z akce 2024". Pokud toto pole necháte prázdné, vodoznak bude obsahovat pouze informace o serveru a autorovi.

* **Příklad použití s vlastním textem a vytvořením vlákna:**
    ```
    /vodoznak image_file:[váš obrázek] create_thread:True custom_text:Nová budova v centru města
    ```
    * Bot odešle obrázek s vodoznakem a automaticky pod ním vytvoří diskuzní vlákno s názvem "Diskuze ke snímku s vodoznakem od autora [Uživatelské jméno]".
    * Výsledný vodoznak bude vypadat přibližně takto: "Obrázek nahrán na server **[Název serveru]**, Autor: **[Uživatelské jméno]**. Popis: Nová budova v centru města"

* **Příklad použití bez vlastního textu a bez vlákna:**
    ```
    /vodoznak image_file:[váš obrázek] create_thread:False
    ```
    * Bot odešle obrázek s vodoznakem, ale nevytvoří diskuzní vlákno.
    * Výsledný vodoznak bude vypadat přibližně takto: "Obrázek nahrán na server **[Název serveru]**, Autor: **[Uživatelské jméno]**"

---

### Důležné poznámky:

* Bot potřebuje mít přístup k fontu `arial.ttf`. Pokud font není na serveru, kde bot běží, kód se pokusí použít výchozí font, což může ovlivnit vzhled vodoznaku.
* Bot potřebuje mít dostatečná oprávnění k odesílání souborů do kanálu, kde je příkaz použit.
* **Pro vytváření diskuzních vláken musí mít bot oprávnění `Spravovat vlákna` v daném kanálu.** Pokud tato oprávnění chybí a zvolíte `create_thread: True`, bot vám pošle upozornění.
* Pokud dojde k chybě při zpracování obrázku (např. neplatný formát, poškozený soubor), bot vám pošle chybovou zprávu.
* **Vodoznaky nefungují v moderovaných kanálech a je nutné použít atribut pro vytvoření vlákna.**

---

Doufáme, že tento vylepšený modul vám pomůže s efektivnější správou a organizací obrázků a diskuzí na vašem Discord serveru! Máte nějaké další otázky k tomuto modulu, nebo byste chtěli dokumentaci pro jinou funkci?