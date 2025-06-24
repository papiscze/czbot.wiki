# 🗳️ Modul Hlasování

Modul **Hlasování** umožňuje moderátorům zahajovat hlasování na Discord serveru. Díky tomuto modulu může komunita demokraticky rozhodovat o provedení moderátorských akcí (jako je vyloučení, zabanování, umlčení nebo varování uživatele) nebo o jakékoli vlastní otázce či tématu.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Hlasování** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Posílat zprávy**: Bot potřebuje posílat zprávy s hlasováním a výsledky.
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako je `/vote`).
* **Spravovat zprávy** (`manage_messages`): Bot potřebuje toto oprávnění k úpravě zpráv s hlasováním (např. pro zneaktivnění tlačítek po skončení).
* **Vyhazovat členy** (`kick_members`): Potřebné pro provedení akce `kick`, pokud hlasování projde.
* **Banovat členy** (`ban_members`): Potřebné pro provedení akce `ban`, pokud hlasování projde.
* **Timeout členy** (`moderate_members`): Potřebné pro provedení akce `mute`, pokud hlasování projde.
* **Posílat zprávy do soukromých zpráv (DM)**: Pro informování uživatele, proti kterému byla schválena moderátorská akce.

---

## 💡 Co modul umí?

* **Moderátorské hlasování**: Zahajte hlasování o:
    * **Vyhození (Kick)** uživatele.
    * **Zabanování (Ban)** uživatele.
    * **Umlčení (Mute)** uživatele na určitou dobu.
    * **Udělení varování (Warn)** uživateli.
* **Vlastní hlasování**: Spusťte obecné hlasování o jakémkoli textu nebo otázce, o které chcete, aby komunita rozhodla.
* **Interaktivní tlačítka**: Uživatelé hlasují pomocí tlačítek "ANO" a "NE" přímo pod zprávou s hlasováním.
* **Automatická aktualizace**: Zpráva s hlasováním se automaticky aktualizuje s aktuálním počtem hlasů.
* **Konečný výsledek**: Po uplynutí doby hlasování bot automaticky vyhodnotí výsledek a aktualizuje zprávu s konečným stavem.
* **Podmínky pro úspěch**:
    * Pro platné hlasování je potřeba minimálně **3 hlasy**.
    * Pro úspěšné schválení akce je potřeba, aby **60% (nebo více)** hlasů bylo "ANO".
* **Omezení hlasujících**:
    * Uživatelé nemohou hlasovat pro akci proti členovi s **vyšší nebo stejnou rolí**, pokud nejsou vlastníkem serveru.
    * Uživatelé mohou hlasovat pouze **jednou** v každém hlasování.
* **Oznámení DM**: Pokud moderátorská akce projde, bot se pokusí poslat soukromou zprávu cílovému uživateli s informacemi o provedené akci.
* **Integrace s ModCommands (volitelné)**: Pokud je na botovi načten cog `ModCommands`, modul **Hlasování** se pokusí logovat provedené moderátorské akce do systémových logů nebo databáze `ModCommands`.

---

## 🚀 Jak používat modul?

Modul Hlasování používá jednoduchý **slash příkaz**, který mohou spouštět pouze **moderátoři**.

### Základní použití: `/vote`

Tento příkaz zahájí nové hlasování.

* **Příkaz:** `/vote`
* **Parametry:**
    * `action` (povinné): **Typ hlasování**, které chcete spustit. Vyberte z předdefinovaných možností:
        * `Kick uživatele`
        * `Ban uživatele`
        * `Mute uživatele`
        * `Varovat uživatele`
        * `Vlastní text/otázka` (pro obecná hlasování bez cílového uživatele)
    * `reason` (povinné): **Důvod** moderátorské akce, nebo **text/otázka** pro "vlastní" hlasování.
    * `member` (volitelné): **Uživatel**, o kterém se hlasuje (pouze pro typy akcí `kick`, `ban`, `mute`, `warn`). Pro "vlastní text/otázka" se nevyplňuje.
    * `duration` (volitelné): **Doba trvání umlčení** (např. `5m` pro 5 minut, `1h` pro 1 hodinu, `1d` pro 1 den). Pouze pro typ akce `mute`. Maximálně 28 dní.
    * `vote_duration` (volitelné, výchozí 5 minut): **Doba trvání hlasování**. Vyberte z `1 minuta`, `5 minut` nebo `10 minut`.

#### Příklady použití:

* **Hlasování o vyhození uživatele:**
    ```
    /vote action:Kick uživatele member:@jmeno_uzivatele reason:Opakované porušování pravidel chatu
    ```
    *Bot vytvoří hlasování, zda má být `@jmeno_uzivatele` vyhozen kvůli "Opakovanému porušování pravidel chatu".*

* **Hlasování o umlčení uživatele na 30 minut:**
    ```
    /vote action:Mute uživatele member:@jmeno_uzivatele reason:Spamování obrázků duration:30m
    ```
    *Bot vytvoří hlasování, zda má být `@jmeno_uzivatele` umlčen na 30 minut kvůli "Spamování obrázků".*

* **Obecné hlasování (o vlastním textu):**
    ```
    /vote action:Vlastní text/otázka reason:Máme přidat nový kanál pro memy? vote_duration:10 minut
    ```
    *Bot vytvoří hlasování o otázce "Máme přidat nový kanál pro memy?", které potrvá 10 minut.*

---

### Důležité poznámky k použití:

* **Oprávnění moderátora**: Příkaz `/vote` mohou používat pouze uživatelé s oprávněním "Spravovat zprávy" (nebo ekvivalentním oprávněním nastaveným ve vaší funkci `has_moderator_permissions`).
* **Role bota**: Pro moderátorské akce (kick, ban, mute) musí mít **role bota vyšší pozici** než role cílového uživatele, jinak akci nebude moci provést, i kdyby hlasování prošlo.
* **Duplicitní hlasování**: Nelze zahájit další moderátorské hlasování o stejném uživateli, dokud to předchozí neskončí.
* **Vlastní hlasování**: Pro "Vlastní text/otázka" se nevybírá žádný uživatel a nezadává se doba trvání.

---

Doufáme, že tento modul Hlasování pomůže vaší komunitě lépe se zapojit do důležitých rozhodnutí na serveru!