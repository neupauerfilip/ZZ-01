# ZZ-01 V16.3 – záchrana při nekonečném načítání

- Při nedokončeném startu po 15 sekundách zastaví úvodní animaci samostatná obrazovka s možností opakování a ručního přihlášení.
- Ruční přihlášení přeskočí automatické obnovení relace bez mazání lokálních školních záznamů nebo vypnutí autentizace; školní obsah zůstane nepřístupný do úspěšného ověření účtu.
- Po úspěšném ručním přihlášení se jednorázový příznak obnovy odstraní z adresy.
- Odstraněno nekonečné dotazování na dokončení inicializace v intervalu 100 ms; zamezeno duplicitní obnově účtu během inicializace a ručního přihlášení. Běžná pozdější synchronizace práv zůstává zachována.
- Pokud se zpožděný start nakonec úspěšně dokončí, obrazovka obnovy sama zmizí. Bez úprav databáze nebo školního bodování.

# ZZ-01 V16.2 – spuštění na mobilu

- Po 15 sekundách čekání lze stránku načíst znovu. Při pozdní odpovědi aplikace pokračuje sama.
- Knihovny pro export do Excelu a PDF se načítají asynchronně.
- Ikona na ploše otevírá kořen aplikace místo složky s ikonami.

# ZZ-01 CROSS-TEACHER SYNC FIX

- opraven kritický 403 konflikt při synchronizaci sdílených tříd mezi více učiteli
- nové třídy se nyní pouze vkládají; existující cizí třídy se při běžné synchronizaci znovu nevkládají přes UPSERT
- sdílený název/školní rok třídy se aktualizuje jen po skutečné editaci uživatelem s oprávněním
- stejný bezpečný model je použit pro žáky: nový žák se vloží, existující profil se mění jen po explicitní editaci
- sdílené předměty se znovu nevkládají, pokud už ve škole existují
- tím se odstraní stav, kdy GET školních tříd vracel 200, ale následný POST/UPSERT skončil 403 a UI zůstalo na starých lokálních datech
- ověřeno RLS testem: třídu vytvořenou testovacím učitelem vidí i admin
- JavaScript prošel kontrolou syntaxe `node --check`

# ZZ-01 SCHOOL SYNC FIX + CLASS PICKER

- Opraveno ukládání školních tříd a žáků: po vytvoření/přidání se synchronizace se Supabase spustí okamžitě, ne pouze přes odložený časovač.
- Obrazovka Moje třídy při otevření zkusí dorovnat lokální a serverová školní data.
- Každý schválený učitel může otevřít „Vybrat z tříd školy“ a přidat si existující školní třídu ke svým třídám.
- Právo `manageClasses` je potřeba jen pro založení/editaci společné třídy, ne pro její použití.
- Dialog Třídy školy má ruční tlačítko „Obnovit ze serveru“.
- Při zakládání nové třídy je nejdřív nabídnuta možnost použít již existující třídu školy.
- Lokální změny se při chybě serveru nemažou; aplikace je ponechá v zařízení pro další pokus o synchronizaci.

# ZZ-01_SUPABASE_SCHOOL_STRUCTURE — sdílené třídy, žáci a předměty

- přidána skutečná Supabase vrstva pro školní třídy, žáky, zápisy žáků do tříd a přiřazení učitelů
- jedna školní třída a jeden žák mají stabilní serverové UUID; stávající lokální ID zůstává jako `client_key`, takže se nerozbije historie ani odkazy v aplikaci
- třídy a seznamy žáků jsou společné pro školu, zatímco každý učitel má vlastní přiřazení tříd a vlastní předměty
- přidán samostatný katalog `teacher_subjects`, takže předmět učitele existuje i tehdy, když ještě není přiřazen žádné třídě
- změny názvu třídy, školního roku, jména žáka, přiřazení žáků a předmětů se po připojení synchronizují do Supabase
- odebrání žáka ze třídy se vede jako historicky bezpečné neaktivní členství; starší lokální kopie nemá automaticky mazat novější změny jiného učitele
- po přihlášení se školní struktura načte ze Supabase a lokální body, skříňky, inventář a další osobní stav učitele se při tom zachovají
- při obnovení internetu se odložené změny školní struktury znovu synchronizují
- připravená tabulka `student_accounts` pro budoucí propojení žáka se skutečným účtem; zatím není z klientské aplikace přístupná
- připraven neměnný `student_point_events` ledger pro budoucí scoring žáků, testy, výzvy a další zdroje kladných/záporných bodů
- budoucí žákovská verze Zkouškomatu tak může navázat na stejné stabilní `student_id` bez předělávání tříd a historie
- témata ke zkoušení, známky, inventář a samotný průběh zkoušení zatím zůstávají v lokální vrstvě; budou migrovány v dalších fázích
- přidány migrace `006_school_structure_students.sql` a `007_school_structure_refinements.sql`

