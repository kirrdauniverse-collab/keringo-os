# Tájékoztató fejlesztőknek és AI-munkatársaknak — 2026-12-17-i rendezés

Ez a tájékoztató azért készült, hogy aki ezután nyúl hozzá Sáfár Sándor
(Sanyi) repóihoz — ember vagy AI-modell —, követni tudja, mi változott
2026-12-17-én, és ne dolgozzon elavult ágon vagy archivált repóban.
Kulcsértéket ez a fájl nem tartalmaz, és soha nem is tartalmazhat.

## Mi történt

- A 19 repóból 11 maradt aktív, 8 GitHub-szinten archiválódott. Az
  archiválás csak olvashatóvá tesz, tartalom nem veszett el, és a repó a
  Settings oldalon egy kattintással visszaállítható. Archivált repóban
  ne kezdj új munkát; ha mégis kell belőle valami, előbb egyeztess Sanyival.
- Az aktív ágak száma 50-ről 30-ra csökkent. A 24 régi ág nem törlődött:
  mindegyik `archive/2026-12-17/<eredeti ág neve>` annotált címkét kapott,
  és a címke üzenete tartalmazza a visszaállítás parancsát:

  ```bash
  git fetch --tags
  git checkout -b <eredeti ág neve> archive/2026-12-17/<eredeti ág neve>
  ```

  Archivált ágat csak akkor állíts vissza, ha Sanyi kifejezetten kéri;
  az aktív ágak a frissek, azokon kell dolgozni.
- Aktív repók: StoryAliveStudio, RETROHUB, AI-Coder-Studio,
  Drug-and-Drop-Coder (AppMixer), micro-ai-models-for-retro-computers,
  retro-tinyllm, PIOCO-AI-miniature-language-modell,
  ZX81-AI-micro-language-model, keringo-os, astrosnap,
  barhol-barmikor-barkivel.
- Archivált repók: ZX81-AI-micro-language-modell, RETROHUB-Multi-Emulator-Studio,
  Astronomer-Camera, CityDriver, Drag-Racing-Tycoon, Xenora,
  Astronomer-Tocoon, Free-Way-Driving.

## Biztonsági ágak — fent vannak, de nincsenek összefésülve

Négy repóban készült `fix/kulcs-szivargas-2026-12-17` nevű biztonsági ág,
mind pusholva van GitHubra, de egyik sincs merge-elve. Aki ezekben a
projektekben dolgozik, számoljon velük, és ne írja felül őket párhuzamos
munkával; az összefésülés laptopos próba után, külön lépésben történik.

- StoryAliveStudio (alap: fix/round-4): az exportok többé nem csomagolják
  be a kulcsokat tartalmazó `config` mappát, a kulcsok fejlécben utaznak
  URL helyett, a szerver csak loopbackre köt.
- AI-Coder-Studio (alap: fix/modellvalaszto-rutin): a Puter külső szkriptje
  nem töltődik be automatikusan, az exportok redaktálnak. Ebben a repóban a
  secret scanning és a push protection is be van kapcsolva.
- RETROHUB (alap: fix/modellvalaszto-rutin): a Google-kulcs nem URL-ben
  utazik, a Puter betöltése megerősítést kér.
- Drug-and-Drop-Coder / AppMixer (alap: fix/egyszeru-mod-es-szebb-spriteok):
  a JSON-exportból kikerült a közvetlen linkként működő projektazonosító.

## Kulcsszabály, mindenkire érvényes

- A StoryAliveStudio előzményében a `config/ai_config.json` régi verzióiban
  tíz szolgáltató kulcsa szerepel, ezért ezeket kiszivárgottnak kell
  tekinteni; a cseréjük Sanyi feladata a szolgáltatóknál. History-átírás
  még nem történt, és csak Sanyi külön döntésével történhet.
- API-kulcsot soha ne írj fájlba, repóba, commitba, issue-ba vagy chatbe.
  A kulcsok az appok helyi beállításaiban tárolódnak tartósan, maszkolva,
  és nem kell őket minden alkalommal újra beírni. Ez a kényelem szándékos:
  a biztonsági szigorítás nem zárhatja ki a tulajdonost a saját appjából.
- Export, ZIP vagy megosztás előtt ellenőrizd, hogy kulcsot tartalmazó
  mappa vagy fájl nem kerül bele a csomagba.

## Amit szándékosan nem tettünk meg

- History-átírás nincs, merge nincs, átnevezés nincs. A Drug-and-Drop-Coder
  és a „modell” végződésű repónevek maradtak, hogy a linkek és a helyi
  remote-ok ne törjenek el.
- A Free-Way-Driving zipjében lévő megosztott előnézeti titok az archivált,
  nyilvános repóban továbbra is elérhető; az eltávolítása history-átírás
  lenne, külön döntést igényel.

## Hol van a részletes dokumentáció

Ez a tájékoztató Sanyi engedélyével 2026-12-17-én bekerült mind a 11 aktív
repó alapértelmezett (main) ágára `docs/VALTOZASOK-2026-12-17.md` néven, és
minden aktív repó `AGENTS.md` fájlja hivatkozik rá, hogy egy új fejlesztő
vagy AI-modell az első megnyitáskor találkozzon vele. A még össze nem
fésült fix és biztonsági ágakon ez a fájl az összefésülésig nem feltétlenül
látszik, ezért munka előtt a main ágon lévő változatot is ellenőrizd.

A részletes jelentések (a rendezés jelentése, az archivált ágak gépi listája
commit-azonosítókkal, a kulcscsere-ellenőrzőlista és a négy app biztonsági
jelentése) Sanyi helyi munkaterületén vannak meg, a repókba nem kerültek be.
Kulcsértéket azok sem tartalmazhatnak megosztott formában, és ez a fájl sem
tartalmaz.
