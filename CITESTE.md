# Drum Prompter – fișă de memorie pentru tobe

Fișiere: `index.html`, `manifest.json`, `sw.js`, `icon-180/192/512.png`. Fără build, fără dependențe.

## Cum se folosește
- **Melodii**: „+ Melodie” → scrii titlul; primește automat Strofa 1, Fill, Refren, Fill, Strofa 2.
- Ecranul melodiei arată toate secțiunile una sub alta. **✎ Editează** ca să schimbi:
  - **Strofă / Refren / Bridge / Intro / Coda**: alegi un ritm din listă și aprinzi instrumentele folosite (HiHat, Snare, Kick, Ramă, Tom1–3, Crash, Ride). ▶ cântă ritmul în buclă cu instrumentele aprinse (Ride ține locul lui HiHat, Ramă poate ține locul lui Snare), ▶ din nou = stop.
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