---

# ZZ-01_SUPABASE_TEACHER_APPROVAL

- potvrzovací e-mail po registraci směřuje na veřejnou GitHub Pages verzi Zkouškomatu
- Správa učitelů načítá skutečná členství školy ze Supabase
- administrátor může skutečně schválit nebo zamítnout čekající žádost
- administrátor může skutečně odebrat schváleného učitele ze školy
- zamítnutý učitel může později požádat o vstup znovu
- oprávnění učitele se ukládají do `school_memberships.permissions` a načítají se po přihlášení
- přidána migrace `005_teacher_membership_admin.sql`

# ZZ-01_SUPABASE_AUTH — skutečné účty a připojení ke škole

- nahrazeno původní simulované přihlášení skutečným Supabase Auth
- přidána registrace učitele pomocí e-mailu a hesla
- přidáno skutečné přihlášení a odhlášení uživatele
- relace uživatele zůstává uložená mezi návštěvami aplikace přes Supabase session
- po přihlášení se načítá profil uživatele z tabulky `profiles`
- aplikace rozlišuje stav bez školy, čekající žádost a schválené členství
- přidáno bezpečné vyhledávání existujících škol přes RPC `search_schools`
- žádost o vstup do školy se ukládá jako skutečné členství `teacher / pending`
- čekající učitel může stav členství zkontrolovat nebo žádost zrušit
- založení nové školy používá RPC `create_school`; zakladatel se stane schváleným adminem
- přidáno RPC `my_school_memberships`, které vrací pouze členství aktuálního uživatele
- pomocné bezpečnostní funkce byly přesunuty do neveřejného schématu `private`
- frontend používá Supabase Project URL a publishable key; žádný secret/service-role klíč není součástí aplikace
- lokální datová vrstva Zkouškomatu zůstává zachována pro další postupnou migraci tříd a ostatních dat
- Google a Microsoft OAuth zatím nejsou aktivní; následují až po ověření základního e-mailového přihlášení

---

# ZZ-01_BACKEND_FOUNDATION — příprava na účty a databázi

- přidána centrální datová vrstva `dataStore`; aplikace už nenačítá ani neukládá stav přímo přes jednotlivá volání `localStorage`
- současný offline režim zůstává beze změny a dál používá lokální úložiště
- připraven základ pro pozdější přepnutí na Supabase bez přepisování všech volání `saveState()`
- přidána první databázová migrace pro profily uživatelů, školy a členství učitelů
- připraveny role `admin` a `teacher` a stavy členství `pending`, `approved`, `rejected`
- přidána Row Level Security pravidla pro oddělení dat jednotlivých škol
- přidána databázová funkce pro bezpečné založení školy a prvního admina v jedné transakci
- další fáze: skutečné přihlášení přes Supabase Auth, následně migrace tříd, žáků, předmětů, zkoušení a inventáře

---

# ZZ-01_LOCKERS_INVENTORY_ANIMATION — kompletní systém školních skříněk

