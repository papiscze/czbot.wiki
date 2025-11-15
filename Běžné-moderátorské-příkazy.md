# 🛠️ Moderační příkazy

Tento modul poskytuje sadu **základních moderačních nástrojů** pro efektivní správu vašeho Discord serveru. Všechny moderační akce jsou automaticky logovány do databáze, což umožňuje snadný přehled a audit.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl modul správně fungovat, ujistěte se, že bot má na vašem Discord serveru následující **oprávnění**:

| Kategorie | Oprávnění | Účel |
| :--- | :--- | :--- |
| **Základní** | Číst zprávy/Zobrazit kanály, Posílat zprávy, Používat příkazy aplikací | Základní komunikace a příjem příkazů. |
| **Moderace** | Spravovat zprávy | Pro příkaz `/clear`. |
| | Vykopnout členy | Pro příkaz `/kick`. |
| | Zabanovat členy | Pro příkaz `/ban`. |
| | Umlčet členy (Timeout) | Pro příkaz `/mute`. |
| **Automatizace** | Měnit úroveň ověření | Pro Raid Prevenci. |
| | Spravovat kanály | Pro `/slowmode` a `/statistiky` (dynamické kanály). |
| **Komunikace** | Zasílat soukromé zprávy (DM) | Upozornění uživatelů o moderačních akcích. |

---

## 💡 Přehled funkcí moderačního modulu

* **Umlčení (`/mute`)**: Dočasné omezení komunikace (timeout).
* **Varování (`/warn`)**: Upozornění uživatele se záznamem do databáze.
* **Vyhození (`/kick`)**: Odstranění uživatele ze serveru.
* **Zabanování (`/ban`)**: Trvalý zákaz vstupu na server.
* **Smazání zpráv (`/clear`)**: Rychlé smazání zpráv s různými filtry.
* **Zpomalení chatu (`/slowmode`)**: Nastavení prodlevy mezi zprávami.
* **Logování akcí**: Všechny akce jsou zaznamenány do databáze (ModLog).
* **Raid Prevence**: Automatická detekce a reakce na náhlý nával nových členů.
* **Automatické odpovědi (`/autoodpoved`)**: Reakce na klíčová slova.
* **Dynamické kanály (`/statistiky`)**: Kanály zobrazující aktuální statistiky serveru.

---

## 🚀 Použití moderačních příkazů

Všechny moderační příkazy jsou dostupné **pouze pro moderátory serveru**.

### a. Umlčení uživatele: `/mute`
Dočasně omezí schopnost uživatele komunikovat (Timeout).

| Parametr | Typ | Povinný | Popis |
| :--- | :--- | :--- | :--- |
| `user` | `<@uživatel>` | Ano | Uživatel, kterého chcete umlčet. |
| `duration` | `Text` | Ano | Délka umlčení (např. `30m`, `2h`, `7d`). Max. 28 dní. |
| `reason` | `Text` | Ne | Důvod umlčení. |
| `log_to_db` | `Boolean` | Ne | Zda má být akce zaznamenána do DB. **(Výchozí: True)** |

#### Příklad: