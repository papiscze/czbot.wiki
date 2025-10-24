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
* **Podpora formátů**: Zaměřuje se na přímé audio URL odkazy (končící na **`.mp3`**, **`.aac`**, **`.ogg`**, **`.m3u8`** atd.). **Streamování YouTube nebo celých webových stránek není podporováno.** 🚫
* **Kontrola streamu**: Umožňuje spustit a elegantně zastavit aktuálně běžící stream.
* **Dynamická hlasitost**: Umožňuje uživatelům nastavit hlasitost streamu v reálném čase.
* **Lokalizace**: Všechny zprávy jsou plně lokalizovány (CZ/EN) pro lepší uživatelský zážitek.

---

## 🧠 Jak modul funguje v pozadí?

1.  **FFmpeg Konfigurace**: Bot používá specifickou binárku FFmpeg a přidává k ní argumenty (`-reconnect 1`), které zajišťují, že i při krátkém výpadku zdroje se stream pokusí znovu připojit a nespadne.
2.  **Kontrola stavu**: Před spuštěním nového streamu bot zkontroluje:
    * Zda je uživatel ve hlasovém kanálu.
    * Zda URL adresa odpovídá podporovanému audio formátu (koncovky `.mp3`, `.m3u8` atd.).
    * Zda již na serveru nehraje jiný stream.
3.  **Hlasové spojení (`discord.VoiceClient`)**: Bot se připojí do kanálu uživatele a spustí přehrávání pomocí objektu `FFmpegOpusAudio`, který integruje streamování s FFmpegem.
4.  **Hlasitost**: Příkaz `/stream volume` přímo manipuluje s atributem `.volume` aktuálně běžícího audio zdroje (`vc.source.volume`), což umožňuje okamžitou změnu hlasitosti. 🔊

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
    * `url`: Přímý odkaz na audio stream (např. `https://radio.mujserver.cz/stream.mp3`).
* **Příklad:**
    ```
    /stream play url:[https://icecast.vlnacz.cz/vlnacz-128.mp3](https://icecast.vlnacz.cz/vlnacz-128.mp3)
    ```
* **Odpověď bota:** `📻 Spouštím stream na [URL] v kanálu [Název kanálu]...`

***

### 2. Zastavení streamu: `/stream stop`

Zastaví aktuální přehrávání a odpojí bota z hlasového kanálu.

* **Použití:**
    ```
    /stream stop
    ```
* **Příklad:**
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