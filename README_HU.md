# BS NPC Dialogue – FREE

**BlackSector Development · 1.0.3 · szerkeszthető FiveM resource**

Helyi, Lua-alapú, szabály- és pontozásvezérelt NPC-beszélgetés. A helyi, szerkeszthető tudásbázisból választ válaszokat. Nem igényel adatbázist, CDN-t, hangfájlt vagy licencellenőrzést. A Discord webhook naplózás külön, alapból kikapcsolt lehetőség. Nem szükséges ox_lib a resource saját működéséhez (a választott target saját függőségei természetesen szükségesek).


**[English guide](README.md) · [Magyar útmutató](README_HU.md) · [Test report](TEST_REPORT.md) · [Changelog](CHANGELOG.md)**

## Tartalomjegyzék

- [Telepítés](#telepítés)
- [Konfigurációs fájlok](#konfigurációs-fájlok)
- [Teszt és kiadási státusz](#teszt-és-kiadási-státusz)
- [1.0.2 – NPC megjelenés és gesztusok](#102--npc-megjelenés-és-gesztusok)
- [Teljes általános beállítási referencia](#teljes-általános-beállítási-referencia)
- [Fejlesztői fájltérkép](#fejlesztői-fájltérkép)
- [Gyakorlati beüzemelési sorrend](#gyakorlati-beüzemelési-sorrend)
- [NPC-beállítások részletesen (`config/npcs.lua`)](#npc-beállítások-részletesen-confignpcslua)
- [Karakterek, ruhák és portrék (`config/appearance.lua`)](#karakterek-ruhák-és-portrék-configappearancelua)
- [Külön konfigurációk: pontos értékek](#külön-konfigurációk-pontos-értékek)
- [Helyszínek, kérdések és szerveradatok: teljes példa](#helyszínek-kérdések-és-szerveradatok-teljes-példa)
- [Egyedi integrációk és ellenőrzés](#egyedi-integrációk-és-ellenőrzés)
- [Hibakeresés – gyakori problémák](#hibakeresés--gyakori-problémák)

- [Kérdéskategóriák](#kérdéskategóriák)

## Telepítés

1. A ZIP-ben lévő `blacksector_npcdialogue` mappát másold a `resources/[blacksector]/` mappába. A resource nevét tartsd meg.
2. A szerveren legyen OneSync engedélyezve. A távolságot, pozíciót és routing bucketet a szerver ellenőrzi.
3. ESX vagy QBCore esetén a framework, majd a target és a target saját függőségei induljanak előbb. Standalone módban elég a működő target és OneSync.
4. A `config/config.lua` fájlban állítsd be a frameworköt, targetet és nyelvet. Alapértelmezés: automatikus felismerés, angol felület. Magyarhoz `language='hu'`.
5. A `config/npcs.lua` és `config/locations.lua` fájlban ellenőrizd a **példa** koordinátákat, modelleket és MLO-kat. A nem ellenőrzött szolgáltatási példák és az utcai informátor alapból le vannak tiltva. A city_guide alapból be van kapcsolva.
6. A `config/serverinfo.lua` fájlban add meg a szerver tényleges árait, szabályait, linkjeit, munkáit. A hiányzó értékek nem generálnak hamis adatot; bizonyos témákhoz általános, szerverfüggő állítás nélküli tanács áll rendelkezésre.
7. Indítsd el a resource-ot. Nézz targettel a megfelelő NPC-re, majd válaszd a Beszélgetés lehetőséget. Nincs normál megnyitó parancs, E gomb vagy 3D szöveg.

ESX példa (`server.cfg`, a target saját függőségei szerint):

```cfg
ensure es_extended
# Ha az ox_target verziód megköveteli:
ensure ox_lib
ensure ox_target
ensure blacksector_npcdialogue
```

QBCore példa:

```cfg
ensure qb-core
ensure qb-target
ensure blacksector_npcdialogue
```

Standalone: indítsd a választott targetet és a függőségeit, majd a resource-ot. `framework='standalone'` beállítással framework-adat nem áll rendelkezésre, kivéve saját adapter esetén. Auto módban ESX elsőbbséget élvez QBCore-ral szemben, ox_target elsőbbséget élvez qb-targettel szemben. Manuális értékek: `framework='esx'|'qb'|'standalone'|'auto'`, `target='ox_target'|'qb-target'|'auto'`.

## Konfigurációs fájlok

| Fájl | Funkció |
|---|---|
| `config/config.lua` | Általános működés, nyelvek, korlátok, pontküszöbök, debug |
| `config/npcs.lua` | NPC-k, vector4, modellek, személyiségek, jogosultságok |
| `config/appearance.lua` | NPC arc, haj, ruházat, kiegészítők és presetek |
| `config/locations.lua` | Szerveroldali helyszínek és kategóriák |
| `config/serverinfo.lua` | Árak, információk, általános tájékoztatás |
| `config/integrations.lua` | Duty, item, idő, restart és saját adatszolgáltatók |
| `config/conditions.lua` | Egyedi szerveroldali feltételek |
| `config/actions.lua` | Művelet-engedélylista és egyedi callbackek |
| `config/theme.lua` | NUI színei és saroklekerekítés |
| `config/notify.lua` | ESX / QB / natív / saját notify |
| `config/animations.lua` | NPC gesztusok és animációs beállítások |
| `config/camera.lua` | Opcionális kamera, alapból kikapcsolva |
| `config/logging.lua` | Alapból kikapcsolt naplózás |
| `locales/` | Felület, target és notify szövegek |
| `questions/` | 250 közös ID-jú téma mindkét nyelven, 5–10 változat és 3 válasz/téma |
| `dictionary/` | Szleng, szinonimák, stop szavak és kérdéskezdő szavak |

A konfigurációk módosítása után indítsd újra a resource-ot (`restart blacksector_npcdialogue`). A szerveroldali fájlokat ne add hozzá a `shared_scripts`, `client_scripts` vagy `files` listákhoz.

### Nyelvek és NUI

```lua
BS.Config.language = 'hu' -- felület, target, notify
BS.Config.responseLanguage = 'hu' -- opcionális külön válasznyelv
BS.Config.acceptedLanguages = {'hu','en'} -- elfogadott kérdésnyelvek
```

NPC-nként ugyanezek a `language`, `responseLanguage`, `acceptedLanguages` mezők felülírhatók. A kérdés lehet angol, miközben az NPC magyarul válaszol. A magyar/angol szótárak külön vannak. További nyelvnél készíts `locales/xx.lua`, `dictionary/xx.lua`, `questions/xx.lua` fájlokat a meglévő séma alapján, add hozzá őket a manifest megfelelő részéhez és az elfogadott nyelvekhez. A normalizáló az angol ASCII és magyar ékezetes ábécét támogatja közvetlenül; más írásrendszerekhez vagy további ékezetekhez normalizációs kiegészítés és tesztelés kell. A hiányzó fordítás az elérhető nyelvi bejegyzésre eshet vissza.

### Új NPC

A `BS.NPCs` tömbbe illeszd be:

```lua
{
 id='my_guide',
 name={hu='Városi ügyintéző',en='City officer'},
 model='mp_m_freemode_01',
 appearance=BS.AppearancePresets.city,
 zOffset=-1.0,
 coords=vector4(-268.62,-956.12,31.22,205.0),
 categories={'jobs','general','chat'},
 suggestions={'job_list','best_paying_job'},
 personality='formal', -- friendly, casual, formal
 language='hu', responseLanguage='hu', acceptedLanguages={'hu','en'},
 portrait='headshot', -- vagy saját local.png, local.webp
 interactionDistance=2.0, closeDistance=5.0, streamDistance=80.0,
 frozen=true, invincible=true, blockEvents=true,
 bucket=0, enabled=true, animations=true, camera=false,
 theme={accent='#e13d4c'},
 greetings={hu={'Üdvözlöm! Miben segíthetek?'},en={'Welcome. How can I help?'}},
}
```

Opcionális mezők: `topics`, `excludeTopics`, `locations`, `locationCategories`, `actions`, `conditions`, `goodbyes`, `unknown`, `blip`, `hours`. A `categories={'*'}` minden engedélyezett nyilvános kategóriát megenged; a titkos kérdéshez továbbra is pontos jelszó szükséges. NPC-k kliensoldali, nem networkelt pedek; a szerver a konfigurált pontot ellenőrzi. Ez elkerüli a több játékos animációinak ütközését. Ha mozoghat az NPC, a szerver akkor is az eredeti pontot használja, ezért a helyhez kötött NPC-ket célszerű rögzíteni. A 250 NPC-s alapértelmezett korlát szerkeszthető.

### Új helyszín

```lua
BS.Locations[#BS.Locations+1]={
 id='custom_store',category='food',
 name={hu='Saját üzlet',en='Custom store'},
 description={hu='Étel és ital',en='Food and drinks'},
 coords=vector4(25.7,-1347.3,29.5,0.0),
 gps=true,distance=true,enabled=true,
 -- image='shop.webp', conditions={job='police'}
}
```

A GPS X/Y, a légvonalbeli távolság X/Y/Z, a ped mind a négy koordinátát használja. A `maxLocations` alapból öt kártyára korlátozza a listát. A `locations` azonosítók, `locationCategories` kategóriák szerint szűr NPC-nként. A `gps=false` csak az útvonaljelölést tiltja. A helyszínkártyákat és dinamikus adatok kártyáit nem küldi a szerver jogosulatlan játékosnak.

### Új kérdéstéma

Mindkét nyelvi fájlban ugyanazt az ID-t használd. Példa a magyar adatfájlhoz:

```lua
BS.Questions.hu[#BS.Questions.hu+1]={
 id='custom_store_topic',category='shops',question='Hol van a saját üzlet?',
 phrases={'Hol van a saját üzlet?','Hol találom a saját üzletet?',
 'Saját üzlet helye','Merre van a saját üzlet?','Mutasd a saját üzletet!'},
 keywords={'saját','üzlet','helye'},
 required={{'saját'},{'üzlet'}}, -- minden csoportból legalább egy szó
 excluded={'bank'},priority=0,
 answers={'Itt találod: {location}.','Ezt keresd: {location}.','A térképen itt van: {location}.'},
 kind='loc',value='custom_store',related={'food_price'},enabled=true,
}
```

Típusok: `text` (közvetlen szöveg), `data` (központi szerveradat), `provider` (dinamikus adat), `loc` (helyszín ID vagy kategória), `special` (beépített társalgás/GPS). A `text` típus `answers` mezőjében a `{npc}`, `{player}` és a központi adatkulcsok behelyettesíthetők. A `data` és `provider` a `{value}`, a `loc` a `{location}` helyőrzőt tölti. Nem létező érték esetén a felület nem ír ki nyers helyőrzőt. Az `image`, `description`, `related`, `costTopic`, `conditions`, `actions` opcionális. A `phrases` konkrét kérdésváltozatokat, a `keywords` kulcsszavakat tartalmaz. Új témánál az admin panelen több természetes, korábban nem felsorolt megfogalmazást is tesztelj.

### Központi és dinamikus adatok

```lua
BS.ServerInfo.server_name='BlackSector RP'
BS.ServerInfo.best_job={hu='Kamionos',en='Truck driver'}
BS.ServerInfo.driving_price='$2,500' -- kizárólag példa, a saját áradat írd ide
BS.ServerInfo.job_list={hu='Kamionos, futár',en='Trucker, courier'}
BS.ServerInfo.discord='https://discord.gg/YOUR_INVITE' -- cseréld a saját linkedre
```

A `serverinfo.lua` végén minden használható központi adatkulcs listája szerepel. Az ESX/QB adapter a karakteradatokat, munkát és elérhető egyenleget olvassa. A rendőr/EMS/szerelő szolgálati számláló csak ismert duty-állapotból számol, nem következtet a munkanévből. Egyedi frakciónevek a `server/dynamic.lua` jobs táblájában adhatók meg. Az egyedi duty-integrációt a `config/integrations.lua` fájlban add meg:

```lua
BS.Integrations.duty = function(source, player)
 -- Itt hívd a saját szerveroldali duty-rendszered ellenőrzött exportját.
 -- return true / false / nil (nem elérhető)
 return nil
end
BS.Integrations.providers.weather = function(source, lang)
 -- Saját szerveroldali időjárás-adatforrásból térj vissza.
 return nil
end
```

Az adapterek szerveroldaliak és megbízható kódot várnak. Ne használj bennük kliens által állított jogosultságot; ne blokkolj hosszú időre, és ne várakoztass (yield) privilegizált művelet közben. A GTA-időhöz külön hiteles `gameTime()` adapter szükséges; hiányában az ilyen nyitvatartás nem nyit meg. A valós idő az operációs rendszer `os.date('*t')` szerinti szerveridőzónáját használja. Az egyenlegek csak a kérdező saját karakterére vonatkoznak.

### Feltételek és titkos információk

```lua
conditions={job={'police','sheriff'},grade=2,duty=true,ace='my.permission'}
conditions={item={name='id_card',count=1}}
conditions={custom='my_check'}
```

A feltételek ÉS-kapcsolatban állnak; job-listán belül VAGY. `BS.CustomConditions.my_check=function(source,player,context) return false end` – a saját ellenőrzést írd meg. Titkos témánál `secret=true`, `password='egy pontos, egyedi RP jelszó'`, `conditions={...}`. Mindkét nyelvi bejegyzést jelöld titkosnak, és a titkos helyszínt is `secret=true`-val. Titkos jelszó nem kerül normál keresési indexbe vagy ajánlott kérdésbe. A jelszó kis-/nagybetű-érzékeny, nem fut le elgépelés-korrekció. Az ismeretlen és elutasított titkos próbálkozások korlátozottak. A pontosan engedélyezett helyszín a sessionben jelölhető; a GPS már átadott kliensadatát nem lehet garantáltan elrejteni. Ne támaszkodj a GPS-re játékszerveroldali hozzáférés-védelemként. Titkos adatok soha ne kerüljenek shared fájlba.

### Műveletek

A beépített műveletek: `gps`, `clearGPS`, `close`, `notify`, `info`. Egyedi művelet csak előre regisztrált, szerveroldali függvény lehet:

```lua
BS.Actions.my_action={
 conditions={job='police'},
 run=function(source, context)
  -- Itt futtatható a saját ellenőrzött integráció.
  -- context.npc, context.topic, context.data: konfigurációból származnak.
  return true
 end
}
-- A témában:
-- actions={{id='my_action',label={hu='Ügyintézés',en='Service'},data='fixed_service'}}
```

A gomb csak sessionhöz kötött azonosítót küld; az NPC, a téma, az aktuális jogosultság és a művelet engedélye újra ellenőrződik. A műveletazonosító egyszer használható, a legutóbbi 32 tárolódik alapból. A többkérdéses üzenet nem indít automatikus GPS-t; több helyszín után válassz konkrét kártyát. Egyéni callback csak ellenőrzött szerveroldali kód lehet.

### Exportok

Szerveroldal (`exports['blacksector_npcdialogue']:...`):

| Export | Aláírás | Visszatérés |
|---|---|---|
| OpenDialogue | `(source, npcId)` | boolean, távolság és feltétel érvényesítésével |
| CloseDialogue | `(source)` | boolean |
| IsDialogueOpen | `(source)` | boolean |
| RegisterNPC | `(npcTable)` | boolean |
| RemoveNPC | `(npcId)` | boolean, csak a regisztráló resource saját dinamikus NPC-je |
| RegisterQuestion | `(lang, topicTable)` | boolean |
| RegisterLocation | `(locationTable)` | boolean |
| RegisterAction | `(id, {run=function, conditions=...})` | boolean |
| RegisterCondition | `(id, callback)` | boolean |
| RegisterDataProvider | `(id, callback)` | boolean |

Kliensoldal: `OpenDialogue(npcId)`, `CloseDialogue()`, `IsDialogueOpen()`, boolean eredménnyel. A kliens OpenDialogue csak kérést indít; a szerver jóváhagyása után nyílik meg a panel. A dinamikusan regisztrált adatok nem perzisztensek, a regisztráló resource leállásakor törlődnek. Regisztrálj a BS resource elindulása után. A `RegisterQuestion` nyelvenkénti stabil ID-t vár, a fájlbejegyzésekhez hasonló sémával.

### Admin diagnosztika

`config/config.lua`: `debug=true`. `server.cfg` példa:

```cfg
add_ace group.admin blacksector.npcdialogue.debug allow
```

Parancs: `/bsnpcdebug`. NPC, nyelv és kérdés kiválasztása; normalizált tokenek, találati ID, pontok, alternatívák, döntés és feldolgozási idő. A teszt nem futtat valós GPS-t vagy egyedi akciót. Az adatforrás és feltétel callbackeknek tiszta, mellékhatásmentes lekérdezéseknek kell lenniük. Titkos témák nem szerepelnek a normál találatokban. A debug panel eltér a játékosfelülettől, ott szándékosan jelennek meg technikai adatok. Alapból ki van kapcsolva.

### Notify, képek, naplózás

`BS.NotifyConfig.mode`: `auto`, `esx`, `qb`, `native`, `custom`. Saját notify esetén a `Custom(message,kind)` függvényt kell kitölteni, siker esetén `true` visszatéréssel. A `html/assets/images/` mappába tehető saját PNG, JPG, WebP vagy SVG, egyszerű fájlnévvel. A headshot opció natív GTA-portrét kér; sikertelenségnél a helyi ikon marad. A NUI nem tölt le külső képeket, könyvtárat vagy fontot. A `html/style.css` és `theme.lua` teljesen szerkeszthető.

A naplózás alapból ki; nyers szabad szöveg alapból nem kerül logba. A fájlnapló korlátozott méretű és futás közben időkorlátos; új resource induláskor új napló indul. Discord webhook opt-in, csak hivatalos Discord webhook URL; globálisan legfeljebb 1 bejegyzés/5 másodperc. Ha nyers szöveget engedélyezel, a szűrés nem garantálja minden személyes adat eltávolítását. Titkos témák jelenlétében a nyers kérdésszöveg naplózása letiltott. A már külső rendszerbe továbbított log megőrzését ott kell beállítani. Ne oszd meg a webhook URL-t.

## Teszt és kiadási státusz

A csomag önálló fejlesztési implementáció, **nem éles FiveM szerveren minősített kiadás**. Az automatizált teszt eredményei a `TEST_REPORT.md` fájlban szerepelnek. A működési korlátok és a Tebex előtti feladatok ott, illetve a `docs/RELEASE_CHECKLIST.md` fájlban szerepelnek. A valós ESX/QBCore/target kompatibilitás, natív ped, animáció, kamera, headshot, OneSync és resmon ellenőrzése külön szükséges. A licenc a tulajdonos döntése; a `LICENSE` szándékosan nem állítja, hogy a kiadás már engedélyezett volna.

## 1.0.2 – NPC megjelenés és gesztusok

- A hat minta-NPC játékoskarakter-alapú `mp_m_freemode_01` / `mp_f_freemode_01` modelleket használ. A `config/appearance.lua` hat külön arc-, haj-, ruha- és színpresetet tartalmaz. Ezek nem külön streamelt addon pedek; a szerver meglévő addon modelljének neve is megadható a `model` mezőben. A freemode ruhaindexek saját ruhacsomagtól és játékváltozattól függhetnek; az érvénytelen drawable értékeket kihagyjuk. A kész öltözetet játékban ellenőrizd.
- `config/npcs.lua`: a vector4 változatlan; `zOffset=-1.0` a ped spawn magasságkorrekciója. Ha a saját MLO-dban még lebeg vagy besüllyed, finomhangold (pl. `-0.8`, `-1.1`, illetve már lábmagasságú koordinátánál `0.0`). Nincs automatikus talajra ugrás, így nem választ másik emeletet.
- A jegyzettáblás scenario ki van véve, a válaszok nem törlik a ped feladatait és nem indítják újra a scenariót. A `config/animations.lua` `allowScenario=false` beállítása a régi egyedi scenariókat is kikapcsolja; ha kifejezetten engedélyezed, az ilyen NPC-k nem kapnak beszélgetési gesztusokat. A régi verzióban már leejtett tárgyakat a script nem törli automatikusan, mert azok más resource-hoz is tartozhatnak.
- Az aktuális ped natív headshot portréja az alapértelmezett; hiba esetén helyi ikon jelenik meg. A normál panel ESC-vel zárható, X és márkafelirat nélkül.
- Frissítés: a régi configot mentsd, a teljes resource-ot cseréld, az egyedi koordinátákat/nyelvet és többi beállítást másold át az új configba. A régi `npcs.lua` és `animations.lua` teljes visszamásolása nem ajánlott.


## Teljes általános beállítási referencia

A következő mezők a `config/config.lua` fájl `BS.Config` táblájában találhatók. A mértékegységeket tartsd meg; a `true` bekapcsolt, a `false` kikapcsolt állapot, a `nil` hiányzó érték. A módosítás után restart szükséges.

| Beállítás | Alapérték | Jelentés |
|---|---|---|
| `framework` | `auto` | Keretrendszer: auto, esx, qb, standalone. |
| `target` | `auto` | Interakciós rendszer: auto, ox_target, qb-target. |
| `language` | `en` | Felület, target és értesítések nyelve. |
| `responseLanguage` | `nil` | Válasznyelv; nil esetén az NPC vagy a felület nyelve. |
| `acceptedLanguages` | `{'hu','en'}` | A felismerő által keresett kérdésnyelvek. |
| `interactionDistance` | `2.0` | Megnyitási távolság méterben. |
| `closeDistance` | `5.0` | E távolság felett bezár a beszélgetés, méterben. |
| `streamDistance` | `80.0` | NPC betöltési sugara méterben. |
| `streamHysteresis` | `12.0` | Plusz sugár eltávolítás előtt; csökkenti az újratöltést. |
| `maxChars` | `250` | Kérdésenkénti UTF-8 karakterkorlát. |
| `maxBytes` | `1000` | Bemeneti bájtkorlát, legfeljebb 4000. |
| `cooldownMs` | `1500` | Kérdések közötti várakozás ezredmásodpercben. |
| `actionCooldownMs` | `400` | Műveletek közti várakozás ezredmásodpercben. |
| `sessionSeconds` | `300` | Beszélgetés lejárata másodpercben; érvényes kérés frissíti. |
| `maxTopics` | `5` | A memóriában tartott utolsó témák száma. |
| `maxMessages` | `50` | Megjelenített csevegőüzenetek felső korlátja. |
| `maxQuestions` | `3` | Üzenetenkénti kérdések száma, 1–3. |
| `maxCandidates` | `80` | Keresési jelöltek korlátja, legfeljebb 250. |
| `maxTokens` | `50` | Szóelemkorlát, legfeljebb 100. |
| `thresholds.high` | `85` | Fenntartott magas küszöb (validált; a jelenlegi motor az answer/clarify/margin mezőket használja). |
| `thresholds.answer` | `65` | Normál válasz minimum pontszáma. |
| `thresholds.clarify` | `45` | Pontosító kérdés minimum pontszáma. |
| `thresholds.margin` | `10` | Elvárt pontkülönbség a legjobb jelöltek között. |
| `typo` | `true` | Korlátozott elgépelés-felismerés. |
| `randomAnswers` | `true` | Válaszvariációk véletlenszerű választása. |
| `memory` | `true` | Beszélgetési témamemória. |
| `dynamic` | `true` | Dinamikus adatforrások engedélyezése. |
| `animations` | `true` | NPC-gesztusok globális engedélyezése. |
| `camera` | `false` | NPC-k alapértelmezett kamerabeállítása. |
| `hours` | `false` | NPC nyitvatartás bekapcsolása. |
| `suggestions` | `true` | Ajánlott kérdések megjelenítése. |
| `autoGPS` | `false` | Egyetlen jogosult helyszín automatikus GPS-jelölése. |
| `distance` | `true` | Légvonalbeli távolság a helyszínkártyákon. |
| `debug` | `false` | ACE-védett diagnosztikai parancs. |
| `debugAce` | `blacksector.npcdialogue.debug` | Diagnosztikai ACE jogosultság. |
| `maxLocations` | `5` | Helyszínlista kártyáinak maximuma. |
| `typingMin` | `500` | Minimális megjelenítési várakozás, ms. |
| `typingMax` | `1500` | Maximális megjelenítési várakozás, ms. |
| `maxNPCs` | `250` | NPC konfigurációs/regisztrációs korlát. |
| `maxTopicsTotal` | `2000` | Témák korlátja nyelvenként. |
| `maxLocationsTotal` | `2000` | Összes regisztrált helyszín korlátja. |
| `maxActions` | `32` | Megőrzött műveletazonosítók száma. |
| `maxSecretAttempts` | `5` | Sikertelen titkos próbálkozások kerete időablakonként. |
| `secretWindow` | `60` | Titkos próbálkozások időablaka másodpercben. |
| `closeOnInsults` | `false` | Sértéseknél beszélgetéslezárás. |
| `insultLimit` | `3` | Sértések száma lezárásig, ha engedélyezett. |
| `insults` | `hu/en lists` | Nyelvenkénti szavak a sértésszűrőhöz. |

## Fejlesztői fájltérkép

Átlagos konfiguráláshoz nem kell módosítani a `client/` vagy `server/` mappát. Az alábbi lista megmutatja, hol található az egyes funkciók implementációja. A `config/` beállításokat, a `questions/` tudásbázist, a `dictionary/` nyelvi szabályokat és a `locales/` feliratokat szerkeszd először.

| Fájl | Feladat |
|---|---|
| `fxmanifest.lua` | Resource metaadat, OneSync, betöltési sorrend és kliens assetlista. |
| `client/main.lua` | Indulás, zárt NUI és leállítási takarítás. |
| `client/framework.lua` | Framework felismerése és értesítések küldése. |
| `client/target.lua` | Target interakciók regisztrálása és törlése. |
| `client/npcs.lua` | Helyi ped létrehozás, streamelés, blip, eltávolítás. |
| `client/appearance.lua` | Freemode arc, haj, ruhák és kiegészítők alkalmazása. |
| `client/dialogue.lua` | Session, NUI callback, bezárás és időkorlátok. |
| `client/gps.lua` | GPS-jelölés létrehozása, törlése, értesítés. |
| `client/camera.lua` | Opcionális kamera és ütközésvizsgálat. |
| `client/animations.lua` | Tárgymentes reakciók és takarítás. |
| `client/portraits.lua` | Natív portré készítése és felszabadítása. |
| `client/debug.lua` | Admin NUI kliensoldali hídja. |
| `client/exports.lua` | Kliensoldali integrációs belépési pontok. |
| `server/main.lua` | Sessionvezérlés, válaszadás, engedélyezett műveletek és eventek. |
| `server/framework.lua` | Hiteles karakter-, job-, duty- és itemadapterek. |
| `server/normalizer.lua` | UTF-8 normalizálás, szinonimák, elgépelés és kérdésbontás. |
| `server/matcher.lua` | Index, jelöltek pontozása és döntés. |
| `server/memory.lua` | Témamemória és válaszvariációk. |
| `server/conditions.lua` | Job, grade, duty, ACE, item, egyedi feltételek és nyitvatartás. |
| `server/dynamic.lua` | Szerveradat-formázás, dinamikus adatok, frakció jobnevek. |
| `server/locations.lua` | Jogosultságszűrt legközelebbi helyszínek és távolságsorrend. |
| `server/security.lua` | Távolság, bucket, session, rate limit és titkos próbálkozások. |
| `server/validator.lua` | Konfigurációellenőrzés és duplikált ID-k. |
| `server/logger.lua` | Opcionális ismeretlenkérdés-napló és megőrzés. |
| `server/debug.lua` | ACE-védett kérdésdiagnosztika. |
| `server/exports.lua` | Regisztrációs exportok és tulajdonosi takarítás. |
| `html/index.html` | Beszélgető- és adminpanel HTML-szerkezete. |
| `html/style.css` | Elrendezés, tipográfia, színek, átlátszó zárt állapot. |
| `html/app.js` | UI megjelenítés, callbackek és sessionszűrés. |
| `locales/hu.lua, locales/en.lua` | Target-, UI-, hiba- és notify-szövegek. |
| `questions/hu.lua, questions/en.lua` | Témadefiníciók, válaszok, ismeretlen kérdésre adott válaszlisták. |
| `dictionary/hu.lua, dictionary/en.lua` | Szinonimák, töltelékszavak, tagadás, kérdéskezdők és kötőszók. |

## Gyakorlati beüzemelési sorrend

1. Készíts mentést a régi mappáról, ne legyen két példány egyszerre elindítva. Frissítésnél az új resource-ot másold be, majd a saját beállításokat hasonlítsd össze. A 1.0.3-as verzió a 1.0.2 működési beállításait változatlanul hagyja.
2. A `server.cfg`-ben ellenőrizd a framework és target indítási sorrendjét. OneSync szükséges. A szerverkonzolban futtasd a `refresh`, majd `ensure blacksector_npcdialogue` parancsot.
3. Magyar ESX szerverhez a `BS.Config` táblában a `framework='esx', target='ox_target', language='hu', responseLanguage='hu'` beállításokat válaszd. Az elfogadott nyelvekhez hagyd meg a `{'hu','en'}` listát, vagy csak `{'hu'}`-t adj meg.
4. A városi informátorhoz menj, nézz rá targettel, kérdezz rá a legközelebbi boltra, majd válaszd a GPS-gombot. ESC-vel zárj. Ellenőrizd a ped magasságát és ruháját.
5. Módosítsd a központi adatokat és az üzletek koordinátáit; add meg a saját szervered tényleges szabályait. Csak az ellenőrzött szolgáltatási helyeket engedélyezd.
6. Új NPC vagy téma után indíts újra, ellenőrizd a konzolt, majd tesztelj játékosként és admin diagnosztikával is.

### Alap NPC-k és helyük

| ID | Koordináta (X, Y, Z, heading) | Preset | Állapot |
|---|---|---|---|
| `city_guide` | -268.62, -956.12, 31.22, 205.0 | city | aktív |
| `police_guide` | 441.18, -981.91, 30.69, 90.0 | police | aktív |
| `hospital_guide` | 307.28, -595.36, 43.28, 70.0 | hospital | aktív |
| `mechanic_guide` | -337.13, -136.85, 39.01, 70.0 | mechanic | aktív |
| `shop_guide` | 24.47, -1345.60, 29.50, 270.0 | shop | aktív |
| `street_guide` | 114.10, -1961.20, 21.33, 50.0 | street | kikapcsolva |

Példa: az admin teleportparancsod formátumától függően `/tp -268.62 -956.12 31.22`. Ez nem a resource saját parancsa. A `city_guide` piros blipje segít megtalálni. A helyszínértékek példák; saját MLO esetén a megfelelő emelet és lábmagasság szükséges.

## NPC-beállítások részletesen (`config/npcs.lua`)

| Mező | Jelentés |
|---|---|
| `id`, `name` | Egyedi, stabil, legfeljebb 64 karakteres ID (betű, szám, `_`, `-`); megjelenített név vagy HU/EN tábla. |
| `model`, `appearance` | Ped modell neve és kinézeti preset/tábla. A freemode arcbeállítások csak a két freemode modellre érvényesek. |
| `coords`, `zOffset` | `vector4(x,y,z,heading)` és -2..2 méter közti spawn-korrekció. Alap -1.0; a szerver az eredeti pontot ellenőrzi. |
| `categories`, `topics`, `excludeTopics` | Engedélyezett kategóriák, témák és tiltott témák. A hiányzó lista nem korlátoz, az üres engedélylista mindent tilt. `{'*'}` mindent enged a többi feltétel mellett. |
| `locations`, `locationCategories`, `actions` | Engedélyezett helyszín-ID-k, helyszínkategóriák és művelet-ID-k. |
| `suggestions` | Ajánlott téma-ID-k (legfeljebb hat jelenik meg); titkos téma nem jelenik meg. |
| `personality`, `greetings`, `goodbyes`, `unknown` | `friendly`, `formal`, `casual` üdvözlési stílus; saját HU/EN válaszlisták felülírhatják az alapot. |
| `language`, `responseLanguage`, `acceptedLanguages` | NPC-specifikus felület, válasznyelv és elfogadott nyelvek. |
| `interactionDistance`, `closeDistance`, `streamDistance` | Távolságok méterben; pozitív, maximum 500. A megnyitási távolság legyen kisebb a bezárásinál. |
| `enabled`, `bucket`, `conditions` | `false` esetén letiltva; routing bucket alapból 0; szerveroldali hozzáférési feltételek. |
| `hours` | `from`, `to`, `mode`, `hide`; a globális `hours=true` szükséges az NPC nyitvatartásához. |
| `frozen`, `invincible`, `blockEvents` | Pozíciórögzítés, sérthetetlenség, környezeti események blokkolása. Mind alapból igaz. |
| `animations`, `scenario`, `camera` | NPC gesztusok, opcionális scenario és kamera. A globális kapcsolók is számítanak. |
| `portrait`, `theme`, `blip` | `headshot` vagy helyi képfájl, színfelülírás, opcionális térképjelölő (`sprite`, `color`, `scale`). |

Példa korlátozásra: `categories={'police','chat'}, conditions={job='police',grade=2,duty=true}`. Ez csak a megadott rendőri munkával, legalább 2-es ranggal és igazolt szolgálati állapottal enged hozzáférést. A feltételek nélküli informátor minden játékos számára elérhető a megfelelő bucketben és távolságban.

Nyitvatartás: a `config/config.lua` fájlban `hours=true`, az NPC-nél `hours={from='22:00',to='05:00',mode='real',hide=false}`. Ha `hide=true`, záráskor eltűnik a katalógusból; különben látható marad, de nem nyitható. `mode='gta'` esetén a `gameTime` integráció kötelező. Azonos kezdő és záró idő egész napos nyitást jelent.

## Karakterek, ruhák és portrék (`config/appearance.lua`)

A hat meglévő presetből indulj ki. Férfi: `mp_m_freemode_01`; női: `mp_f_freemode_01`. Saját streamelt ped esetén a modell resource-át indítsd korábban, majd add meg a modell nevét. A csomag nem tartalmaz külön streamelt addon modellt.

```lua
BS.AppearancePresets.custom = {
 head={0,21,0,21,0.65,0.55},
 hair={drawable=4,texture=0,color=4,highlight=3},
 eyes=2, features={[0]=-0.15,[13]=0.2},
 overlays={[1]={style=10,opacity=0.65,color=4}},
 components={[3]={4,0},[4]={10,0},[6]={10,0},[8]={31,0},[11]={10,0}},
 props={[0]={-1,0}}
}
```

Az NPC bejegyzésében `appearance=BS.AppearancePresets.custom`. A `head` hat eleme: két arc-szülő index, két bőrszín-szülő index, arc- és bőrszínkeverési arány (0–1). `features` a 0–19 arcmódosító index, -1 és 1 közti értékkel. `overlays` 0–12: például 1 arcszőrzet, 2 szemöldök, 4 smink, 5 pirosító; `style` index, `opacity` 0–1, `color` és `highlight` színindex. A haj saját `drawable`, `texture`, `color`, `highlight` mezőkkel rendelkezik; a hajmező felülírja a 2-es ruhakomponenst. A szemszín `eyes` 0–31 (modelltől függően).

| Component index | Ruhadarab |
|---|---|
| 0–2 | fej, maszk, haj |
| 3 | felsőtest/kar |
| 4 | nadrág |
| 5 | táska/ejtőernyő |
| 6 | cipő |
| 7 | kiegészítő |
| 8 | alsó felső |
| 9 | mellény/páncél |
| 10 | matrica |
| 11 | felső/kabát |

`components[index]={drawable,texture,palette}`; a palette alapból 0. `props[index]={drawable,texture}`; 0 sapka, 1 szemüveg, 2 fülkiegészítő, 6 óra, 7 karkötő; `-1` eltávolítja. A tényleges indexeket a saját ruhamenüdben keresd ki és játékban ellenőrizd. Érvénytelen drawable kihagyásra kerül, érvénytelen textúra esetén 0 a tartalék. Az eltérő ruhacsomagok miatt ellenőrizd a kar/felső/alsó felső illeszkedését.

Portré: `portrait='headshot'` az aktuális ped natív portréja. Saját képhez helyezd a `guide_custom.webp` fájlt a `html/assets/images/` mappába és állítsd be `portrait='guide_custom.webp'`. Sikertelen betöltéskor a helyi ikon jelenik meg.

## Külön konfigurációk: pontos értékek

| Fájl | Mező és alapérték | Mit állít? |
|---|---|---|
| `theme.lua` | `accent='#e13d4c'`, `background='#141419'`, `surface='#222229'` | Kiemelés, panel és üzenetfelület. |
| `theme.lua` | `text='#f5f5f6'`, `muted='#a5a5b1'`, `radius=18` | Szöveg, másodlagos szöveg, lekerekítés px-ben. |
| `animations.lua` | `enabled=true`, `allowScenario=false`, `turn=true`, `duration=1600` | Gesztusok, scenario, fordulás, idő ms-ban. |
| `animations.lua` | `reactions` | `greeting`, `answer`, `unknown`, `yes`, `no`, `gps`, `goodbye`: `dict` és `clip`. |
| `camera.lua` | `enabled=false`, `distance=1.8`, `height=0.65`, `fov=48.0`, `transition=350` | Globális kamera, méter, fok, átmenet ms-ban. A globális kamera bekapcsolása felülírhatja az NPC `camera=false` értékét; hagyd globálisan kikapcsolva, ha csak egy NPC-nél szeretnéd. |
| `notify.lua` | `mode='auto'`, `Custom(message,kind)` | Saját értesítő, `false` vagy hiba esetén natív tartalék. |
| `logging.lua` | `enabled=false`, `console=true`, `file=false`, `webhook=false` | Fő kapcsoló és kimenetek. |
| `logging.lua` | `webhookUrl=''`, `includeText=false`, `maxEntries=200`, `maxLength=120`, `retentionSeconds=86400` | Privát webhook, nyers szöveg, naplókorlát, megőrzés. |

A teljes panel elhelyezését a `html/style.css` `.panel` szabálya vezérli. A zárt állapothoz szükséges `html`, `body`, `[hidden]` és `data-bs-ui` szabályokat ne távolítsd el, különben ismét előfordulhat teljes képernyős háttér. A normál panel ESC-vel zárható, az adminpanel külön bezáróikonnal is rendelkezik. A régi jegyzettáblás scenario visszakapcsolását nem ajánljuk; a scenario aktív állapotában a válaszgesztusok nem futnak. Nem történik általános objektumtörlés.

## Helyszínek, kérdések és szerveradatok: teljes példa

A `config/locations.lua` végére (a példák letiltását végző ciklus után) illeszd be a fenti `custom_store` bejegyzést, a saját koordinátáiddal. A `questions/hu.lua` végére a fenti `custom_store_topic` magyar témát, az angol fájl végére ugyanezt az ID-t angol kérdéssel és válaszokkal. A városi informátor `categories={'*'}` listája már engedélyezi. A többi NPC-nél add hozzá a `shops` kategóriát, ha szükséges. A `suggestions` listába `custom_store_topic` kerülhet. A kérdés `value='custom_store'` mezője a helyszín ID-ja, nem a név.

Árhoz a `serverinfo.lua` végén például `BS.ServerInfo.food_price='$25'` (csak példa) állítható be. A meglévő `food_price` téma ezt olvassa mindkét nyelven. Saját adatkulcsnál a témához `kind='data',value='my_price'`, a válaszokhoz `{value}` kerül. A `BS.Guidance` általános tájékoztatást adhat, ha nincs meg a konkrét érték; törölhető vagy módosítható. A `nil` nem azonos a nulla árral.

A `dictionary/hu.lua` `synonyms` táblájában egy kanonikus szóhoz sorolj szinonimákat (pl. `munka={'meló','állás'}`). `stop` a kiszűrt töltelékszavak, `negation` a tagadó szavak, `questionStarts` a kérdéskezdők, `conjunctions` a felbontásnál vizsgált kötőszavak. Ne vonj össze különböző fogalmakat. Az eltérő témák pontszámát `/bsnpcdebug` segítségével hasonlítsd össze. A jelenlegi döntés az `answer`, `clarify` és `margin` értékeket használja; a `high` mező fenntartott. A magasabb küszöb több visszakérdezést okozhat, az alacsonyabb több téves találatot. A `typingMax` megadásakor vedd figyelembe, hogy a kliens legfeljebb 2000 ms késleltetést alkalmaz.

## Egyedi integrációk és ellenőrzés

A `config/integrations.lua` a szerveroldali adapterek helye. `player(source)` opcionálisan `{name,job,jobLabel,grade,gradeLabel,duty,salary,bank,cash,raw}` táblát ad; `duty(source,player)` true/false/nil; `item(source,item,count)` pontosan true vagy false; `gameTime()` óra, perc; `restart()` szöveg/szám/lokalizált tábla; `providers[id](source,lang)` szöveg/szám/logikai érték/lokalizált tábla vagy nil. Ismeretlen adatnál ne adj ki kitalált értéket. A saját job-neveket a `server/dynamic.lua` `jobs` táblájában módosíthatod (alap: police/sheriff, ambulance/ems, mechanic). Egy duty állapot hiánya esetén a szolgálati számláló nem feltételez értéket.

Példa saját, mellékhatás nélküli adatszolgáltatóra:

```lua
BS.Integrations.providers.city_help = function(source,lang)
 return lang=='hu' and 'Keresd a városi informátort.' or 'Visit the city guide.'
end
```

A saját témában `kind='provider',value='city_help'`, válaszban `{value}`. A szerveroldali feltétel csak pontos `true` értéknél engedélyez. Egyéni művelethez `run(source,context)` pontos `true`-val jelez sikert; a `context` mezői `npc`, `topic`, `data`. Ismeretlen eventet vagy felhasználói szöveget soha ne futtass kódként. Művelet hozzáadása után egy NPC `actions` listája is engedje azt, ha ilyen korlátozás létezik.

Más resource kliensoldali példája: `exports['blacksector_npcdialogue']:OpenDialogue('city_guide')`. Szerveroldal: `exports['blacksector_npcdialogue']:OpenDialogue(source,'city_guide')`. A kérés csak jogosultság és közelség esetén nyithat tényleges beszélgetést; a kliensnek az NPC-t már be kellett töltenie. A dinamikus regisztráció nem írja át a configot. Ha tartós NPC kell, a configot szerkeszd. A szerveroldali helyszín- és titkosadat-fájlokat soha ne tedd kliensoldali assetté.

## Hibakeresés – gyakori problémák

| Tünet | Ellenőrzés |
|---|---|
| Nem indul el | Szerverkonzol, OneSync, helyes resource név, manifest, függőségek. Lua hiba esetén a megadott fájl és sor szintaxisa. |
| NPC nem látszik | `enabled`, bucket, conditions, hours, streamDistance, ped modell, pontos XYZ és MLO. Ellenőrizd az F8 konzolt is. |
| Target nem jelenik meg | Target resource fut-e, megfelelő `target` érték, távolság, NPC elérhetőség. |
| NPC lebeg vagy besüllyed | `coords.z`, `zOffset` finomhangolás; ellenőrizd az emeletet. |
| Ruházat hibás | Freemode nem, drawable/texture index, kar és alsó felső illeszkedése. |
| Nem látszik a portré | Próbálj helyi PNG/WebP képet, ellenőrizd a fájlnevet és a manifest assetlistáját. |
| Teljes fekete/szürke felület | Ellenőrizd, megszűnik-e `stop blacksector_npcdialogue` után; tartsd meg a zárt NUI inline CSS-t és a `hidden` állapotot. Nézd meg az F8 hibákat; ne cseréld vissza régi CSS-re. |
| Nem ismeri fel a kérdést | Nyelv, NPC kategória, `phrases`, `keywords`, `required`, `excluded`, szótár, debug pontszám. |
| Nem ad árat vagy duty számot | `serverinfo.lua`, hiteles adapter, megfelelő jobnevek. A hiányzó adat nem hibaüzenet nélküli nulla. |
| Nincs GPS gomb | Helyszín engedélyezése, `gps`, NPC listák, feltételek; lejárt vagy már használt műveletnél kérdezz újra. |
| Debug parancs nem működik | `debug=true`, ACE a szerverkonfigurációban, tényleges öröklés, restart. |
| Régi beállítások látszanak | Ellenőrizd, melyik mappa fut, majd `restart blacksector_npcdialogue`; ne legyen dupla példány. |

Hibajelentésnél add meg a resource verzióját, framework/target verziót, szerver- és F8 hibát, érintett NPC ID-t és reprodukciós lépéseket. Jelszót, webhook URL-t és játékosadatot ne küldj. A mellékelt tesztfájlok nem futnak normál resource-induláskor. A tesztjelentésben szereplő mock ellenőrzés nem helyettesíti a valódi FiveM próbát.


## Kérdéskategóriák

| ID | Témaszám | Tartalom |
|---|---:|---|
| `general` | 30 | Városi és általános információ |
| `jobs` | 30 | Munkák |
| `vehicles` | 25 | Járművek és garázsok |
| `police` | 20 | Rendőrség |
| `ems` | 20 | Mentőszolgálat |
| `locations` | 20 | Helyszínek és navigáció |
| `shops` | 20 | Üzletek és kereskedelem |
| `server` | 20 | Szerverfunkciók |
| `bank` | 15 | Bank és pénzügyek |
| `property` | 15 | Ingatlanok |
| `rules` | 15 | RP szabályok |
| `chat` | 20 | Társalgás |
