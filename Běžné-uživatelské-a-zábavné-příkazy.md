# 🎉 Uživatelské a Zábavné Příkazy

Tento modul rozšiřuje funkčnost vašeho bota o řadu užitečných a zábavných příkazů pro všechny členy serveru. Obsahuje také systém **AFK zpráv**, který informuje ostatní, když jste nepřítomni.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl modul správně fungovat, ujistěte se, že bot má na vašem Discord serveru následující **oprávnění**:

* **Číst zprávy/Zobrazit kanály**: Aby bot mohl detekovat a číst zprávy, zejména pro funkci AFK.
* **Posílat zprávy**: Aby bot mohl odesílat odpovědi na příkazy a oznámení.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Spravovat zprávy**: Pro příkaz `/say` (pokud ho používá moderátor).
* **Měnit přezdívky**: Pro možnost bota měnit přezdívky (není přímo v kódu, ale obecně dobré mít pro boty).

---

## 💡 Co modul umí?

### 1. Obecné uživatelské příkazy

* **Zobrazení času**: Zobrazí aktuální datum a čas bota.
* **Vykřičení zprávy (`/say`)**: Moderátoři mohou poslat zprávu jménem bota do libovolného kanálu.
* **Měření odezvy (`/latency`)**: Moderátoři mohou změřit odezvu bota na Discord API.
* **Generování náhodného čísla**: Vygeneruje náhodné číslo v zadaném rozmezí.
* **Informace o botovi**: Zobrazí stručné informace o historii a účelu bota.
* **Poslání objetí (`/hug`)**: Poslání virtuálního objetí jinému uživateli.
* **Pochválení uživatele (`/compliment`)**: Odeslání náhodného komplimentu určenému uživateli.
* **Získání avataru (`/avatar`)**: Zobrazí avatar zvoleného uživatele (nebo váš).
* **Informace o serveru (`/serverinfo`)**: Zobrazí informace o Discord serveru.
* **Informace o uživateli (`/userinfo`)**: Zobrazí informace o zvoleném uživateli (nebo o vás).

### 2. Zábavné příkazy s cooldowny

* **Vygenerování vtipu (`/vtip`)**: Bot vygeneruje náhodný vtip ze seznamu, s 5sekundovým cooldownem na uživatele.

### 3. AFK systém

* **Nastavení AFK zprávy (`/afk`)**: Uživatelé si mohou nastavit status AFK se zprávou.
* **Odebrání AFK zprávy (`/afkremove`)**: Uživatelé mohou svůj AFK status zrušit.
* **Automatické upozornění**: Pokud někdo zmíní AFK uživatele, bot automaticky odpoví nastavenou AFK zprávou tohoto uživatele.

### 4. Kolo štěstí (postupné losování)

* **Nastavení kola (`/kolostesti nastavit`)**: Nastaví možnosti pro postupné losování.
* **Točení kola (`/kolostesti tocit`)**: Vylosuje jednu možnost z aktuálního kola a odstraní ji.
* **Reset kola (`/kolostesti reset`)**: Vymaže aktuálně nastavené kolo.

---

## 🚀 Jak používat modul?

### 1. Obecné uživatelské příkazy

#### a. Zobrazení času: `/hodiny`
Zobrazí aktuální datum a čas bota.

* **Jak použít:**
    ```
    /hodiny
    ```
* **Co se stane:** Bot odpoví aktuálním datem a časem v časové zóně Praha. Tato zpráva je **ephemeral** (viditelná jen pro vás).

#### b. Vykřičení zprávy: `/say` (MOD)
Poslání zprávy jménem bota do vybraného kanálu.

* **Jak použít:**
    ```
    /say message:<vaše zpráva> channel:<#kanál>
    ```
* **Parametry:**
    * `message`: Text, který má bot odeslat.
    * `channel`: Kanál, do kterého se má zpráva odeslat.
