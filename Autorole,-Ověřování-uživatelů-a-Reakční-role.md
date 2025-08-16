# 📚 Průvodce používáním bota pro role a ověřování uživatelů

Vítejte v průvodci používáním našeho Discord bota pro správu rolí! Tento modul vám pomůže se **samoověřením** na serveru a také s využíváním **reakčních rolí** a **automatických rolí**, díky kterým si můžete sami přidávat nebo odebírat role pouhým kliknutím na emoji, a noví uživatelé získají roli automaticky.

---

## ⚙️ Důležitá oprávnění bota pro správnou funkci

Aby mohl bot správně spravovat role a ověřování, potřebuje na vašem Discord serveru určitá oprávnění. Pokud některé funkce nefungují, ujistěte se, že bot má v kanálech, kde ho chcete používat (a celkově na serveru), následující oprávnění:

* **Číst zprávy/Zobrazit kanály**: Aby mohl bot vidět zprávy a reagovat na ně.
* **Posílat zprávy**: Aby mohl bot odesílat potvrzení a informační zprávy.
* **Spravovat role**: Toto je **klíčové oprávnění**! Bez něj bot nemůže přidělovat ani odebírat role uživatelům.
* **Vkládat odkazy**: Aby mohl bot posílat odkazy (např. na kanály).
* **Používat příkazy aplikací**: Aby bot mohl reagovat na `/slash` příkazy.
* **Používat externí emoji**: Není nutné pro funkčnost, ale může zlepšit vizuální stránku (např. ✅, ❌).
* **Přidat reakce**: Aby mohl bot přidávat reakce na zprávy pro reakční role.

---

## 🛡️ Ověřování uživatelů: Získejte přístup na server!

Některé servery používají ověřovací systém, aby se ujistily, že noví členové jsou skuteční uživatelé, a aby jim udělily speciální roli, která jim odemkne zbytek serveru.

### Jak se ověřit (pro běžné uživatele)

Pro ověření a získání role je proces velmi jednoduchý:

1.  **Napište příkaz**: Do chatovacího pole v libovolném kanálu napište `/verify overit`.
2.  **Odešlete příkaz**: Stiskněte `Enter`.

Pokud je na serveru nastavena ověřovací role, bot vám ji automaticky přidělí a potvrdí to zprávou, kterou uvidíte jen vy.

#### Příklad:

* **Vy**: Do chatu napíšete:
    ```
    /verify overit
    ```
* **Odpověď bota (vidíte jen vy)**:
    ```
    Ověření úspěšné, získali jste roli Ověřený Uživatel. ✅
    ```

---

## 🛠️ Správa rolí (POUZE PRO MODERÁTORY)

Tato sekce je určena **pouze pro moderátory** serveru, kteří mají oprávnění `Spravovat zprávy` a `Spravovat role`. Tyto příkazy slouží k nastavení a správě ověřovací role a reakčních rolí.

### Správa ověřovací role

* **`verify set <role>`**:
    * **Popis**: Nastaví roli, kterou uživatel získá po použití příkazu `/verify`.
    * **Použití**: `/verify set role:@NazevRole` (vyberte roli z nabídky Discordu)
    * **Příklad**:
        ```
        /verif set role:Ověřený uživatel
        ```
        **Výsledek bota**:
        ```
        Role pro ověření byla nastavena na Ověřený uživatel ✅
        ```
* **`verify remove`**:
    * **Popis**: Odstraní aktuálně nastavenou ověřovací roli pro server. Uživatelé pak nebudou moci získat roli přes `/verify`.
    * **Použití**: `/verify remove`
    * **Příklad**:
        ```
        /verify remove
        ```
        **Výsledek bota**:
        ```
        Role pro ověření byla odstraněna. ✅
        ```

---

## 🚀 Automatické role: Role pro nováčky automaticky!

