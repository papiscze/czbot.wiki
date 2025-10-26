# 🛡️ CrossBan: Federativní Systém Banování (Anti-Raid/Anti-Trolling)

Modul **CrossBan** transformuje banování uživatelů na vašem serveru z lokální akce na **federativní rozhodnutí**. Cílem je zamezit trollům a raiderům v rychlém přeskakování mezi partnerskými servery a **zvýšit bezpečnost** celé sítě.

Systém je založen na **dobrovolném partnerství** mezi servery a **plné transparentnosti** o tom, kdo komu důvěřuje.

***

## 💡 Základní Funkčnost a Transparentnost

CrossBan funguje na principu **peer-to-peer federace** (server-to-server):

1.  **Iniciace Banu:** Když moderátor na **Serveru A** spustí příkaz `/crossban ban`, uživatel je okamžitě zabanován na Serveru A a je zapsán do centrálního *crossban listu*.
2.  **Notifikace:** Bot se podívá do databáze a zjistí, které servery explicitně potvrdily partnerství se Serverem A.
3.  **Akce Partnera:** Všem těmto partnerům (např. **Server B** a **Server C**), kteří si nastavili **Tier 1 (Upozornění)**, je okamžitě odeslána notifikace.
4.  **Auto-Ban:** Pokud má partner nastavený **Tier 2 (Auto-Ban)**, ban je proveden **automaticky** bez nutnosti zásahu moderátora.

> **Klíčová transparentnost:** V notifikaci je vždy uvedeno, **KDO** (který server) ban inicioval a **PROČ**.

***

## ⚙️ Nastavení Partnerství a Tierů

Server se do systému zapojuje ve dvou krocích: **1. Stanovení Tieru (reakce)** a **2. Navázání Partnerství (příjem dat)**.

### 1. Nastavení Tieru (Reakce na Ban)

Tento příkaz určuje, **jakým způsobem bude Váš server reagovat** na crossbany od partnerů.

| Příkaz | Hodnota | Reakce na Vašem serveru | Požadované kanály |
| :--- | :--- | :--- | :--- |
| `/crossban tier 0` | Vypnuto | **IGNOROVAT** všechny crossbany. Bot nebude reagovat ani notifikovat. (Výchozí stav) | Žádné |
| `/crossban tier 1` | Upozornění | **NOTIFIKOVAT** moderátory a **zobrazit tlačítka** pro ruční schválení/ignorování. | **Moderační kanál** (pomocí `mod_channel`) |
| `/crossban tier 2` | Auto-Ban | **AUTOMATICKY BANUJEME** každého, kdo je na listu od partnera. Není potřeba zásah moderátora. | **Moderační kanál** (doporučeno pro log) |

* **Příklad:** `/crossban tier 1 mod_channel:#mod-log`

---

### 2. Navázání Partnerství (Kdo posílá data Vám)

Partnerství je **jednostranná vazba**. Vy se rozhodujete, **čím listům budete důvěřovat**.

#### A) Získání Vašeho Partnerského Kódu

Chcete-li, aby Váš server **poskytoval data (bany)** jiným, musíte jim sdělit Váš **trvalý Partnerský Kód**.

* **Příkaz:** `/crossban partner_code`
* **Akce:** Bot vygeneruje a zobrazí **unikátní, trvalý** kód (např. `CB1A7B2X9`).
* **Použití:** Tento kód sdělíte serveru, který se k Vám chce připojit.

#### B) Připojení k Partnerovi

Chcete-li **přijímat notifikace** od jiného serveru (kterému důvěřujete), připojíte se k němu pomocí jeho kódu.

* **Příkaz:** `/crossban partner_connect <code>`
* **Akce:** Vytvoří se permanentní vazba ve federaci. Od této chvíle Váš server přijímá notifikace (dle Vašeho Tieru) pokaždé, když daný partner někoho zabanuje.
* **Podmínka:** Musíte mít nastavený **Tier 1** nebo **Tier 2**.

#### C) Rozvázání Partnerství

Pokud již nechcete přijímat data od konkrétního partnera, můžete vazbu kdykoli rozvázat.

* **Příkaz:** `/crossban partner_disconnect <code>`
* **Akce:** Vazba je odstraněna. Přestanete dostávat notifikace, i když má partner ban.

***

## 🚀 Hlavní Příkaz pro Banování

Tento příkaz je srdcem celého systému. Spustí ban, zanese ho do globálního listu a odešle notifikace partnerům.

### `/crossban ban`

| Příkaz | Popis | Oprávnění |
| :--- | :--- | :--- |
| `/crossban ban <member> <reason>` | Zabanuje uživatele na **Vašem serveru** a přidá ho do **centrálního listu** pro notifikace partnerů. | `Zabanovat členy` |

* **Příklad:** `/crossban ban @BadGuy Raiding a spamování soukromých zpráv.`
* **Poznámka:** Tímto příkazem dáváte partnerům vědět, že se jedná o závažný problém. Používejte ho u skutečně kritických případů.

***

## 👁️ Sledování a Reakce na Tieru 1 a 2

Na Tieru 1 a 2 systém automaticky kontroluje příchozí uživatele na základě ban listu od Vašich partnerů. Chování systému závisí na úrovni, kterou jste si nastavili.

### Tier 1: Upozornění a Manuální Rozhodnutí 🟢🔴

Pokud máte nastavený **Tier 1 (Upozornění)** a obdržíte notifikaci o banu, zobrazí se ve Vašem Moderačním kanálu speciální zpráva s interaktivními tlačítky pro **okamžité rozhodnutí**.

| Tlačítko | Akce | Důsledek pro Uživatelovu historii |
| :--- | :--- | :--- |
| **🟢 Schválit a zabanovat** | Okamžitě zabanuje uživatele na **Vašem serveru**. | Rozhodnutí je uloženo do DB jako **CONFIRMED**. Při budoucím joinu uživatele na Váš server dojde k **Auto-Banu**. |
| **🔴 Ignorovat ban** | Nijak nereaguje. | Rozhodnutí je uloženo do DB jako **IGNORED**. Bot už nikdy nebude kontrolovat ani notifikovat o tomto konkrétním banu pro **Vaše servery**. |

> **Důležité při joinu:** Pokud se uživatel, na kterého se vztahuje notifikace, pokusí připojit **předtím, než moderátoři stihnou rozhodnout**, bot ho **okamžitě kickne**. Tím zabráníte případné okamžité škodě (spam, trolling), dokud se neschválí ban.

### Tier 2: Automatický Ban (Auto-Ban) 🤖

Při nastavení **Tieru 2 (Auto-Ban)** systém provede akci bez nutnosti zásahu moderátora, čímž zajišťuje maximální ochranu.

| Událost | Akce systému | Důsledek pro Uživatelovu historii |
| :--- | :--- | :--- |
| **Notifikace od partnera** | **Okamžitě zabanuje** uživatele na **Vašem serveru**. | Rozhodnutí je automaticky uloženo do DB jako **CONFIRMED**. |
| **Připojení crossbanovaného uživatele** | **Okamžitě zabanuje** uživatele při vstupu (on\_member\_join). | Zajišťuje, že uživatel nemůže ani vstoupit. |

> **Shrnutí Tieru 2:** Tento režim je vhodný pouze pro komunity, které **zcela důvěřují** svým partnerům a preferují rychlou ochranu před manuální kontrolou.