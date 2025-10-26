# 🛡️ CrossBan: Federativní Systém Banování (Anti-Raid/Anti-Trolling)

Modul **CrossBan** transformuje banování uživatelů na vašem serveru z lokální akce na **federativní rozhodnutí**. Cílem je zamezit trollům a raiderům v rychlém přeskakování mezi partnerskými servery a **zvýšit bezpečnost** celé sítě.

Systém je založen na **dobrovolném partnerství** mezi servery a **plné transparentnosti** o tom, kdo komu důvěřuje.

***

## 💡 Základní Funkcionalita a Transparentnost

CrossBan funguje na principu **oboustranné peer-to-peer federace** (server-to-server):

1.  **Iniciace Banu:** Když moderátor na **Serveru A** spustí příkaz `/crossban ban`, uživatel je okamžitě zabanován na Serveru A a je zapsán do centrálního *crossban listu*.
2.  **Notifikace:** Bot se podívá do databáze a zjistí, které servery explicitně navázaly partnerství se Serverem A.
3.  **Akce Partnera:** Všem těmto partnerům (např. **Server B** a **Server C**) je odeslána notifikace. Konkrétní reakce závisí na jejich **Nastaveném Tieru** (viz níže).
4.  **Auto-Ban (Tier 2):** Pokud má partner nastavený Tier 2, ban je proveden **automaticky**.

> **Klíčová transparentnost:** V notifikaci je vždy uvedeno, **KDO** (který server) ban inicioval a **PROČ**.

***

## ⚙️ Správa a Nastavení

Nastavení CrossBan na serveru probíhá ve dvou krocích: **1. Stanovení Tieru (reakce)** a **2. Navázání Partnerství (příjem/sdílení dat)**.

### 1. Nastavení Tieru (Reakce na Ban)

Tento příkaz určuje, **jakým způsobem bude Váš server reagovat** na crossbany od partnerů.

| Příkaz | Hodnota | Reakce na Vašem serveru | Požadované kanály |
| :--- | :--- | :--- | :--- |
| `/crossban tier 0` | Vypnuto | **IGNOROVAT** všechny crossbany. Bot nebude reagovat. (Výchozí stav) | Žádné |
| `/crossban tier 1` | Upozornění | **NOTIFIKOVAT** moderátory (v `mod_channel`) a **zobrazit tlačítka** pro ruční schválení/ignorování. | **Moderační kanál** (pomocí `mod_channel`) |
| `/crossban tier 2` | Auto-Ban | **AUTOMATICKY BANUJEME** každého, kdo je na listu od partnera. | **Moderační kanál** (doporučeno pro log) |

* **Příklad:** `/crossban tier 1 mod_channel:#mod-log`

---

### 2. Správa Partnerství (Federace)

Partnerství je **oboustranná vazba**. Server, který se připojí, získává data, a zároveň sdílí svůj aktuální Tier a informace s partnerem.

#### A) Získání Vašeho Partnerského Kódu (Pro připojení jiných)

Chcete-li, aby se k Vám mohl připojit jiný server, musíte jim sdělit Váš kód.

* **Příkaz:** `/crossban partner_code`
* **Akce:** Bot vygeneruje a zobrazí **unikátní, trvalý kód** (např. `CB1A7B2X9`).
* **Použití:** Tento kód sdělíte serveru, který se k Vám chce připojit.

#### B) Navázání Partnerství

Chcete-li **přijímat notifikace** od jiného serveru a sdílet s ním svá banovací data, připojíte se k němu pomocí jeho kódu.

* **Příkaz:** `/crossban partner_connect <code>`
* **Akce:** Vytvoří se permanentní oboustranná vazba. Od této chvíle si servery vyměňují data (dle Tieru obou stran).
* **Podmínka:** Musíte mít nastavený **Tier 1** nebo **Tier 2**.

#### C) Zobrazení Aktuálních Partnerství 🆕

Nový příkaz pro přehled o všech aktivních spojeních.

* **Příkaz:** `/crossban partners`
* **Akce:** Zobrazí seznam všech aktuálních partnerů (ID, Jméno), Tier, který partnerovi nabízíte, a Tier, který partner nabízí Vám. Nejdůležitější je **tajný kód pro rozvázání** partnerství.

#### D) Rozvázání Partnerství ✂️

Partnerství je oboustranné. K jeho rozvázání je potřeba použít **tajný kód partnerství**, který se zobrazí v `/crossban partners`.

* **Příkaz:** `/crossban dissolve <code>`
* **Akce:** **Permanentní vazba se zruší pro oba servery**. Přestanete dostávat notifikace a Váš partner od Vás přestane dostávat data.

***

## 🚀 Hlavní Příkaz pro Banování

Tento příkaz je srdcem celého systému. Spustí ban, zanese ho do globálního listu a odešle notifikace partnerům.

### `/crossban ban`

| Příkaz | Popis | Oprávnění |
| :--- | :--- | :--- |
| `/crossban ban <member> <reason>` | Zabanuje uživatele na **Vašem serveru** a přidá ho do **centrálního listu** pro notifikace partnerům. | `Zabanovat členy` |

* **Příklad:** `/crossban ban @BadGuy Raiding a spamování soukromých zpráv.`
* **Doporučení:** Používejte tento příkaz jen u závažných případů (trolling, raidy, porno, apod.).

***

## 👁️ Sledování a Reakce na Tieru 1 a 2

Na Tieru 1 a 2 systém automaticky kontroluje příchozí uživatele na základě ban listu od Vašich partnerů.

### Tier 1: Upozornění a Manuální Rozhodnutí 🟢🔴

Pokud máte nastavený **Tier 1 (Upozornění)** a obdržíte notifikaci, zobrazí se ve Vašem Moderačním kanálu speciální zpráva s interaktivními tlačítky pro **okamžité rozhodnutí**.

| Tlačítko | Akce | Důsledek pro Uživatelovu historii |
| :--- | :--- | :--- |
| **🟢 Schválit a zabanovat** | Okamžitě zabanuje uživatele na **Vašem serveru**. | Rozhodnutí je uloženo do DB jako **CONFIRMED**. Při budoucím joinu uživatele na Váš server dojde k **Auto-Banu**. |
| **🔴 Ignorovat ban** | Nijak nereaguje. | Rozhodnutí je uloženo do DB jako **IGNORED**. Bot už nikdy nebude kontrolovat ani notifikovat o tomto konkrétním banu pro **Váš server**. |

> **Důležité při joinu (KICK):** Pokud se uživatel, na kterého se vztahuje notifikace, pokusí připojit **předtím, než moderátoři stihnou rozhodnout**, bot ho **okamžitě kickne**. Tím zabrání případné okamžité škodě (spam, trolling), dokud se neschválí ban.

### Tier 2: Automatický Ban (Auto-Ban) 🤖

Při nastavení **Tieru 2 (Auto-Ban)** systém provede akci bez nutnosti zásahu moderátora.

| Událost | Akce systému |
| :--- | :--- |
| **Notifikace od partnera** | **Okamžitě zabanuje** uživatele na **Vašem serveru**. |
| **Připojení crossbanovaného uživatele** | **Okamžitě zabanuje** uživatele při vstupu (`on_member_join`). |

> **Shrnutí Tieru 2:** Tento režim je vhodný pouze pro komunity, které **zcela důvěřují** svým partnerům a preferují rychlou ochranu před manuální kontrolou.