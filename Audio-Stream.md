# 📻 Modul pro Audio Streamování (Audio Cog)

Tento modul umožňuje botovi připojit se do hlasového kanálu a **streamovat hudbu, rádio nebo jakýkoli přímý audio odkaz (MP3, AAC, OGG)** přímo do vašeho Discord serveru. Používá robustní nástroj **FFmpeg** pro stabilní a spolehlivé streamování. 🎧

***

## ⚙️ Důležitá oprávnění a omezení

Aby modul `Audio` fungoval bez problémů, ujistěte se, že bot má na serveru následující **oprávnění**:

* **Připojit se** (`connect`): Klíčové oprávnění pro vstup do hlasového kanálu.
* **Mluvit** (`speak`): Bot musí mít možnost vysílat zvuk v hlasovém kanálu.
* **Zobrazit kanály**: Bot potřebuje vidět hlasové kanály, aby se mohl připojit.

**Omezení**:
* Bot podporuje **pouze jeden aktivní stream na celou guildu (server)**. Další příkazy `/stream play` budou odmítnuty.
* **Chování v prázdném kanále**: Bot **zůstane** v hlasovém kanále a bude pokračovat ve streamování, i když ho **všichni uživatelé opustí**. Streamování se zastaví pouze po explicitním použití příkazu **`/stream stop`** nebo při ručním odpojení bota.

***

## 💡 Co modul umí?

* **Stabilní streamování**: Využívá FFmpeg s parametry optimalizovanými pro řešení ticha a timeoutů u živých streamů.
* **Rozšířená podpora odkazů**: Zpracovává přímé audio URL a **playlisty** (**`.pls`**, **`.m3u`**).
* **Extrakce přímé URL**: Automaticky stáhne obsah playlistu (`.pls`, `.m3u`), extrahuje skutečnou streamovací URL a tu předá FFmpeg. ✅
* **Blokování videa**: URL adresy vedoucí na video platformy jako **YouTube** jsou **explicitně blokovány**. **Streamování videa není podporováno!** 🚫
* **Dynamická hlasitost**: Umožňuje uživatelům nastavit hlasitost streamu v reálném čase.
* **Lokalizace**: Všechny zprávy jsou plně lokalizovány (CZ/EN) pro lepší uživatelský zážitek.

***

## 🧠 Jak modul funguje v pozadí?

1.  **FFmpeg Konfigurace**: Bot používá specifickou binárku FFmpeg a přidává argumenty (`-reconnect 1`, `-analyzeduration 0`, `-probesize 32`) pro **řešení ticha a timeoutů** u živých streamů.
2.  **Zpracování playlistů**:
    * Když je zadána URL s koncovkou **`.pls`** nebo **`.m3u`**, bot použije modul `requests` ke stažení obsahu tohoto souboru.
    * Poté parsuje soubor a **extrahujeme přímou streamovací URL** (např. `http://live.radio.cz:8000/stream`), která je následně předána FFmpeg.
3.  **Validace URL a Blokace Videa (Klíčové)**:
    * Po extrakci přímé URL (nebo pokud byla zadána přímo) bot kontroluje doménu na přítomnost blokovaných video platforem (např. `youtube.com`).
    * **Důvod blokace**: Většina rádií používá generické URL bez koncovek (např. `.../stream`), takže pouhá kontrola koncovky URL by zablokovala legitimní rádio streamy. Explicitní blokování video domén je nutné.
4.  **Hlasové spojení**: Bot se připojí do kanálu uživatele a spustí přehrávání pomocí `FFmpegOpusAudio`.

***

## 🚀 Příkazy

Všechny příkazy patří do skupiny `/stream`. Pro použití musíte být v **jakémkoli hlasovém kanálu**.

### Seznam příkazů

| Příkaz | Popis | Parametry |
| :--- | :--- | :--- |
| **`/stream play`** | Připojí se a spustí stream z dané URL. | `url` |
| **`/stream stop`** | Zastaví přehrávání a opustí kanál. | Žádné |
| **`/stream volume`** | Nastaví hlasitost streamu v %. | `volume` (0-100) |

### 1. Spuštění streamu: `/stream play`

Spustí stream z přímé audio adresy nebo z playlistu.

* **Syntaxe:**
    ```
    /stream play url:<URL_adresa_streamu>
    ```
* **Parametry:**
    * `url`: Přímý odkaz na audio stream (např. `.mp3`) **NEBO playlist** (např. **`.pls`**).
* **Příklad:**
    ```
    /stream play url:https://radioabc.cz/stream.mp3
    ```
* **Odpověď bota:** `📻 Spouštím stream na [URL] v kanálu [Název kanálu]...`

***

### 2. Zastavení streamu: `/stream stop`

Zastaví aktuální přehrávání a odpojí bota z hlasového kanálu.

* **Syntaxe:**
    ```
    /stream stop
    ```
* **Odpověď bota:** `Přehrávání zastaveno a opouštím hlasový kanál.`

***

### 3. Nastavení hlasitosti: `/stream volume`

Nastaví hlasitost aktuálně běžícího streamu.

* **Syntaxe:**
    ```
    /stream volume volume:<číslo_0_až_100>
    ```
* **Parametry:**
    * `volume`: Celé číslo od **0** (ticho) do **100** (maximální hlasitost).
* **Důležitá poznámka**: Ne všechny streamovací zdroje (např. některé typy internetových rádií nebo streamů) podporují softwarovou úpravu hlasitosti. V takovém případě příkaz **nebude funkční** a je nutné upravit hlasitost manuálně v Discordu.
* **Příklad:**
    ```
    /stream volume volume:50
    ```
* **Odpověď bota (efemérní):** `🔊 Hlasitost nastavena na 50%.`