- dokončen a sjednocen systém náhodných školních skříněk před zkoušením
- mezi vestavěné nálezy nyní patří: Plesnivá svačina, Přezůvky, Propustka, Tahák, Energiťák a Kafíčko pro učitele
- Plesnivá svačina okamžitě přidá žákovi 1 trestný bod
- Přezůvky okamžitě odeberou žákovi 1 trestný bod, nejvýše do nuly
- Energiťák okamžitě přidá žákovi 1 trestný bod
- Propustka, Tahák a Kafíčko pro učitele se ukládají do inventáře konkrétního žáka
- inventář je nově oddělený podle předmětu; předmět získaný například v češtině nelze použít v matematice
- Propustku lze použít ihned po získání nebo ji ponechat v inventáři na později
- při použití Propustky se žák tomuto zkoušení vyhne, získá 1 kladný bod a učitel dostane 1 trestný bod
- Tahák je pozitivní předmět pro žáka; během zkoušení jej může žák slovně uplatnit a učitel použití potvrdí kliknutím v aplikaci
- při použití Taháku se jeden kus spotřebuje a učitel dostane 1 trestný bod
- Kafíčko pro učitele je rovněž součást inventáře žáka; při použití se jeden kus spotřebuje, učitel získá 1 kladný bod a čas zkoušení se prodlouží o 1 minutu
- v aktivním zkoušení se zobrazují dostupné položky Tahák a Kafíčko včetně aktuálního počtu kusů
- detail žáka zobrazuje inventář rozdělený podle jednotlivých předmětů
- při přejmenování předmětu se jeho inventář automaticky převede pod nový název a neztratí se
- přidána kompletní pixel-art animace skříňky: zatřesení, třífázové otevření, vyskočení předmětu, dopad a zobrazení výsledku
- přidána možnost „Přeskočit animaci“, která okamžitě zobrazí finální stav a odemkne další krok
- doplněny samostatné grafické assety pro zavřenou/otevřenou skříňku, všech 6 předmětů a jejich vizuální efekty
- doplněny arkádové zvuky pro zatřesení, otevření a vyskočení předmětu
- každý vestavěný nález má navíc vlastní krátký rozpoznatelný arkádový zvuk
- všechny zvuky skříněk respektují globální přepínač systémových zvuků
- pravděpodobnost výskytu skříňky je nastavitelná v rozsahu 0–100 %
- každý nález má vlastní nastavitelnou váhu v losování a lze jej samostatně zapnout nebo vypnout
- vypnuté položky se do výpočtu pravděpodobností nezapočítávají
- opraveno opakované losování skříňky: jeden žák nemůže v rámci stejného průchodu dostat druhý pokus ani při návratu A → B → A
- skříňková obrazovka, výsledková karta a inventář byly optimalizovány také pro úzké mobilní displeje
- zachována kompatibilita se staršími uloženými daty; starší globální počty inventáře se při načtení migrují do nové struktury
- tato verze nahrazuje starší experimentální chování skříněk popsané níže v changelogu, zejména dřívější varianty Taháku a Energiťáku

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_ENERGITAK_LOCKER — nová skříňka Energiťák

- mezi předdefinované výsledky Šatní / školní skříňky přibyl „Energiťák“
- Energiťák okamžitě zapíše žákovi `−2` body, tedy dva trestné body
- nejde o přenositelný inventární předmět jako Tahák; účinek se provede hned po vylosování
- v přehledu skříněk je účinek popsaný jako „−2 trestné body“
- Energiťák má vlastní retro symbol blesku
- starší uložené konfigurace skříněk dostanou Energiťák automaticky přes existující mechanismus `ensureBuiltInLockerItems`, aniž by se přepsalo nastavení ostatních skříněk
- Energiťák lze ve správě skříněk stejně jako ostatní předdefinované výsledky zapnout nebo vypnout
- Tahák, Kobereček, scoring, body Šéfové a ostatní funkce zůstávají zachované

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_TAHAK_LOCKER — přenositelný Tahák ze školní skříňky

