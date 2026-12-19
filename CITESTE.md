# Drum Prompter – fișă de memorie pentru tobe

Fișiere: `index.html`, `manifest.json`, `sw.js`, `icon-180/192/512.png`. Fără build, fără dependențe.

## Cum se folosește
- **Melodii**: „+ Melodie” → scrii titlul; primește automat Strofa 1, Fill, Refren, Fill, Strofa 2.
- Ecranul melodiei arată toate secțiunile una sub alta. **✎ Editează** ca să schimbi:
  - **Strofă / Refren / Bridge / Intro / Coda**: au un **grid de bătăi** – un rând pe instrument (HiHat, Snare, Kick, Ramă, Tom1–3, Crash, Ride), coloanele numărate „1 & 2 & 3 & 4 &” (sau „1 e & a” la șaisprezecimi). Atingi o căsuță ca să pui sau să scoți lovitura (o și auzi). Loviturile de pe aceeași coloană sună împreună.
    - Alegi un ritm gata făcut (Rock simplu, Rock cu ride, Baladă, Doar hi-hat, Tobe mari, Disco, Shuffle) ca punct de pornire, apoi îl modifici.
    - Optimi (8) / Șaisprezecimi (16), 1 sau 2 măsuri, „Golește gridul”. Gridul nu se derulează niciodată lateral: pe telefon se rupe în blocuri de câte 8 pași, unul sub altul (M1/M2 = măsura). Pe ecrane late încap 16 pași pe rând.
- Pe telefon ținut orizontal și pe tabletă, secțiunile apar pe 2 coloane.
    - ▶ cântă gridul în buclă, iar coloana care sună e marcată. ▶ din nou = stop.
- **Vizualizare compactă** (melodie și set): fiecare secțiune e un singur rând – nume + rezumat (ex. „HH·SN·K — Rock”, fill-ul „SN SN T1 T3 CR”, 📝 începutul notiței) și un ▶ mic care cântă fără să deschidă rândul. Atingi rândul ca să vezi detaliile (instrumente, notița întreagă, gridul doar cu rândurile folosite). Atingi din nou și se pliază. „Extinde tot / Pliază tot” e sus. O melodie de ~7 secțiuni încape pe ecranul iPhone-ului fără scroll.
  - **Fill**: apeși instrumentele în ordine (ex. Snare Snare Tom1 Tom3 Crash); „⌫ Ultima” / „Golește”; optimi sau șaisprezecimi. ▶ cântă fill-ul o dată.
  - **Notiță**: doar text. Orice secțiune are și o notiță opțională.
  - ↑ ↓ mută, ✎ redenumește, 🗑 șterge; „+ Adaugă secțiune…” jos.
  - Tempo preview (BPM) e doar pentru ▶.
- **Seturi** (listă de concert): „+ Set” → adaugi melodii în ordine și scrii trecerea dintre ele. Ecranul setului arată tot concertul pe un singur ecran.
- **Export backup / Import**: mută datele pe alt device.

## Pe iPhone
Aplicația trebuie să fie pe un link **https**. Pe GitHub Pages: repository public → urci toate fișierele → Settings → Pages → branch `main` / root. După ce ai linkul, îl deschizi pe iPhone în **Safari** → Share → **Add to Home Screen**.

Note:
- Dacă nu se aude nimic la ▶, scoate telefonul de pe **silențios** (comutatorul lateral taie sunetul paginilor web).
- Datele stau doar pe telefon, iar cele din Safari și cele din aplicația de pe Home Screen sunt separate. Folosește Export/Import ca să le muți.
- După un update, închide și redeschide aplicația o dată ca să ia versiunea nouă.
