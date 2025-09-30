# Ochrana proti scamu 🛡️

Ochrana proti scamu je chytrý modul, který automaticky hlídá a reaguje na podezřelé zprávy obsahující známá scam slova nebo nebezpečné názvy souborů. Pokud je ochrana zapnutá, bot smaže nebezpečnou zprávu a automaticky udělí uživateli 1 hodinu timeout.

---

### Seznam příkazů 🤖

Všechny příkazy najdete pod skupinou `/scamochrana`. K jejich použití je nutné mít oprávnění **Spravovat zprávy**.

#### `/scamochrana zapnout`
Zapne ochranu proti scamu pro celý server.

**Použití:** `/scamochrana zapnout`

#### `/scamochrana vypnout`
Vypne ochranu proti scamu.

**Použití:** `/scamochrana vypnout`

#### `/scamochrana list`
Zobrazí seznam aktuálně blokovaných slov, názvů příloh a rolí, které mají výjimku z ochrany.

**Použití:** `/scamochrana list`

#### `/scamochrana vyjimka`
Spravuje seznam rolí, které mají výjimku z automatické ochrany. Uživatelé s touto rolí nebudou umlčeni ani jim nebudou mazány zprávy.

#### `/scamochrana status`
Zobrazení statusu scam ochrany na serveru.

**Parametry:**
* **akce:** `pridat` nebo `odebrat` roli ze seznamu výjimek.
* **role:** Označení role, pro kterou se má výjimka nastavit.

**Příklady použití:**
* `/scamochrana vyjimka akce:pridat role:@Moderátoři`
* `/scamochrana vyjimka akce:odebrat role:@Správci`

---

### Jak to funguje a co je nového? 🚀

Bot kontroluje každou zprávu a jedná podle těchto pravidel, od nejdůležitějšího po nejméně důležité:

1.  **Imunitní role:** Pokud má uživatel roli ze seznamu výjimek, jeho zpráva je **zcela ignorována**. Bot neudělá vůbec nic.
2.  **Uživatelé s oprávněním `Spravovat zprávy`:** Když je scam detekován u uživatele s tímto oprávněním, bot zprávu **smaže**, ale **neudělí** mu timeout. Tato událost je zaznamenána jako `WARNING` a do changelog kanálu se pošle speciální oznámení.
3.  **Běžní uživatelé:** Jestliže bot najde scam u běžného uživatele, zprávu **smaže** a **udělí** mu timeout na 1 hodinu. V logu se objeví záznam `INFO`.

---

### 📝 Seznam blokovaných prvků a jeho správa

Modul `ScamPrevention` používá interní seznam slov a názvů souborů, který je spravován a průběžně aktualizován tvůrcem bota. Tento seznam se používá pro globální filtrování na všech serverech, kde je ochrana aktivní.

**Aktuálně blokované prvky:**

* **Podezřelá slova a fráze:**
    * `Solara is back!`
    * `Free Discord Nitro`
    * `Nltro`
    * `Free Nitro`
    * `Nitro gift`
    * `You have received a gift`
    * `steam airdrop`
    * `steam gift card`
    * `verify ownership`
    * `sync your wallet`
    * `crypto airdrop`
    * `free nft`
    * `discordapp.com/invite/GU5hWXZnjp`
    * `а все`

* **Podezřelé názvy souborů:**
    * `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg`
    * `free-nitro.scr`
    * `nitro-giveaway.exe`
    * `steam-airdrop.zip`
    * `discord-gift.rar`
    * `cracked-game.scr`
    * `free-game.bat`
    * `asdasd.png`
    * `asdasd.webp`

**Máte návrh na nová slova nebo přílohy, které by se měly přidat?**

Pokud se setkáte s novým scamem, který bot nezachytil, můžete pomoci s vylepšením filtru. Připojte se na náš oficiální Discord server a navrhněte nová slova nebo názvy příloh v příslušném kanálu.

* **Discord server:** [https://discord.gg/hk6PdtVxbm](https://discord.gg/hk6PdtVxbm)
