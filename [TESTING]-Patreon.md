# Propojení Patreon a Discord účtů s botem

Tato dokumentace vás provede procesem nastavení a používání Discord bota pro synchronizaci rolí z Patreonu. Ať už jste administrátor serveru, který nastavuje integraci, nebo uživatel, který chce propojit svůj Patreon účet, najdete zde všechny potřebné kroky.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby modul **Patreon Sync** fungoval bez problémů, ujistěte se, že váš bot má na Discord serveru následující **oprávnění**:

* **Spravovat role** (`manage_roles`): **Klíčové oprávnění!** Bot potřebuje přidávat a odebírat role uživatelům na základě jejich Patreon podpory. Role bota na serveru musí být **výše** než role, které má přidělovat, aby mohl s rolemi manipulovat.

* **Číst zprávy/Zobrazit kanály**: Bot potřebuje vidět kanály, aby mohl detekovat příkazy.

* **Posílat zprávy**: Bot potřebuje posílat potvrzovací zprávy a instrukce uživatelům.

* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy (jako je `/linkpatreon`).

---

## 💡 Co modul umí?

Modul **Patreon Sync** slouží k automatické správě Discord rolí na základě podpory uživatelů na Patreonu.

* **Automatická synchronizace rolí**: Pravidelně kontroluje aktivní podporovatele vaší Patreon kampaně a automaticky jim přiděluje nebo odebírá Discord role podle nastaveného mapování.

* **Snadné propojení pro uživatele**: Poskytuje jednoduchý proces, jak si uživatelé mohou propojit svůj Discord účet s Patreonem, aniž by museli zadávat složité ID.

* **Podpora pro různé úrovně (tiery)**: Administrátoři mohou namapovat specifické Patreon úrovně na konkrétní Discord role.

* **Manuální spuštění synchronizace**: Administrátoři mohou kdykoli ručně spustit synchronizaci rolí.

* **Zrušení propojení účtu**: Uživatelé mohou své Patreon a Discord účty kdykoli odpojit.

* **Automatická správa databáze**: Bot automaticky vytváří databázové tabulky pro ukládání nastavení a propojených účtů.

---

## 🚀 Jak používat modul?

Modul Patreon Sync používá **slash příkazy** (`/`). Pro administraci jsou tyto příkazy omezeny na uživatele s oprávněním `Administrátor`.

### Základní použití: `/patreon [podpříkaz]`

### Pro administrátory serveru

Jako administrátor jste zodpovědní za nastavení bota na vašem Discord serveru a mapování Patreon úrovní (tierů) na Discord role.

#### Předpoklady pro administrátory

Než začnete, ujistěte se, že:

* Váš Discord bot je spuštěný a má správná oprávnění (zejména pro správu rolí) na vašem serveru. Role bota musí být **výše** než role, které má přidělovat.

* Máte svůj **Patreon `ACCESS_TOKEN`** nastavený jako proměnnou prostředí (`PATREON_ACCESS_TOKEN`) pro bota. Bez něj bot nemůže komunikovat s Patreon API.

* Znáte **ID své Patreon kampaně**. Najdete ho v URL adrese, když jste přihlášeni jako tvůrce a prohlížíte si nastavení kampaně nebo příspěvky, např. `patreon.com/creator/posts?campaign_id=XXXXXXXX`. To **XXXXXXXX** je vaše ID kampaně.

#### 1. Nastavení Patreon kampaně pro server: `/patreonsetup`

Nejprve musíte botovi říct, se kterou Patreon kampaní má pracovat na vašem Discord serveru.

* **Příkaz:** `/patreonsetup`

* **Parametry:**

    * `campaign_id` (povinné): ID vaší Patreon kampaně.

* **Příklad použití:** `/patreonsetup campaign_id:12345678`

* **Popis:** Zadejte ID vaší Patreon kampaně. Bot si toto ID uloží pro váš server a bude ho používat pro získávání informací o patronech.

#### 2. Mapování Patreon úrovní na Discord role: `/patreonmaprole`

Jakmile je kampaň nastavena, můžete namapovat konkrétní Patreon úrovně (tiery) na Discord role. Když uživatel podporuje určitý tier, bot mu automaticky přidělí odpovídající Discord roli.

* **Příkaz:** `/patreonmaprole`

* **Parametry:**

    * `patreon_tier_id` (povinné): ID Patreon úrovně.

    * `discord_role` (povinné): Discord role, která má být přiřazena.

* **Jak získat ID Patreon úrovně:** Jděte do nastavení svých úrovní na Patreonu (jako tvůrce). Když kliknete na úpravu konkrétního tieru, ID se zobrazí v URL, např. `patreon.com/creators/setup/tiers/edit?id=87654321`. To **87654321** je ID tieru.

* **Příklad použití:** `/patreonmaprole patreon_tier_id:87654321 discord_role:@Patreon Supporter`

* **Popis:** Zadejte ID Patreon úrovně a @zmínkou vyberte Discord roli, kterou mají patroni této úrovně získat. Ujistěte se, že role bota je na Discordu nastavena výše než mapované role, aby je mohl spravovat.

#### 3. Zrušení mapování rolí: `/patreonunmaprole` (volitelné)

Pokud chcete zrušit mapování určité Patreon úrovně na Discord roli, použijte tento příkaz.

* **Příkaz:** `/patreonunmaprole`

* **Parametry:**

    * `patreon_tier_id` (povinné): ID Patreon úrovně k zrušení mapování.