- mezi předdefinované výsledky Šatní / školní skříňky přibyl „Tahák“
- Tahák je aktivní v losování skříňky stejně jako ostatní předdefinované výsledky a lze ho ve správě skříněk vypnout
- když Tahák padne, uloží se konkrétnímu žákovi do inventáře
- inventář je datově úsporný: u žáka se ukládá pouze malé celé číslo `cheatSheetCount`, nevzniká nový rostoucí historický log
- starší uložené profily žáků dostanou při načtení automaticky `cheatSheetCount = 0`
- starší uložené konfigurace skříněk automaticky dostanou novou předdefinovanou položku Tahák, aniž by se přepsalo zapnutí/vypnutí ostatních skříněk
- Taháky se mohou sčítat a zůstávají žákovi mezi zkoušeními, dokud je nepoužije
- v seznamu žáků a detailu žáka je vidět počet vlastněných Taháků
- během aktivního zkoušení se žákovi, který Tahák vlastní, zobrazí tlačítko „Tahák ×N“
- po kliknutí se časomíra dočasně pozastaví a zobrazí se potvrzení „Použít Tahák?“
- potvrzení jasně uvádí dva efekty: +1:00 k času a jednu stručnou nápovědu od učitele
- po potvrzení se jeden Tahák spotřebuje a k časomíře se přesně přičte 60 sekund
- přidání minuty funguje i po vypršení času; pokud se čas vrátí nad nulu, upozornění na vypršení se znovu aktivuje pro další konec času
- pokud bylo zkoušení před otevřením Taháku spuštěné, po potvrzení nebo zrušení pokračuje; pokud už bylo ručně pozastavené, zůstane pozastavené
- v jednom zkoušení lze použít maximálně jeden Tahák, i když jich žák vlastní více
- po použití zůstane na obrazovce připomínka „TAHÁK POUŽIT · +1:00“ a pokyn, že učitel má poskytnout jednu stručnou nápovědu
- Tahák nezasahuje do známky, trestných bodů, propustek ani ostatní logiky zkoušení
- Kobereček, scoring, body Šéfové a všechny předchozí funkce zůstávají zachované

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_KOBERECEK_SCORING — rozpad scoringu a úsporný Kobereček

- ve Scoring → Učitelé jsou body od Šéfové nově rozdělené do dvou samostatných sloupců
- „Pochvaly Šéfové +“ ukazují součet aktuálně platných kladných zásahů
- „Trestné Šéfové −“ ukazují součet aktuálně platných záporných zásahů
- stornované zásahy se do těchto dvou součtů nepočítají
- čistý příspěvek Šéfové do celkového skóre zůstává součtem kladných a záporných platných zásahů
- podium také zobrazuje pochvaly a tresty Šéfové odděleně
- ve Scoring → Učitelé přibylo tlačítko „Jít na kobereček“
- Kobereček zobrazuje osobní souhrn: Skóre ZZ-01, bonus výzev, pochvaly Šéfové, trestné body Šéfové a celkové skóre
- část Šéfová obsahuje chronologický seznam pochval, výtek a storen v aktuální sezóně včetně uloženého důvodu a autora
- stornované záznamy zůstávají na Koberečku viditelné jako auditní historie, ale nejsou započítané do aktivních pochval/trestů
- část „Body mimo Šéfovou — výzvy“ vypisuje všechny aktuálně bodované splněné výzvy, jejich bodovou hodnotu, podmínku a dosažený stav
- část „Jak vzniká Skóre ZZ-01“ transparentně ukazuje vzorec (zkoušení − propustky) / žáci × 100 a jeho vstupní hodnoty
- Kobereček nevytváří žádný nový trvale ukládaný bodový deník
- výzvy i Skóre ZZ-01 se na Koberečku dopočítávají z již existujících dat; kvůli tomuto přehledu tedy úložiště neroste s každým zobrazením ani přepočtem
- nové persistentní pole ani nová historie nebyly přidány, což je vhodné i pro budoucí serverovou databázi
- stávající potvrzování bodových změn, vysvětlivky znamének, upozornění od Šéfové a ostatní funkce zůstávají zachované

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_POINT_EXPLANATION_CONFIRM — vysvětlení účinku bodů + potvrzení

- při definování nebo úpravě pravidla se pod polem Body živě zobrazuje slovní vysvětlení účinku zadané hodnoty
- záporná hodnota zobrazuje červeně „Přiděluješ trestné body“
- kladná hodnota zobrazuje zeleně „Odebíráš trestné body“ a vysvětluje, že případný přebytek se započítá jako pochvalné body
- nulová hodnota se zobrazuje neutrálně jako „Bez bodové změny“
- před uložením nového nebo upraveného pravidla se zobrazí potvrzovací okno s názvem pravidla, hodnotou a slovním významem
- tlačítko „Zpět“ vrací uživatele do editoru se zachovanými rozepsanými hodnotami
- při běžném zaškrtávání podmínek během zahájení zkoušení se žádné potvrzení nepřidává
- stejná živá vysvětlivka je přidána do formuláře Šéfové pro ruční udělení bodů
- Šéfová před skutečným odesláním dostane potvrzení „Potvrdit výtku?“ nebo „Potvrdit pochvalu?“
- potvrzení Šéfové zobrazuje učitele, důvod, znaménko bodů a slovní účinek
- po volbě „Zpět“ se formulář Šéfové obnoví se zachovaným učitelem, důvodem i počtem bodů
- požadavek na povinný důvod u Šéfové zůstává zachován
- samotná logika znamének z předchozího patche se nemění: − je trest, + je pochvala / vyrovnání trestu

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_SIGNED_POINTS_LOGIC — sjednocení znamének bodů

