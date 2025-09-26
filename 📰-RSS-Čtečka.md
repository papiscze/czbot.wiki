# 📰 RSS Čtečka pro váš Discord Server

Vítejte v průvodci používáním našeho Discord bota s funkcí **RSS čtečky**! Tento modul vám umožní přenášet nejnovější zprávy a články z vašich oblíbených webových stránek přímo do Discordu. Už žádné neustálé kontrolování webů – bot to udělá za vás a pošle vám novinky do vybraného kanálu.

RSS (Really Simple Syndication) je jako digitální novinový stánek, který vám přináší nejnovější články z webových stránek, aniž byste je museli neustále navštěvovat. Náš bot se o vše postará za vás!

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohla RSS čtečka správně fungovat, potřebuje bot na vašem Discord serveru určitá **oprávnění**. Pokud některé funkce nefungují, ujistěte se, že bot má následující oprávnění v kanálech, kde ho chcete používat a také v rámci celého serveru:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl vidět kanály, do kterých má posílat novinky.
* **Posílat zprávy**: Aby bot mohl odesílat novinky z RSS feedů.
* **Vkládat odkazy**: Aby bot mohl vkládat odkazy na články.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako jsou ty níže).
* **Používat externí emoji**: Není nutné pro funkčnost, ale zlepší vizuální stránku zpráv (např. 📰, 🔔, ✅, ❌).

---

## 💡 Co umí RSS čtečka?

Náš bot vám pomůže udržovat váš server v obraze s nejnovějšími informacemi z jakéhokoli webu, který nabízí RSS kanál (většina zpravodajských webů a blogů). Můžete:

* **Sledovat neomezené množství RSS zdrojů**: Přidejte tolik zdrojů, kolik potřebujete.
* **Nastavit vlastní kanál pro každou novinku**: Každý RSS zdroj může posílat novinky do jiného Discord kanálu.
* **Přizpůsobit zprávy**: Rozhodněte, zda chcete zobrazit jen název a odkaz, nebo i podrobný popis. Můžete přidat i vlastní úvodní text ke každé zprávě.
* **Automatické aktualizace**: Bot sám pravidelně kontroluje nové články, takže vám nic neuteče.
* **Manuální aktualizace**: Kdykoli můžete spustit okamžitou kontrolu novinek.
* **YouTube kanály**: Možnost volby, jestli odebírat i shorts videa nebo ne.

---

## 🚀 Jak používat RSS čtečku?

Všechny příkazy pro správu RSS čtečky jsou určeny **pouze pro moderátory serveru**. Tím je zajištěno, že jen oprávnění lidé mohou spravovat, jaké zprávy se na serveru objevují.

### 1. Přidání nového RSS zdroje: `/rss add`

Tento příkaz řekne botovi, jaký **RSS zdroj** má sledovat a do kterého **Discord kanálu** má novinky posílat.

* **Jak použít:** Napište do chatu `/rss add` a Discord vám nabídne pole k vyplnění:

    * `rss_feed_url`: Sem vložte **adresu (URL) RSS kanálu**, který chcete sledovat. Tuto adresu obvykle najdete na webové stránce, kterou chcete sledovat. Hledejte ikonu RSS (často oranžovou) nebo text jako "RSS feed", "Atom feed", "Odběr novinek" apod.
    * `channel_id`: Vyberte **Discord kanál**, kam se mají novinky z tohoto RSS zdroje posílat.
    * `include_description`: Zvolte `True`, pokud chcete, aby zprávy obsahovaly i **popis článku**. Zvolte `False`, pokud chcete jen název a odkaz.
    * `custom_text` (nepovinné): Sem můžete zadat **vlastní text**, který se objeví před každou novinkou z tohoto RSS zdroje (např. "Nové zprávy z ABC:").
    * `ignore_youtube_shorts` (nepovinné): Při odběru kanálů z YouTube ve výchozím nastavení se vkládají i shorts videa. Tento parametr je umožňuje ignorovat.

* **Příklad:**
    ```
    /rss add rss_feed_url:[https://zpravy.example.cz/rss](https://zpravy.example.cz/rss) channel_id:#novinky include_description:true custom_text:Nové zprávy z Example.cz:
    ```
