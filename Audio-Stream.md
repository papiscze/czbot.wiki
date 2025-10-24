# 📻 Modul pro Audio Streamování (Audio Cog)

Tento modul umožňuje botovi připojit se do hlasového kanálu a **streamovat hudbu, rádio nebo jakýkoli přímý audio odkaz (MP3, AAC, OGG)** přímo do vašeho Discord serveru. Používá robustní nástroj **FFmpeg** pro stabilní a spolehlivé streamování. 🎧

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul `Audio` fungoval bez problémů, ujistěte se, že bot má na serveru následující **oprávnění**:

* **Připojit se** (`connect`): Klíčové oprávnění pro vstup do hlasového kanálu.
* **Mluvit** (`speak`): Bot musí mít možnost vysílat zvuk v hlasovém kanálu.
* **Zobrazit kanály**: Bot potřebuje vidět hlasové kanály, aby se mohl připojit.

**Důležité**: Kvůli omezením Discordu a knihovny `discord.py` **bot momentálně podporuje pouze jeden aktivní stream na celou guildu (server)**. Pokud je stream aktivní, další příkazy `/stream play` budou odmítnuty.

---

## 💡 Co modul umí?

* **Stabilní streamování**: Využívá FFmpeg s parametry optimalizovanými pro spolehlivé streamování rádií a online audio zdrojů.
* **Rozšířená podpora odkazů**: Kromě přímých audio URL (jako **`.mp3`**, **`.aac`**, **`.ogg`**, **`.flac`**, **`.m3u8`**) automaticky zpracuje i **playlisty** (**`.pls`** a **`.m3u`**).
* **Extrakce přímé URL**: Modul dokáže automaticky **stáhnout obsah playlistu** (`.pls`, `.m3u`), extrahovat skutečnou streamovací URL a tu pak předat FFmpeg. Tím se zajišťuje funkčnost rádií, které jinak nefungují. ✅
* **Blokování videa**: URL adresy vedoucí na video platformy jako **YouTube** jsou **explicitně blokovány**. **Streamování videa není podporováno!** 🚫
* **Kontrola streamu**: Umožňuje spustit a elegantně zastavit aktuálně běžící stream.
* **Dynamická hlasitost**: Umožňuje uživatelům nastavit hlasitost streamu v reálném čase.
* **Lokalizace**: Všechny zprávy jsou plně lokalizovány (CZ/EN) pro lepší uživatelský zážitek.

---

## 🧠 Jak modul funguje v pozadí?

1.  **FFmpeg Konfigurace**: Bot používá specifickou binárku FFmpeg a přidává argumenty (`-reconnect 1`, `-analyzeduration 0`, `-probesize 32`) pro **řešení ticha a timeoutů** u živých streamů.
2.  **Zpracování playlistů**:
    * Když je zadána URL s koncovkou **`.pls`** nebo **`.m3u`**, bot použije modul **`requests`** ke stažení obsahu tohoto souboru.
    * Poté parsuje textový soubor a **extrahujeme přímou streamovací URL** (např. `http://live.radio.cz:8000/stream`).
    * Teprve tato **přímá URL** je předána FFmpeg.
3. **Validace URL a Blokace Videa (Klíčové)**:
    * Po extrakci přímé URL (nebo pokud byla zadána přímo) bot **kontroluje doménu** na přítomnost blokovaných video platform (např. `youtube.com`).
    * **Poznámka:** Pouze kontrola koncovky URL (např. zda nekončí na `.mp3`) není dostatečná, protože většina legitimních internetových rádií používá generické URL, které koncovku nemají (např. `.../stream`). **Explicitní blokování video domén** je proto nutné pro zajištění čistě audio streamování.
4.  **Hlasové spojení (`discord.VoiceClient`)**: Bot se připojí do kanálu uživatele a spustí přehrávání pomocí objektu `FFmpegOpusAudio`, který integruje streamování s FFmpegem.
5.  **Hlasitost**: Příkaz `/stream volume` přímo manipuluje s atributem `.volume` aktuálně běžícího audio zdroje (`vc.source.volume`), což umožňuje okamžitou změnu hlasitosti. 🔊

---

## 🚀 Jak používat modul?

Modul používá skupinu příkazů `/stream`. Pro použití všech příkazů musíte být v **jakémkoli hlasovém kanálu**.

### 1. Spuštění streamu: `/stream play`

Tento příkaz připojí bota do vašeho kanálu a spustí stream z dané URL adresy.

* **Použití:**
    ```
    /stream play url:<URL_adresa_streamu>
    ```
* **Parametry:**
    * `url`: Přímý odkaz na audio stream **NEBO playlist** (např. `.mp3` nebo **`.pls`**).
* **Příklad:**
    ```
    /stream play url:[https://90hit.ro/asculta.pls](https://90hit.ro/asculta.pls) 
    ```
* **Odpověď bota:** `📻 Spouštím stream na [URL] v kanálu [Název kanálu]...`

***

### 2. Zastavení streamu: `/stream stop`

Zastaví aktuální přehrávání a odpojí bota z hlasového kanálu.

* **Použití:**
    ```
    /stream stop
    ```
* **Odpověď bota:** `Přehrávání zastaveno a opouštím hlasový kanál.`

***

### 3. Nastavení hlasitosti: `/stream volume`

Nastaví hlasitost aktuálně běžícího streamu v reálném čase.

* **Použití:**
    ```
    /stream volume volume:<číslo_0_až_100>
    ```
* **Parametry:**
    * `volume`: Celé číslo od 0 (ticho) do 100 (maximální hlasitost).
* **Příklad:**
    ```
    /stream volume volume:50
    ```
* **Odpověď bota (efemérní - vidí jen uživatel):** `🔊 Hlasitost nastavena na 50%.`