- celá aplikace nově používá jednotnou logiku: záporné body (−) jsou trestné, kladné body (+) jsou pochvalné / odměnové
- výchozí trestná pravidla žáků byla převedena z kladných hodnot na záporné hodnoty
- editor pravidel nyní dovoluje hodnoty −99 až +99 a přímo vysvětluje význam znamének
- kladné a záporné hodnoty pravidel se v aplikaci zobrazují se správným znaménkem; záporné jsou červené a kladné zelené
- aktuální bodová bilance žáka je podepsaná: např. −3 je trestná bilance, +2 pochvalná bilance
- vážený los používá pouze velikost záporné části bilance; −3 znamená 3 trestné body pro váhu losu, kladná bilance trest nezvyšuje
- dlouhodobé „nasbírané“ body žáků se nově vedou ve stejné podepsané logice
- stará lokální data se při prvním načtení automaticky migrují: dosavadní kladné trestné hodnoty pravidel a žáků se převedou na záporné
- staré efekty vlastních skříněk se při migraci také obrátí; vestavěná odměna „Mínus jeden bod“ je nově „Pochvala +1“
- vlastní skříňky používají stejnou logiku: − trest, + pochvala
- u Šéfové zůstává scoring matematicky podepsaný: záporné body snižují skóre, kladné body předchozí záporné body vyrovnávají a případně tvoří bonus
- rozhraní Šéfové výslovně uvádí „− = trestné body, + = pochvalné body“
- upozornění „Pochvala od Šéfové“ / „Výtka od Šéfové“ zůstává zachováno a odpovídá znaménku
- bodové záznamy Šéfové se nemigrují, protože již před tímto patchem měly správnou logiku: + bylo kladné a − záporné
- hlavní menu, sdílené třídy, testovací účty, avatary a animace zkoušení zůstávají zachované

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_BOSS_FEEDBACK_NOTIFICATIONS — pochvala a výtka od Šéfové

- při novém ručním bodovém zásahu Šéfové se cílovému učiteli uloží jednorázové upozornění
- kladné body zobrazí zavíratelné okno „Pochvala od Šéfové“
- záporné body zobrazí zavíratelné okno „Výtka od Šéfové“
- v okně je uvedeno jméno Šéfové, povinný důvod a výrazný počet přidaných nebo odebraných bodů
- kladné body jsou vykreslené zeleně, záporné body červeně
- upozornění lze zavřít křížkem nebo tlačítkem „Zavřít“
- po zavření se zpráva označí jako přečtená a už znovu nevyskočí
- pokud čeká více zpráv od Šéfové, zobrazí se postupně po jedné
- starší historické bodové záznamy před tímto patchem žádné nové vyskakovací zprávy nevytvoří
- během právě běžícího časovaného zkoušení upozornění nevyskakuje
- tlačítko „Přidělit body“ je u Šéfové neaktivní, dokud není vybraný učitel a vyplněný důvod
- původní serverová validace důvodu zůstává zachovaná jako druhá kontrola
- ostatní scoring, testovací účty, sdílené třídy, avatary, hlavní menu i animace zkoušení zůstávají beze změny

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_MAIN_MENU_BITMAP_FONT_V1 — písmo hlavního menu podle reference

- texty v tlačítkách hlavního menu už nepoužívají systémový `Fixedsys` ani jiný náhradní font
- přidán vlastní 5×7 bitmapový renderer přímo v aplikaci, takže vzhled je stejný na každém počítači
- styl se drží reference „Moje předměty“: smíšená velikost písmen, hrubé čtvercové pixely, minimální mezery a žádné vyhlazování
- zachována česká diakritika v názvech menu (`á`, `í`, `ř`, `š`, `ě` atd.)
- odstraněna předchozí žlutá uppercase varianta hlavního menu
- změna se týká pouze názvů osmi dlaždic hlavního menu; ostatní typografie aplikace zůstává beze změny
- zachovány opravy Body učitelů a Scoringu, testovací účty, sdílené třídy, avatary i animace zkoušení

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_BOSS_POINTS_AND_SCORING_FIX — Body učitelů + Scoring

