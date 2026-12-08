# Pendlipöp Plüssei – weboldal

## Elindítás a saját gépen
Csomagold ki a zip-et, majd a kibontott mappában kattints duplán az `index.html` fájlra.

## Frissítés a GitHubon
Add file → Upload files, majd húzd be az összes fájlt és mappát (index.html, app.js, style.css, data, images, fonts). Az azonos nevű fájlokat felülírja.

## Új plüss, minta vagy videó
Minden tartalom a `data/content.js` fájlban van, a fotókat az `images` mappába tedd.
- Plüss: `{id:"roka", name:{hu:"Róka"}, images:["images/roka-1.jpg","images/roka-2.jpg"]}` (több kép = lapozható; `home:false` = nem jelenik meg a főoldalon)
- Videó: `{id:"v1", title:{hu:"Videó címe"}, yt:"YOUTUBE_AZONOSITO"}`
- A mintához tartozó videó: a minta adatai közé írd: `video:"v1"`.

## Nyelvek
A szövegek nem fordítódnak le magukra. Minden szövegnek külön magyar, angol és lengyel változata van: `{hu:"...", en:"...", pl:"..."}`. Ha egy nyelv hiányzik, a magyar (vagy angol) jelenik meg. Új mintánál a magyar sorokhoz meg kell adni az angol és a lengyel változatot is.

## Látogatásszámláló
A GoatCounter be van kötve a `pendlipop` kóddal. A statisztika: pendlipop.goatcounter.com (csak az interneten futó oldalt számolja).
