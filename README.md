# BVS Games — statički portfolio

Kompletan HTML/CSS/JS sajt, bez build procesa, servera, Google Drive-a i ImgBB-a. Sve slike, favicon i 10 videa su uključeni lokalno. Sadržaj je na engleskom.

## Pregled na računaru

Raspakuj ZIP i otvori `index.html`. Za pregled preko lokalnog HTTP servera (preporučeno), u folderu pokreni `py -m http.server 8000` (Windows sa Python-om) ili `python -m http.server 8000`, pa otvori `http://localhost:8000`. Nema potrebe da instaliraš npm pakete.

## GitHub Pages

1. Prijavi se na https://github.com/ i napravi **public** repository. Za glavni korisnički sajt nazovi ga `TVOJ-GITHUB-USERNAME.github.io` (username mora biti tačan). Za običan project site možeš koristiti `bvs-games`.
2. Raspakuj ZIP. Otpremi **sadržaj** raspakovanog foldera, ne ZIP i ne dodatni spoljašnji folder. `index.html`, `.nojekyll`, `assets/` i ostali HTML fajlovi moraju biti u korenu repozitorijuma.
3. U praznom repozitorijumu koristi link "uploading an existing file" ili Add file → Upload files. Prevuci fajlove i `assets` folder u prozor. Commit changes na `main`. Ako browser preskoči `.nojekyll`, napravi ga preko Add file → Create new file (prazan fajl). Svi pojedinačni fajlovi su ispod 25 MiB.
4. Repository → Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → /(root) → Save.
5. Kada GitHub završi deployment, u Settings → Pages koristi prikazani URL. Za user site obično `https://USERNAME.github.io/`, za project site `https://USERNAME.github.io/bvs-games/`.
6. Testiraj na telefonu i u privatnom prozoru, uključujući video, galeriju i pravne stranice. Po potrebi uključi Enforce HTTPS.

## Linkovi za Play Console / Meta / Voodoo

Dodaj putanje `privacy-policy.html` i `data-deletion.html` na osnovni URL koji GitHub dodeli. Linkove unesi i u odgovarajuće Settings menije igara. Zadrži stari Google Sites dok novi linkovi ne budu provereni; ne briši stare pravne stranice ako su već povezane sa aplikacijama.

## VAŽNO — pre objave igara

Privacy Policy, Data Deletion i Terms su radni nacrti, ne potvrda pravne usklađenosti. Nije dostavljen Unity projekat, SDK manifest, stvarna verzija TinySauce, podešavanja pristanka i zadržavanja podataka ili ciljna starosna grupa. Nacrt je zasnovan na nameri da koristiš TinySauce za inicijalni test bez naloga, kupovina i monetizacionih reklama. Proveri aktivne integracije (GameAnalytics, Meta, Adjust, Voodoo), uloge, podatke, retention periode, međunarodne transfere, consent, podatke o developeru, uzrast i sve ostale SDK-ove; izmeni nacrt i Data Safety za svaku igru pre distribucije. Proveri da možeš da ispuniš zahteve za brisanje. Datum ažuriraj pri finalizaciji. Kontakt mejl je javno prikazan po zahtevu. Website ne uključuje eksterno učitavanje fontova, analitiku ili kolačiće koje sam dodao; hosting ima sopstvene prakse.

GitHub Pages je za statičke portfolio / informativne stranice; nije namenjen vođenju online poslovanja, transakcijama ili SaaS hostingu. Ovaj projekat nema prodavnicu, plaćanje ili backend. Proveri uslove za svoj konkretan način korišćenja; ako preraste u komercijalni servis ili visok saobraćaj, pređi na odgovarajući hosting.

Zvanična dokumentacija:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- https://support.google.com/googleplay/android-developer/answer/10144311

## Izmene

`assets/style.css` sadrži dizajn, boje i responsive raspored; `assets/site.js` upravlja mobilnim menijem, plejerom i galerijom. HTML fajlovi su samostalne stranice sa relativnim linkovima. Video fajlovi su originalni MP4, a od slika su napravljene optimizovane WebP verzije bez menjanja sadržaja. Sajt koristi sistemske fontove (Poppins/Nunito ako su lokalno dostupni), da ne bi zavisio od eksternih servisa. Nema izmišljenih Play Store linkova; dodaj ih kada igre postanu javne.

## Voodoo / Meta app-ads.txt

- `app-ads.txt` je u korenu repozitorijuma, pored `index.html`. Sadrži Facebook RESELLER unos prema dostavljenom Voodoo uputstvu i BVS Games Business portfolio ID-u.
- Za GitHub korisnika `vuckovic95`, repozitorijum glavnog sajta treba da se zove `vuckovic95.github.io` i Pages treba da objavljuje njegov koren. Ako sajt koristi poseban domen, fajl mora biti dostupan u korenu tog domena.
- Nakon Commit i Push, proveri `https://vuckovic95.github.io/app-ads.txt` u browseru. Mora da vrati tekst, ne 404 ili HTML stranicu. Ako je sajt na project-site putanji, samo dodavanje fajla u taj repozitorijum ne garantuje dostupnost na korenu domena.
- U Google Play Console-u za obe igre koristi odgovarajući javni developerski website na istom domenu.
- Zadrži sve postojeće važeće redove drugih oglasnih mreža ako si ih u međuvremenu dodao na objavljenom sajtu; ne dupliraj Facebook unos. Ne dodaj SDK ključeve ili tokene u javni repozitorijum.
- Nisu menjani Unity projekti, SDK konfiguracija, HTML, CSS, JS, ni pravni tekstovi.