- nalezena společná příčina obou chyb po prvním přidělení bodů Šéfovou
- historie bodů používala neexistující funkci `formatDate(...)`
- oba chybné výskyty byly nahrazeny existující funkcí `fmtDate(...)`, kterou aplikace používá i v ostatních přehledech
- po prvním bodovém zásahu lze znovu otevřít „Body učitelů“
- tlačítko „Scoring / Přehledy“ z hlavního menu po bodovém zásahu opět vykreslí Scoring
- zachována předchozí oprava bezpečného opakovaného otevření modálu Body učitelů
- testovací účty, sdílené třídy, avatary a animace zkoušení zůstávají beze změny

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_BOSS_POINTS_REOPEN_FIX — opakované otevírání Body učitelů

- opraveno opakované otevírání okna „Body učitelů“ u Šéfové
- po tlačítku „Hotovo“ se aktuální obrazovka znovu vykreslí, takže tlačítko „Body učitelů“ má vždy čerstvou obsluhu
- po přidělení bodů se obnovení modálního okna provádí až v dalším event loopu, ne uvnitř právě běžícího click handleru
- stejný bezpečný způsob obnovení je použit i po stornu nebo zrušení storna
- bodové záznamy, historie, limity a role Šéfové zůstávají beze změny
- testovací účty, sdílené třídy, avatary i animace zkoušení zůstávají zachované

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_TEST_USERS_A1 — testovací víceuživatelský režim

- přidány dva lokální testovací účty: „Testovací učitel“ a „Testovací Šéfová“
- v Nastavení je nová karta „Testovací režim“ pro okamžité přepnutí mezi administrátorem, běžným učitelem a Šéfovou
- přepnutí používá stejná lokální školní data, takže lze bez druhého účtu otestovat sdílené třídy
- Testovací učitel začíná bez přiřazených tříd a může si existující školní třídu přidat přes „Třídy školy“
- Testovací Šéfová má běžná práva učitele a při aktivním přepnutí skutečnou roli Šéfová, včetně nástroje „Body učitelů“
- původní Šéfová školy se při přepnutí na Testovací Šéfovou dočasně uloží a po přepnutí zpět automaticky obnoví
- horní lišta nyní u aktivní Šéfové správně zobrazuje roli „šéfová“
- testovací účty se automaticky doplní i do již existujících lokálních uložených dat
- sdílené třídy, avatary a animace zkoušení zůstávají zachované
- testovací režim je určen pouze pro lokální prototyp; nenahrazuje budoucí skutečné přihlášení více uživatelů přes databázi

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_SCHOOL_CLASSES_A1 — sdílené třídy školy

- třída je nově školní objekt: název, školní rok a seznam žáků jsou společné pro učitele stejné školy
- každá třída eviduje, kteří učitelé ji používají (`teacherIds`) a kdo ji založil (`createdByTeacherId`)
- každý učitel má u stejné třídy vlastní přiřazené předměty (`teacherSubjects`)
- témata předmětů jsou navázaná na konkrétního učitele (`questionSets.teacherId`)
- obrazovka „Moje třídy“ ukazuje jen třídy používané aktuálním učitelem
- přidáno tlačítko „Třídy školy“ s přehledem společných tříd a volbou „Přidat k mým třídám“
- přidání existující třídy nekopíruje žáky ani třídu; učitel používá stejnou školní třídu
- zkoušení, známkování, scoring „moje třídy“ a nabídka předmětů respektují pouze třídy a předměty aktuálního učitele
- úprava názvu třídy, školního roku a žáků je společná pro školu; úprava předmětů zůstává osobní pro učitele
- stará uložená data se při načtení automaticky převedou do nového modelu
- avatarový patch A1 i animace zkoušení zůstávají zachované
- současná offline HTML verze stále ukládá data lokálně; skutečné sdílení mezi různými zařízeními bude po napojení na společný server/databázi

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_AVATAR_PACK_A1 — 20 retro avatarů učitelů

