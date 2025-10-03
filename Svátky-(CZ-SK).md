# 📅 Automatické Oznámení Svátků (Jmenin)

Tento modul automaticky denně zasílá informace o českých a slovenských jmeninách a státních svátcích do předem určeného kanálu. Je to spolehlivý způsob, jak členům serveru připomenout, kdo má dnes svátek! 🎉

---

## ⚙️ Důležitá Oprávnění Bota

Aby modul mohl správně fungovat, potřebuje bot na vašem serveru určitá **oprávnění**. Ujistěte se, že bot má v cílovém kanále a na serveru následující oprávnění:

* **Číst zprávy** a **Zobrazit kanály**
* **Odesílat zprávy**: Pro posílání denních oznámení.
* **Spravovat zprávy**: Toto oprávnění je vyžadováno pro moderátory k nastavení modulu (ověřováno funkcí `has_moderator_permissions`).

---

## 💡 Co umí modul?

* **Denní oznámení**: Bot automaticky posílá informaci o svátcích (jmeninách) pro Českou republiku (CZ) a Slovenskou republiku (SK).
* **Státní svátky**: Zahrnuje také informaci, pokud se jedná o český nebo slovenský státní svátek.
* **Přesné časování**: Odesílání zpráv je přesně nastaveno na **00:01 SEČ/SELČ** a používá **Pražskou časovou zónu** (`Europe/Prague`), aby nedocházelo k chybám v čase při přechodu na letní/zimní čas. ⏰
* **Testovací režim**: Administrátoři mohou okamžitě odeslat testovací zprávu pro rychlou kontrolu funkčnosti a oprávnění. 🧪

---

## 🚀 Jak modul používat? (Pro Moderátory)

Správa modulu se provádí jediným, ale víceúčelovým příkazem **`/svatky`**.

| Příkaz | Parametr `action` | Parametr `channel` | Popis |
| :--- | :--- | :--- | :--- |
| **`/svatky`** | `on` | `[Kanál]` | **Zapne** denní posílání svátků. Oznámení budou chodit do vybraného kanálu. 🔔 |
| **`/svatky`** | `off` | *(Volitelné)* | **Vypne** posílání svátků na serveru. |
| **`/svatky`** | `test` | `[Kanál]` | **Okamžitě odešle** testovací zprávu s dnešními svátky do vybraného kanálu. Použijte pro ověření funkčnosti! |

### 🛠️ Jak Nastavit Funkci (Příklad)

1.  Zadejte příkaz `/svatky`.
2.  Jako `action` vyberte **`on`**.
3.  Jako `channel` vyberte kanál (např. `#kalendář`), kam má bot denní zprávy posílat.
4.  Potvrďte. Bot potvrdí nastavení, uloží kanál do databáze a denní zprávy začnou chodit.

---

### 🌐 Přehled Interní Logiky

* **Task Loop:** Automatická smyčka je nastavena, aby se spouštěla přesně v **00:01 s časovou zónou Praha** (`PRAGUE_TIME_0001`).
* **Datový zdroj:** Modul získává data z externí API (předpoklad: `https://svatky.adresa.info/json`).
* **Ukládání:** Nastavení se ukládá do databáze v tabulce **`guild_settings`** (sloupce `svatky_enabled` a `svatky_channel_id`).

Doufáme, že se vám bude modul Svátky líbit a přispěje k dobré náladě na vašem serveru! 🥳