* **Co se stane:** Bot přidá RSS zdroj do seznamu sledovaných a pokusí se okamžitě poslat nejnovější článek do určeného kanálu. Pokud se novinky objeví, uvidíte je v kanále `#novinky`.

### 📝 Získání YouTube Channel ID pro odběr
Pro odběr novinek z YouTube kanálu je potřeba získat jeho jedinečné **Channel ID** (formát `UC...`). Toto ID se liší od uživatelského jména nebo zkráceného názvu kanálu.

1.  **Navštivte YouTube kanál:** Jděte na stránku YouTube kanálu, který chcete odebírat (např. `https://www.youtube.com/@nazevkanalu`).
2.  **Zobrazte zdrojový kód (Ctrl+U):** Stiskněte klávesovou zkratku **Ctrl+U** (nebo pravé tlačítko myši a *Zobrazit zdrojový kód stránky*). Otevře se nová záložka s čistým kódem stránky.
3.  **Vyhledejte ID (Ctrl+F):** V této nové záložce stiskněte **Ctrl+F** (Cmd+F na Macu) pro otevření vyhledávacího pole.
4.  **Hledejte "channelId":** Do vyhledávacího pole zadejte `channelId` (s velkým 'I' uprostřed).
5.  **Zkopírujte ID:** Měli byste najít řádek, který vypadá nějak takto: `"channelId":"UC..."`. Zkopírujte text, který je v uvozovkách, tedy celé to **`UC...` ID**.

#### 🔗 Sestavení RSS odkazu pro YouTube
Jakmile máte Channel ID (`UC...`), stačí ho vložit do následujícího univerzálního RSS formátu pro YouTube:

`https://www.youtube.com/feeds/videos.xml?channel_id=[VAŠE_YOUTUBE_CHANNEL_ID]`

Tuto sestavenou URL adresu pak použijete jako hodnotu pro parametr `rss_feed_url` v příkazu `/rss add`.

---

### 2. Úprava existujícího RSS zdroje: `/rss edit`

Tento příkaz vám umožní změnit nastavení již sledovaného RSS zdroje.

* **Jak použít:** Napište do chatu `/rss edit` a Discord vám nabídne pole k vyplnění:

    * `rss_feed_url`: Sem vložte **adresu (URL) RSS kanálu**, který chcete upravit. Musí to být přesně ta adresa, kterou jste použili při přidávání.
    * `new_channel` (nepovinné): Zvolte **nový kanál**, kam se mají novinky posílat.
    * `include_description` (nepovinné): Změňte na `True` nebo `False` pro úpravu zobrazení popisu článku.
    * `custom_text` (nepovinné): Zadejte **nový vlastní text**. Pokud chcete vlastní text odstranit, zadejte zde pouze uvozovky `""`.
    * `ignore_youtube_shorts` (nepovinné): Při odběru kanálů z YouTube ve výchozím nastavení se vkládají i shorts videa. Tento parametr je umožňuje ignorovat.

* **Příklad:**
    ```
    /rss edit rss_feed_url:[https://zpravy.example.cz/rss](https://zpravy.example.cz/rss) new_channel:#dulezite-info include_description:false custom_text:"Důležité info:"
    ```
* **Co se stane:** Bot změní nastavení pro daný RSS zdroj. Zprávy se začnou posílat do nového kanálu, s novým nastavením popisu a s novým vlastním textem. Musíte zadat alespoň jednu změnu (nový kanál, popis, nebo vlastní text).

---

### 3. Odebrání RSS zdroje: `/rss remove`

Tento příkaz odstraní RSS zdroj ze seznamu sledovaných.

* **Jak použít:** Napište do chatu `/rss remove` a zadejte:

    * `rss_feed_url`: **Adresu (URL) RSS kanálu**, který chcete přestat sledovat.

* **Příklad:**
    ```
    /rss remove rss_feed_url:[https://zpravy.example.cz/rss](https://zpravy.example.cz/rss)
    ```
* **Co se stane:** Bot přestane sledovat tento RSS zdroj a nebude už posílat zprávy do kanálu. Také smaže všechny záznamy o článcích z tohoto zdroje, které si pamatoval.

---

### 4. Zobrazení všech sledovaných RSS zdrojů: `/rss list`

