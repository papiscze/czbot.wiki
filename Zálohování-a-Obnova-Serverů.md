# 💾 Zálohování a Obnova Serverů

Tento modul (Cog) umožňuje administrátorům vytvořit **šablonu struktury** celého Discord serveru. Jde o klíčový nástroj pro rychlou obnovu nastavení serveru v případě narušení, chybné konfigurace, nebo při potřebě duplikovat strukturu komunity.

---

## 🔒 Klíčová oprávnění

Pro správnou funkci musí mít bot na serveru maximální možná oprávnění. Doporučujeme mu udělit roli s oprávněním **Administrátor**.

---

## 💡 Co zálohujeme a co ne?

### ✅ **Co záloha ZAHRNUJE (Struktura)**

* **Role:** Názvy, barvy, oprávnění a nastavení všech rolí (kromě `@everyone`).
* **Kanály a Kategorie:** Názvy, typy (textový, hlasový) a uspořádání všech kanálů a kategorií.

### ❌ **Co záloha NEZAHRNUJE (Obsah)**

* **Historie zpráv:** Chat se neukládá a neobnovuje.
* **Členové:** Seznam členů serveru se neobnovuje. Obnovený server je na členy prázdný.
* **Emoji:** Vlastní emoji nejsou součástí zálohy struktury.
* **Ikona serveru:** Ikona není automaticky obnovena.

---

## 🚀 Jak modul používat? (Pro Administrátory)

Všechny příkazy jsou dostupné v rámci skupiny **`/backup`** a jsou určeny pouze pro uživatele s oprávněním **Administrátor**.

### 1. Vytvoření zálohy

Uložte aktuální stav rolí a kanálů serveru do šablony.

#### Příkaz: `/backup save`

| Parametr | Popis | Příklad |
| :--- | :--- | :--- |
| **Žádný** | Příkaz nevyžaduje žádné parametry. | `/backup save` |

> 💾 **Co se stane:** Bot uloží šablonu struktury na svůj hosting. Získáte potvrzení s cestou k záložnímu souboru (pro technické účely).

---

### 2. Obnova ze zálohy

Obnovte strukturu serveru z dříve uložené šablony.

#### Příkaz: `/backup restore`

| Parametr | Popis | Příklad |
| :--- | :--- | :--- |
| **Žádný** | Příkaz spustí proces obnovy z poslední uložené šablony. | `/backup restore` |

> ⚠️ **Důležité upozornění!**
>
> 1.  **Obnova přidává, nemaže:** Příkaz **NEODSTRANÍ** stávající kanály a role. Místo toho **PŘIDÁ** všechny prvky ze šablony. Pro **čistou** obnovu byste měli nejprve **ručně smazat** všechny kanály a role, které chcete nahradit.
> 2.  **Časový limit:** Kvůli omezením Discord API lze tento příkaz použít pouze **jednou za 24 hodin** na server, což chrání server před neúmyslným přetížením.