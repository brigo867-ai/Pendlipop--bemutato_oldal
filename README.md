# Pendlipöp Plüssei – weboldal

## Elindítás
Csomagold ki a zip-et, majd nyisd meg az `index.html` fájlt a böngészőben (dupla kattintás). Szerver nem kell hozzá.
VS Code-ban: jobb klikk az `index.html`-en → Open with Live Server (ha telepítve van).

## Új plüss, minta vagy videó hozzáadása
Minden tartalom a `data/content.js` fájlban van. A fotókat az `images` mappába tedd.

- Plüss: másold a már meglévők mintáját, pl.
  `{id:"roka", name:{hu:"Róka"}, images:["images/roka-1.jpg","images/roka-2.jpg"]}`
  (több kép = a képkeretben lapozható)
- Videó: `{id:"v1", title:{hu:"Kicsi szívem videó"}, yt:"YOUTUBE_AZONOSITO"}`
  (az azonosító a YouTube-link v= utáni része)
- A mintához tartozó videó: a minta adatai közé írd: `"video":"v1"`.
  Ha valaki az „Ezt horgolom most" gombra kattint, a minta és a videó is a főoldalra kerül.

## Látogatásszámláló (GoatCounter)
Már be van kötve a `pendlipop` kóddal (az `index.html` legalján). A statisztikát a pendlipop.goatcounter.com oldalon látod, miután az oldal fent van az interneten (a saját gépen megnyitott oldalt nem számolja).
Számolja az oldalmegnyitásokat, a fülváltásokat, és mintánként azt is, hányszor kattintottak az „Ezt horgolom most" gombra (az események között, `minta/...` néven).

## Nyelvek
Minden szövegnek lehet magyar, angol és lengyel változata: `{hu:"...", en:"...", pl:"..."}`. Ha egy nyelv hiányzik, a magyar (vagy angol) jelenik meg. A plüssök neve szándékosan csak magyarul van megadva.

## Feltöltés az internetre (ingyen)
GitHub → új repo → töltsd fel a mappa tartalmát → Settings → Pages → Branch: main → Save.