- přidáno 20 nových obrázkových avatarů učitelů: 10 žen a 10 mužů
- avatary mají záměrně jednoduchý starší 8bitový vzhled a nízké logické rozlišení
- nové assety jsou uloženy v `assets/avatars/`
- výběr avataru v Nastavení je nově schovaný v otevíracím panelu „Vybrat avatar“
- uvnitř jsou oddělené skupiny „Ženy“ a „Muži“
- avatar se po výběru dál používá ve stejných místech aplikace jako dříve
- původní `px:*` avatary zůstaly interně zachované pouze kvůli kompatibilitě se staršími uloženými profily
- vlastní nahrání obrázku zůstává zachováno
- animace zkoušení a ostatní logika aplikace zůstaly beze změny

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_EXAM_SCENE_F2 — integrace do index(5).html

- Základ: index(5).html a CHANGELOG(5).md dodané uživatelem v tomto chatu.
- Zachován slogan v hlavičce, písmo hlavního menu, filtrování předmětů podle třídy a Trofeje.
- Přidaných 16 schválených scén zkoušení; přepínání podle zbývajícího času.
- Pauza drží poslední scénu; přednačtení a zachování obrazu při chybě dalšího obrázku.
- Countdown, hudba, hodnocení, data a ostatní logika beze změn.
- Velká časomíra zachována, malé horní překryvy a třesení učebny odstraněny.
- Přesčas je pouze vizuální scénka; sám neukončuje zkoušení ani nezapisuje známku.

Ověření: syntaxe, přechody scén, pauza, nový pokus, chyba obrázku, integrita PNG,
a přesná shoda celého kódu mimo vymezenou změnu s index(5).html.
Přímý běh v prohlížeči zde nebylo možné ověřit. Jde o klíčové snímky, nikoli plynulou
sprite animaci; drobné rozdíly v kresbě postav a rekvizit mezi snímky zůstávají.

--- Původní changelog zachovaný v plném rozsahu ---

# ZZ-01_HEADER_SLOGAN_UPDATE

- v horní hlavičce nahrazen text `ZZ-01` sloganem „Proč zkoušet jednoduše, když to lze složitě.“
- odstraněn duplicitní slogan „Proč zkoušet jednoduše, když to lze složitě?“ pod obrázkem Hlavní menu
- slogan na úvodní/loading obrazovce zůstává zachován
- ostatní funkce a rozložení aplikace zůstávají beze změny

## PATCH — písmo hlavního menu

- upraveny pouze textové popisky dlaždic hlavního menu
- nahrazen velmi tučný vzhled (`font-weight: 900`) jemnějším `font-weight: 600`
- nové bezpatkové arkádové písmo: Bahnschrift / Trebuchet MS / Segoe UI / Arial
- barva běžných položek změněna na tlumenou slunečnicově žlutou
- odstraněn výrazný světlý dojem; doplněna pouze jemná tmavá kontura pro čitelnost
- hlavní oranžová akce používá mírně tmavší odstín stejného barevného směru
- rozměry, ikony, rozmístění a funkce hlavního menu zůstávají beze změny
- texty v dlaždicích hlavního menu nově zobrazeny VELKÝMI PÍSMENY
- typografie hlavního menu dále upravena do hranatějšího bitmapového arcade stylu (Fixedsys/Terminal), s mírně vyšší vahou a hrubší pixelovou kresbou bez měkkého světelného efektu

## PATCH — filtrování předmětů podle třídy

- v obrazovce Zahájení zkoušky se po výběru třídy zobrazují pouze předměty přiřazené této konkrétní třídě
- předměty z ostatních tříd se už do nabídky nemíchají
- při změně třídy se dříve vybraný předmět nadále správně vynuluje
- ostatní průchod zkoušením zůstává beze změny

## PATCH — sjednocení terminologie na Trofeje

- v celé uživatelské části aplikace se nepoužívá označení Achievementy / achievement
- ve scoringu je sekce přejmenována z „Achievementy“ na „Trofeje“
- texty „Tajný achievement“ a „Skrytý achievement“ jsou změněny na „Tajná trofej“ a „Skrytá trofej“
- popis rarity nově používá formulaci „Nejvzácnější veřejné trofeje“
- interní technické názvy funkcí, CSS tříd a datových klíčů zůstávají beze změny kvůli kompatibilitě