* **Příklad:**
    ```
    /say message:Vítejte na našem serveru! channel:#general
    ```

#### c. Měření API odezvy: `/latency` (MOD)
Měří, jak rychle bot reaguje na požadavky z Discord API.

* **Jak použít:**
    ```
    /latency
    ```
* **Co se stane:** Bot zobrazí odezvu v milisekundách.

#### d. Vygenerování náhodného čísla: `/random`
Vygeneruje jedno nebo více náhodných celých čísel v zadaném rozmezí. Bot automaticky zajišťuje, že se vylosovaná čísla neopakují (jsou unikátní).

* **Jak použít:**
    ```
    /random min_value:<minimální_číslo> max_value:<maximální_číslo> [count:<počet>]
    ```
* **Parametry:**
    * `min_value`: Nejnižší možné číslo, které může být vylosováno.
    * `max_value`: Nejvyšší možné číslo, které může být vylosováno.
    * `count` *(volitelné)*: Kolik unikátních čísel chcete vylosovat najednou. Pokud parametr nevyplníte, bot vylosuje 1 číslo.
* **Příklady:**
    * **Jedno číslo:** `/random min_value:1 max_value:100`
    * **Více čísel (např. losování utkání):** `/random min_value:1 max_value:4 count:2`
* **Upozornění:**
    * Hodnota `count` nesmí být vyšší než počet dostupných čísel v zadaném rozmezí.
    * Pokud losujete více čísel, bot je pro přehlednost v odpovědi seřadí od nejmenšího po největší.

#### e. Informace o botovi: `/about`
Zobrazí popis a historii bota.

* **Jak použít:**
    ```
    /about
    ```
* **Co se stane:** Bot odešle text o sobě. Zpráva je **ephemeral**.

#### f. Poslání objetí: `/hug`
Pošle virtuální objetí jinému uživateli.

* **Jak použít:**
    ```
    /hug user:<@uživatel>
    ```
* **Parametry:**
    * `user`: Uživatel, kterému chcete poslat objetí.
* **Příklad:**
    ```
    /hug user:@PetrNovak
    ```

#### g. Pochválení uživatele: `/compliment`
Pošle náhodný kompliment vybranému uživateli.

* **Jak použít:**
    ```
    /compliment user:<@uživatel>
    ```
* **Parametry:**
    * `user`: Uživatel, kterého chcete pochválit.
* **Příklad:**
    ```
    /compliment user:@AnnaMala
    ```

#### h. Získání avataru uživatele: `/avatar`
Zobrazí odkaz na avatar zvoleného uživatele. Pokud uživatel není zadán, zobrazí váš avatar.

* **Jak použít:**
    ```
    /avatar user:<@uživatel (volitelné)>
    ```
* **Parametry:**
    * `user` (volitelné): Uživatel, jehož avatar chcete vidět.
* **Příklad:**
    ```
    /avatar user:@JanaDvorakova
    ```
    nebo
    ```
    /avatar
    ```

#### i. Získání informací o serveru: `/serverinfo`
Zobrazí základní statistiky a informace o aktuálním Discord serveru.

* **Jak použít:**
    ```
    /serverinfo
    ```
* **Co se stane:** Bot vypíše název serveru, ID, počet členů, datum vytvoření a další informace.

#### j. Získání informací o uživateli: `/userinfo`
Zobrazí informace o zvoleném uživateli. Pokud uživatel není zadán, zobrazí informace o vás.

* **Jak použít:**
    ```
    /userinfo user:<@uživatel (volitelné)>
    ```
* **Parametry:**
    * `user` (volitelné): Uživatel, o kterém chcete informace.
* **Příklad:**
    ```
    /userinfo user:@PavelCerny
    ```
    nebo
    ```
    /userinfo
    ```

#### k. Získání informací o uptime: `/uptime`
Zobrazí informace o celkovém času uptime bota.

* **Jak použít:**
    ```
    /uptime
    ```
