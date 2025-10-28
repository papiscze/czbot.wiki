# 💾 Zálohování a Obnova Serverů

Tento modul (Cog) umožňuje administrátorům vytvořit **šablonu struktury** celého Discord serveru. Jde o klíčový nástroj pro rychlou obnovu nastavení serveru v případě narušení, chybné konfigurace nebo při potřebě duplikovat strukturu komunity.

---

## 🔒 Klíčová oprávnění

Pro správnou funkci musí mít bot na serveru maximální možná oprávnění. Doporučujeme mu udělit roli s oprávněním **Administrátor**.

---

## 💡 Co zálohujeme a co ne?

Záloha cílí pouze na **strukturu serveru**, ne na jeho obsah.

### ✅ **Co záloha ZAHRNUJE (Struktura)**

* **Role:** Názvy, barvy, oprávnění a nastavení všech rolí (kromě `@everyone`).
* **Kanály a Kategorie:** Názvy, typy (textový, hlasový) a uspořádání všech kanálů a kategorií.

### ❌ **Co záloha NEZAHRNUJE (Obsah)**

* **Historie zpráv:** Chat se neukládá a neobnovuje.
* **Členové:** Seznam členů serveru se neobnovuje.
* **Emoji:** Vlastní emoji nejsou součástí zálohy struktury.
* **Ikona serveru:** Ikona není automaticky obnovena.

---
## 🛡️ Bezpečnost a Ukládání Dat

### Ukládání záloh
Záloha není ukládána přímo na Discordu, ale je uložena jako jednoduchý **JSON soubor** na serveru hostitele bota. Soubor je pojmenován podle **unikátního ID** vašeho serveru.

* **Lokalita:** Soubory se ukládají lokálně na hosting bota.
* **Formát:** Struktura serveru je uložena jako nešifrovaný textový formát **JSON**. Obsahuje pouze veřejné informace o struktuře (názvy rolí, kanálů, číselné hodnoty oprávnění).

### Zabezpečení proti zneužití (Obnova na novém serveru)
Pro zajištění, že zálohu může obnovit pouze oprávněný administrátor, který ji vytvořil, používáme **jednorázový ověřovací kód**:

1.  **Generování:** Při každém použití `/backup save` bot vygeneruje **nový, unikátní kód**.
2.  **Dostupnost:** Tento kód je zobrazen pouze administrátorovi, který příkaz provedl, a je dočasně uložen v paměti bota spolu s ID původního serveru.
3.  **Obnova:** Při obnově na **novém serveru** musíte tento kód zadat. Kód slouží k prokázání, že jste oprávněni zálohu s daným ID serveru použít.
4.  **Spotřebování:** Po úspěšné obnově je kód **zneplatněn** a již nelze použít pro další přenos.

---

## 🚀 Jak modul používat? (Pro Administrátory)

Všechny příkazy jsou dostupné v rámci skupiny **`/backup`** a jsou určeny pouze pro uživatele s oprávněním **Administrátor**.

### 1. Vytvoření zálohy

Uložte aktuální stav rolí a kanálů serveru do šablony a získejte ověřovací kód pro obnovu na novém serveru.

#### Příkaz: `/backup save`

| Parametr | Popis | Příklad |
| :--- | :--- | :--- |
| **Žádný** | Příkaz nevyžaduje žádné parametry. | `/backup save` |

> 🔑 **Důležité:** Po úspěšném uložení bot vygeneruje **jednorázový ověřovací kód** a zobrazí jej ve zprávě. Tento kód si **musíte uschovat**, pokud chcete zálohu použít na jiném Discord serveru.
>
> ⏳ **Omezení:** Příkaz lze použít pouze **jednou za 24 hodin** na server. Předejdete tím zbytečnému zatěžování úložiště.

---

### 2. Obnova ze zálohy

Obnovte strukturu serveru z dříve uložené šablony.

#### Příkaz: `/backup restore`

| Parametr | Popis | Použití |
| :--- | :--- | :--- |
| `code` (volitelné) | **Ověřovací kód** získaný z příkazu `/backup save`. Vyžadován POUZE, pokud obnovujete zálohu na **jiném serveru**, než kde byla vytvořena. | `/backup restore code:ABC123XYZ` |
| **Bez kódu** | Obnovuje se záloha spojená s **aktuálním serverem**. | `/backup restore` |

> ⚠️ **Důležité upozornění a Ověření**
>
> 1.  **Obnova PŘIDÁVÁ, nemaže:** Příkaz **NEODSTRANÍ** stávající kanály a role. Místo toho **PŘIDÁ** všechny prvky ze šablony.
> 2.  **Kontrola prázdného serveru:** Obnova provedená **bez kódu** (na původním serveru) je možná, jen pokud server obsahuje **pouze základní prvky** (do 3 kanálů a 3 rolí). Pokud server již obsahuje vlastní kanály a role, obnova se zablokuje, dokud server **ručně nevyčistíte**.
> 3.  **Časový limit:** Příkaz lze použít pouze **jednou za 24 hodin** na server.
> 4.  **Kód se spotřebuje:** Při úspěšné obnově na novém serveru se zadaný kód **zneplatní** a nelze jej znovu použít.