Automatické role (neboli "autorole") jsou skvělý způsob, jak automaticky přidělit novým členům na serveru uvítací roli, aniž by museli cokoli dělat. Tato funkce usnadňuje správu a zajišťuje, že noví členové ihned získají základní oprávnění nebo vizuální označení.

### Jak to funguje?

* Moderátor nastaví jednu roli, která bude sloužit jako automatická.
* Jakmile se **nový uživatel** (nikoli bot!) připojí na server, bot mu automaticky přidělí tuto předem nastavenou roli.

> **⚠️ Důležité!** Pro správné fungování funkce automatických rolí musí být role bota v hierarchii rolí **nad** rolí, kterou má automaticky přidělovat. . Pokud je automatická role výše než role bota, bot nebude mít oprávnění ji přidat a odešle upozornění do nastaveného **changelog kanálu**.

### Příkazy pro moderátory:

Správu automatických rolí provádějí moderátoři pomocí příkazu `/autorole` a jeho pod-příkazů:

* **`/autorole set <role>`**:
    * **Popis**: Nastaví vybranou roli jako automatickou. Jakýkoli nový uživatel, který se připojí, ji automaticky získá.
    * **Použití**: `/autorole set role:@NazevRole`
    * **Příklad**:
        ```
        /autorole set role:Člen
        ```
* **`/autorole disable`**:
    * **Popis**: Zakáže funkci automatické role. Bot přestane novým uživatelům automaticky přidělovat role.
    * **Použití**: `/autorole disable`

---

## 🙋‍♀️ Reakční role: Role na jedno kliknutí!

Reakční role vám umožňují získat nebo odebrat si role na serveru pouhým kliknutím na emoji u konkrétní zprávy. Je to skvělý způsob, jak si vybrat role, které vás zajímají (např. pro notifikace, přístup k určitým kanálům, nebo pro označení zájmů).

### Jak získat nebo odebrat reakční roli (pro běžné uživatele)

1.  **Najděte zprávu s reakčními rolemi**: Moderátoři serveru obvykle umístí zprávu s reakčními rolemi do speciálního kanálu (např. `#roles`, `#role-výběr`). Tato zpráva bude obsahovat seznam emoji a k nim přiřazených rolí.
2.  **Klikněte na emoji**: Jednoduše klikněte na emoji pod touto zprávou, které odpovídá roli, kterou chcete získat.
3.  **Pro odebrání role**: Pokud roli již máte a kliknete na stejné emoji znovu, role se vám odebere.

#### Příklad:

Představte si zprávu v kanálu `#výběr-rolí`:

> "Vyberte si role pro notifikace!
> 🔔 **Zprávy** - Novinky ze serveru
> 🎮 **Hráč** - Obecné herní diskuse"

* **Vy**: Kliknete na emoji 🔔. Bot vám přidělí roli "Zprávy".
* **Vy**: Kliknete na emoji 🎮. Bot vám přidělí roli "Hráč".
* **Vy**: Kliknete znovu na emoji 🔔. Bot vám odebere roli "Zprávy".

---

### Správa reakčních rolí

* **`reactionroles nastavit <id_zprávy> <emoji> <role>`**:
    * **Popis**: Nastaví, že po kliknutí na konkrétní `emoji` u zprávy s daným `id_zprávy` uživatel získá `role`.
    * **Jak získat ID zprávy**: Přejděte na zprávu, klikněte na tři tečky (více možností) a zvolte "Kopírovat ID zprávy".
    * **Použití**: `/reactionroles nastavit message_id:123456789012345678 emoji:🔔 role:@Notifikace`
    * **Důležité**: Bot musí být schopen přidat reakci na zprávu (musí mít oprávnění `Přidat reakce` v daném kanále) a role, kterou nastavujete, nesmí být výše než nejvyšší role bota.
    * **Příklad**:
        ```
        /reactionroles nastavit message_id:123456789012345678 emoji:🎮 role:Hráč
        ```
        **Výsledek bota (ephemeral)**:
        ```
        Reakční role byla nastavena pro zprávu 123456789012345678 s emoji 🎮.
        ```