* **Příklad použití:** `/patreonunmaprole patreon_tier_id:87654321`

* **Popis:** Po zrušení mapování již bot nebude automaticky přidělovat ani odebírat roli pro daný tier.

#### 4. Manuální synchronizace rolí: `/patreonsyncnow` (volitelné)

Bot provádí automatickou synchronizaci rolí každých 30 minut. Pokud však potřebujete okamžitou aktualizaci rolí (například po novém patronovi), můžete synchronizaci spustit ručně.

* **Příkaz:** `/patreonsyncnow`

* **Parametry:** Žádné.

* **Příklad použití:** `/patreonsyncnow`

* **Popis:** Tento příkaz okamžitě spustí proces synchronizace pro váš server. Může to chvíli trvat v závislosti na počtu patronů.

### Pro uživatele (patrony)

Pokud jste patronem a chcete získat svou roli na Discord serveru, musíte propojit svůj Discord účet s Patreonem.

#### Předpoklady pro uživatele

* Máte aktivní Discord účet.

* Máte Patreon účet a jste **aktivním patronem** kampaně tvůrce na Patreonu, ke které se snažíte připojit. (Být "Free member" nemusí stačit, musíte mít aktivní podporu.)

#### 1. Propojení Discord účtu s Patreonem: `/linkpatreon`

Tento krok vygeneruje unikátní ověřovací kód, který použijete k prokázání vlastnictví vašeho Patreon účtu.

* **Příkaz:** `/linkpatreon`

* **Parametry:** Žádné.

* **Příklad použití:** `/linkpatreon`

* **Popis:** Bot vygeneruje unikátní kód. **Zkopírujte si tento kód!** Objeví se zpráva s instrukcemi, jak kód použít.

#### 2. Ověření propojení změnou 'Display Name'

Po vygenerování kódu musíte tento kód dočasně vložit do svého "Display Name" (Zobrazovaného jména) na Patreonu, aby ho bot mohl ověřit.

1.  **Přejděte na svůj Patreon profil:** Otevřete webový prohlížeč a přejděte na `https://www.patreon.com/settings/profile`. Ujistěte se, že jste přihlášeni ke **správnému Patreon účtu** (tomu, který podporuje tvůrce).

2.  **Najděte pole 'Display Name':** Na stránce nastavení profilu vyhledejte textové pole s názvem **"Display Name"** (Zobrazované jméno) nebo **"Public Name"** (Veřejné jméno). Toto je jméno, které ostatní vidí na Patreonu.

3.  **Vložte kód:** Do tohoto pole **dočasně vložte zkopírovaný ověřovací kód**. Můžete ho přidat na konec svého stávajícího jména, například: `VašeJméno YX1HVen89Co`.

4.  **Uložte změny:** Nezapomeňte kliknout na tlačítko "Save" (Uložit) nebo "Update Profile" (Aktualizovat profil) na stránce Patreonu.

    * **Důležité:** Patreon může mít omezení na frekvenci změn jména. Pokud jste jméno nedávno měnili, možná budete muset počkat.

#### 3. Dokončení ověření na Discordu: `/verifypatreon`

Jakmile jste kód vložili do svého Patreon Display Name a uložili změny, vraťte se na Discord a dokončete proces ověření.

* **Příkaz:** `/verifypatreon`

* **Parametry:** Žádné.

* **Příklad použití:** `/verifypatreon`

* **Popis:** Bot nyní zkontroluje vaše "Display Name" na Patreonu. Pokud najde vygenerovaný kód, ověří propojení účtů a přiřadí vám odpovídající roli (pokud jste aktivním patronem a tier je namapován). Poté si můžete své jméno na Patreonu změnit zpět.

#### 4. Zrušení propojení účtů: `/unlinkpatreon` (volitelné)

Pokud již nechcete mít propojený svůj Discord a Patreon účet, můžete propojení zrušit.

* **Příkaz:** `/unlinkpatreon`

* **Parametry:** Žádné.

* **Příklad použití:** `/unlinkpatreon`

* **Popis:** Bot odstraní propojení mezi vašimi účty a odebere vám všechny Patreon role na serveru.

## Důležité poznámky a řešení problémů

* **Být aktivním patronem**: Pro úspěšné propojení a získání rolí je **nezbytné být aktivním platícím patronem** kampaně. "Free members" nebo "declined" (odmítnuté) závazky nebudou synchronizovány.

* **Oprávnění bota**: Pokud bot nepřiděluje role, ujistěte se, že má na serveru dostatečná oprávnění a že jeho role je v seznamu rolí **nad** rolemi, které má přidělovat.

* **Časová prodleva**: Změny na Patreonu se nemusí projevit okamžitě. Doporučuje se počkat několik minut před opětovným spuštěním `/verifypatreon` nebo `/patreonsyncnow`.

* **API Token**: Pro administrátory je klíčové, aby byl `PATREON_ACCESS_TOKEN` správně nastaven v prostředí bota. Bez něj nebude fungovat žádná Patreon integrace.

* **Omezení změny jména**: Patreon může omezovat, jak často můžete měnit své "Display Name". Buďte si toho vědomi při testování.

* **Viditelnost profilu**: Ujistěte se, že vaše "Display Name" je na Patreonu veřejně viditelné, aby ho bot mohl přečíst.

Pokud narazíte na problémy, které tato dokumentace neřeší, kontaktujte prosím administrátora serveru pro další pomoc.