---

#### l. Odeslání návrhu pro vylepšení bota: `/navrh`
Odeslání návrhu pro vylepšení bota o nové funkce na github.

* **Jak použít:**
    ```
    /navrh message:<přidat generování vtipů>
    ```
---
### 2. Zábavné příkazy s cooldowny

#### a. Vygenerování náhodného vtipu: `/vtip`
Bot vám poví náhodný vtip.

* **Jak použít:**
    ```
    /vtip
    ```
* **Cooldown:** 5 sekund na uživatele.
* **Co se stane:** Bot odpoví náhodným vtipem ze svého seznamu. Pokud se pokusíte použít příkaz příliš brzy, bot vás upozorní na zbývající čas.

---

### 3. AFK systém

#### a. Nastavení AFK zprávy: `/afk`
Nastaví váš status na "pryč od klávesnice" (AFK) s vlastní zprávou.

* **Jak použít:**
    ```
    /afk message:<vaše AFK zpráva>
    ```
* **Parametry:**
    * `message`: Zpráva, která se zobrazí, když vás někdo zmíní.
* **Příklad:**
    ```
    /afk message:Jsem na obědě, vrátím se za hodinu!
    ```
* **Co se stane:** Bot potvrdí nastavení vaší AFK zprávy. Pokud vás poté někdo zmíní v libovolném kanále, bot automaticky odpoví vaší nastavenou AFK zprávou.

#### b. Odebrání AFK statusu: `/afkremove`
Zruší váš AFK status.

* **Jak použít:**
    ```
    /afkremove
    ```
* **Co se stane:** Bot potvrdí, že už nejste AFK a vaše AFK zpráva bude odstraněna.

---

### 4. Kolo štěstí (postupné losování)

Tato sada příkazů vám umožní nastavit kolo štěstí, ze kterého se budou postupně losovat možnosti, dokud nezbude žádná.

#### a. Nastavení kola: `/kolostesti nastavit`
Nastaví nové kolo štěstí s definovanými možnostmi. Minimálně 2 možnosti jsou povinné, maximálně můžete zadat 5.

* **Jak použít:**
    ```
    /kolostesti nastavit opt1:<možnost1> opt2:<možnost2> opt3:<možnost3 (volitelné)> opt4:<možnost4 (volitelné)> opt5:<možnost5 (volitelné)>
    ```
* **Parametry:**
    * `opt1`: První povinná možnost na kole.
    * `opt2`: Druhá povinná možnost na kole.
    * `opt3`, `opt4`, `opt5` (volitelné): Další možnosti pro kolo.
* **Příklad:**
    ```
    /kolostesti nastavit opt1:Dostane banánek opt2:Dostane oplatku opt3:Dostane kick
    ```
* **Co se stane:** Bot potvrdí nastavení kola s uvedeným počtem možností.

#### b. Točení kola: `/kolostesti tocit`
Vylosuje jednu náhodnou možnost z aktuálního kola štěstí. Vylosovaná možnost je z kola odstraněna a na GIFu se již nezobrazuje.

* **Jak použít:**
    ```
    /kolostesti tocit
    ```
* **Co se stane:**
    * Bot zobrazí GIF rotujícího kola s aktuálně dostupnými možnostmi.
    * Oznámí vylosovanou možnost.
    * Vylosovaná možnost bude pro další točení odstraněna z kola.
    * Pokud po otočení zbývá pouze jedna možnost, bot ji oznámí a kolo se dokončí (další točení není možné).
    * Pokud nezbývají žádné možnosti, bot oznámí dokončení kola a vyzve k novému nastavení.

#### c. Resetování kola: `/kolostesti reset`
Resetuje (vymaže) aktuální postupné kolo štěstí, pokud je aktivní.

* **Jak použít:**
    ```
    /kolostesti reset
    ```
* **Co se stane:** Bot potvrdí resetování kola.