* **`reactionroles odstranit <id_zprávy> <emoji>`**:
    * **Popis**: Odstraní reakční roli spojenou s konkrétním `emoji` u zprávy s daným `id_zprávy`. Bot také odstraní svou reakci ze zprávy.
    * **Použití**: `/reactionroles odstranit message_id:123456789012345678 emoji:🔔`
    * **Příklad**:
        ```
        /reactionroles odstranit message_id:123456789012345678 emoji:🎮
        ```
        **Výsledek bota (ephemeral)**:
        ```
        Reakční role byla odstraněna pro zprávu 123456789012345678 s emoji 🎮.
        ```
* **`reactionroles list`**:
    * **Popis**: Zobrazí seznam všech aktivních reakčních rolí nastavených na serveru, včetně ID zprávy, emoji a role.
    * **Použití**: `/reactionroles list`
    * **Příklad**:
        ```
        /reactionroles list
        ```
        **Výsledek bota (ephemeralní embed)**:
        ```
        📋 Seznam reakčních rolí
        - Zpráva ID: `123456789012345678` | Emoji: 🎮 | Role: @Hráč
        - Zpráva ID: `987654321098765432` | Emoji: ✅ | Role: @Oznámení
        ```

### Správa dočasných rolí

Dočasné role umožňují moderátorům přiřadit uživatelům roli na omezenou dobu, po jejímž uplynutí je role automaticky odebrána. To je užitečné pro dočasné oprávnění, tresty nebo speciální události.

* **`temp_role set <uživatel> <role> <doba_trvání>`**:
    * **Popis**: Přiřadí uživateli dočasnou roli na specifikovanou dobu.
    * **Doba trvání formát**: Použijte číslo následované písmenem: `s` (sekundy), `m` (minuty), `h` (hodiny), `d` (dny). Např. `30m`, `2h`, `7d`.
    * **Použití**: `/temp_role set member:@Uživatel role:@DočasnáRole duration:1h`
    * **Důležité**: Bot musí mít oprávnění `Spravovat role` a jeho nejvyšší role musí být nad rolí, kterou se snažíte přiřadit.
    * **Příklad**:
        ```
        /temp_role set member:Pepa Novák role:Mute duration:30m
        ```
        **Výsledek bota (ephemeral)**:
        ```
        Roli @Mute byla přidělena uživateli @Pepa Novák do 08.07.2025 10:40 UTC. ✅
        ```
* **`temp_role remove <uživatel> <role>`**:
    * **Popis**: Ručně odebere dočasnou roli uživateli před vypršením času.
    * **Použití**: `/temp_role remove member:@Uživatel role:@DočasnáRole`
    * **Příklad**:
        ```
        /temp_role remove member:Pepa Novák role:Mute
        ```
        **Výsledek bota (ephemeral)**:
        ```
        Role @Mute byla odebrána uživateli @Pepa Novák. ✅
        ```
* **`temp_role list`**:
    * **Popis**: Zobrazí seznam všech aktivních dočasných rolí na serveru, včetně uživatele, role a času vypršení.
    * **Použití**: `/temp_role list`
    * **Příklad**:
        ```
        /temp_role list
        ```
        **Výsledek bota (ephemeralní embed)**:
        ```
        ⏳ Seznam dočasných rolí
        - Uživatel: @Pepa Novák
        - Role: @Mute
        - Vyprší: **08.07.2025 10:40 UTC**
        - Uživatel: @Anna Veselá
        - Role: @VIP
        - Vyprší: **15.07.2025 12:00 UTC**
        ```

---

Doufáme, že vám tento průvodce pomůže efektivně využívat funkce našeho bota pro správu rolí! Pokud máte jakékoli dotazy nebo narazíte na problémy, neváhejte se zeptat administrátorů serveru nebo bot supportu.