Tento příkaz vám ukáže, které RSS zdroje váš server aktuálně sleduje.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /rss list
    ```
* **Co se stane:** Bot vypíše seznam všech RSS zdrojů, které má server nastavené. U každého zdroje uvidíte jeho adresu, do kterého kanálu zprávy posílá, zda zahrnuje popis a jaký vlastní text používá. Pokud je seznam dlouhý, můžete listovat pomocí tlačítek **"Předchozí"** a **"Další"** pod zprávou.

---

### 5. Manuální aktualizace RSS zdrojů: `/rss update`

Bot kontroluje novinky automaticky každých 10 minut. Pokud ale chcete vidět nejnovější články ihned, můžete spustit manuální kontrolu.

* **Jak použít:** Jednoduše napište do chatu:
    ```
    /rss update
    ```
* **Co se stane:** Bot ihned zkontroluje všechny RSS zdroje a pokud najde nové články, pošle je do určených kanálů.
    * **Důležité:** Tento příkaz můžete použít jen jednou za **5 minut**, abychom zbytečně nezatěžovali webové stránky a Discord. Pokud ho zkusíte použít dříve, bot vám řekne, za jak dlouho můžete zkusit znovu.

---

## ~~🎧 Podcasty: Sledování nových epizod~~ - Bude odebráno ve verzi 2.7

~~Kromě běžných RSS zdrojů umí náš bot sledovat i vaše oblíbené **podcasty** a posílat upozornění na nové epizody přímo do Discordu! Funguje to velmi podobně jako sledování běžných RSS feedů, ale zaměřuje se na audio obsah.~~

### ~~Jak to funguje?~~

~~Stačí botovi zadat RSS odkaz na váš oblíbený podcast a vybrat kanál, kam chcete dostávat upozornění. Bot pak pravidelně kontroluje, zda vyšla nová epizoda, a jakmile ji najde, pošle do určeného kanálu zprávu s názvem epizody, jejím popisem a odkazem na poslech.~~

---

### ~~1. Přidání nového podcastu: `/podcastadd`~~ 

~~Tento příkaz slouží k přidání podcastu, který chcete sledovat.~~

* ~~**Jak použít:** Napište do chatu `/podcastadd` a Discord vám nabídne pole k vyplnění:~~

    * ~~`podcast_name`: Zde zadejte **název podcastu**, pod kterým ho chcete sledovat (např. "Opravdu divné věci").~~
    * ~~`podcast_rss_feed`: Sem vložte **RSS odkaz podcastu**. Ten najdete obvykle na stránkách podcastu, nebo v přehrávačích podcastů.~~
    * ~~`target_channel`: Vyberte **Discord kanál**, kam mají chodit oznámení o nových epizodách.~~

* ~~**Příklad:**~~
    ```
    /podcastadd podcast_name:Opravdu divné věci podcast_rss_feed:[https://example.com/podcast-rss](https://example.com/podcast-rss) target_channel:#podcast-novinky
    ```
* ~~**Co se stane:** Bot přidá podcast do sledování a pošle do kanálu `#podcast-novinky` oznámení o nejnovější epizodě, aby se ujistil, že vše funguje správně.~~

---

### ~~2. Zobrazení sledovaných podcastů: `/podcastlist`~~

~~Tento příkaz vám ukáže seznam všech podcastů, které váš server aktuálně sleduje.~~

* ~~**Jak použít:** Jednoduše napište do chatu:~~
    ```
    /podcastlist
    ```
* ~~**Co se stane:** Bot vypíše seznam všech podcastů, které má server nastavené, včetně jejich názvu, RSS odkazu a kanálu, kam posílají novinky.~~

---

### ~~3. Odebrání sledovaného podcastu: `/podcastremove`~~

~~Pokud už nechcete sledovat určitý podcast, můžete ho tímto příkazem odstranit.~~

* ~~**Jak použít:** Napište do chatu `/podcastremove` a zadejte:~~

    * ~~`podcast_name`: **Název podcastu**, který chcete přestat sledovat (musí se shodovat s názvem, který jste zadali při přidávání).~~

* **~~Příklad:~~**
    ```
    /podcastremove podcast_name:Opravdu divné věci
    ```
* ~~**Co se stane:** Bot přestane sledovat tento podcast a nebude už posílat upozornění na nové epizody.~~

---

Doufáme, že vám tento průvodce pomůže efektivně využívat RSS čtečku a funkce podcastů našeho bota! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.