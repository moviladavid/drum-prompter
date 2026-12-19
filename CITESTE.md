# Drum Prompter – teleprompter pentru tobar

Fișiere: `index.html`, `manifest.json`, `sw.js`, `icon-180/192/512.png`. Fără build, fără dependențe.

## Cum scrii indicațiile
Una pe linie, numărul = măsura de la care începe:
```
1 Intro – doar hi-hat
3 Ritm de bază
11 FILL pe tom-uri
12 REFREN – ride + crash pe 1
```
- `11.3 Crash` = măsura 11, bătaia 3
- `0:32 Refren` = la secunda 32 (se transformă în bătăi la BPM-ul melodiei, deci se adaptează și el la tempo)

## Pe scenă
▶ pornește (cu count-in de o măsură dacă e activ). Cu 3 bătăi înainte de o schimbare apare 3…2…1 mare.
−5/−1/+1/+5 și **Tap** schimbă tempo-ul pe loc; −1 m / +1 m și ⏮/⏭ sar măsuri/secțiuni fără să piardă bătaia.

## Pe iPhone
Aplicația trebuie să fie pe un link **https** (altfel nu merge ca aplicație și nici offline). Cel mai simplu, gratuit – GitHub Pages:
1. Pe github.com → **New repository** (ex. `tobe`), Public.
2. **Add file → Upload files** → trage toate fișierele din acest folder → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / root → Save.
4. După ~1 minut: `https://<utilizator>.github.io/tobe/`
5. Pe iPhone, în **Safari**: deschide linkul → butonul Share → **Add to Home Screen**.

Alternativ: Netlify Drop (app.netlify.com/drop) – tragi folderul în pagină și primești un link.

Note iPhone:
- Dacă nu se aude metronomul: scoate telefonul de pe **silențios** (comutatorul lateral taie sunetul web).
- Ecranul ține aprins singur pe iOS recente; dacă tot se stinge: Setări → Ecran și luminozitate → Blocare automată → Niciodată.
- Datele stau pe telefon. Folosește **Export backup** ca să le muți (și **Import** pe celălalt device). Datele din Safari și din aplicația de pe Home Screen sunt separate.
