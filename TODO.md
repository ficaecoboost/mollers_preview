# TODO - mollers.co.rs

Stanje: 15.12.2026. Sve stranice su napravljene. Čekamo materijal i odluke ispod.

## 1. Otvoreno za tim / klijenta

- [ ] **Regulatorna provera tekstova.** Po dogovoru, tekstovi su preneti kao na focusimcshop.rs, a proveru radimo kasnije sa ostatkom tima. Mesta koja treba pogledati:
  - Omega-3: "može značajno doprineti prevenciji hroničnih bolesti", spisak simptoma nedostatka
  - Početna: "Za dobar vid i poboljšanu oštrinu vida", "Doprinosi jačanju imuniteta"
  - Omega-3 ikonice (natpis je deo slike): "Snaže imuni sistem", "Jačaju kosti, mišiće i zglobove", "Čuvaju srce", "Doprinose razvoju mozga", "Čuvaju oči i vid"
  - Vitamini: "sprečava osteoporozu kod starijih", deo o lečenju rahitisa
  - Blog "5 razloga...": deo o depresiji i trudnoći
  - Blog "Kako pripremiti kožu za sunce?": "može poboljšati elastičnost kože", "fotoprotektivni efekat"
  - Blog "Koji su najbolji izvori...": "smanjuju rizik za nastanak aritmija..."
- [ ] **Prodavnice ("Gde kupiti")**: ista lista od 11 prodavnica stoji ispod svih 10 proizvoda. Proveriti sa klijentom da li svaka prodavnica ima svaki proizvod. Linkove za Lilly, BENU i Dr.Max ručno otvoriti u browseru (blokiraju automatsku proveru).
- [ ] **Tab "Kapsule i tablete"** na stranici Proizvodi: klijent je napisao "Total su kapsule + tablete, dodaj i taj tab". Sada je jedan tab za sve kapsule i Total. Potvrditi da nije mislila na poseban tab samo za Total.
- [ ] **Predlozi za komentar** (poslati 15.12.2026): pravna dokumenta (Politika privatnosti i kolačića, Opšti uslovi) i oznake (#) i filter na blogu, kao na mollers.hr/saznajte-vise.
- [ ] **Stari sajt ima stranicu "Uslovi korišćenja"**, a novi nema (preusmerena je na politiku privatnosti). Treba li nam ta stranica?
- [ ] **Stari sajt odaje putanje servera.** Adrese na trenutnom mollers.co.rs ispisuju PHP greške sa putanjom `/home/mollersc/public_html/_go.php`. Rešava se objavom novog sajta. Do tada bi bilo dobro da administrator isključi prikaz grešaka.
- [ ] **Blog canonical** trenutno vodi ka focusimcshop.rs (dogovoreno). Ako se kasnije promeni: izmeniti `<link rel="canonical">` u 5 fajlova u `blog/`, pa pokrenuti build (članci tada sami ulaze u sitemap).

## 2. Materijal koji čekamo (`brand/`)

- [ ] **Packshot-ovi** svih 10 proizvoda, PNG na providnoj pozadini. Sada su privremeno slike sa focusimcshop.rs. Na nekima je strano pakovanje (npr. Jelly Fish jagoda i Total imaju rumunski tekst).
- [ ] **Logo** u SVG (svetla i tamna verzija). Sada je privremeno logo sa focusimcshop.rs (beli natpis, radi samo na tamnoj pozadini).
- [ ] **Hero video ili KV.** Sada je slika sa focusimcshop.rs. Uputstvo za video je u komentaru u `index.html`.
- [ ] **Fontovi iz Jelly Fish kampanje** + licenca za web. Do tada: Rubik i Inter (OFL licenca, hostovano lokalno).
- [ ] **GTM, GA4 i Facebook pixel ID.** Upisuju se u `partials/gtm-head.html` i `partials/gtm-body.html`, pa build.
- [ ] **Politika privatnosti i politika kolačića** (pravni tekst). Stranice postoje sa placeholderom i oznakom `noindex`. Kad tekst stigne, ukloni `<meta name="robots" content="noindex, follow">`.
- [ ] **OG slika** 1200x630 px i favicon od zvaničnog logoa (sada privremeni `favicon.svg`).
- [ ] **WebP verzije slika** (squoosh.app) kad stignu finalne slike.
- [ ] **Pristup hostingu** (cPanel/FTP) za objavu.

## 3. Naš tekst (nije sa focusimcshop.rs) - za odobrenje

Bez zdravstvenih i nutritivnih tvrdnji. Sav ostali tekst je sa focusimcshop.rs.

- **Početna:** "Iz Norveške, od 1854.", oznake "1854. godina osnivanja / Norveška zemlja porekla / 3 linije ulje, ribice, kapsule", "Pogledaj proizvode", "Tri linije, jedna tradicija", "Izaberite oblik koji vašoj porodici najviše odgovara.", "Gde kupiti", "Pronađite svoj Möller's", "Möller's proizvodi su dostupni u apotekama, drogerijama i online prodavnicama.", "Saznajte više o omega-3 i vitaminima"
- **Linije** (`products.json` -> `lines[].intro`): "Prepoznatljiva zelena boca. Möller's ulje jetre bakalara iz Norveške, u tri ukusa." / "Möller's omega-3 u obliku gumenih ribica, u četiri ukusa." / "Möller's FORTE Omega-3, Möller's OMEGACORE i Möller's Total, u obliku kapsula i tableta."
- **Proizvodi:** "Iz iste linije", "Detaljnije", "Gde kupiti" i nazivi prodavnica na oznakama, dugmad "112 kapsula" / "30 kapsula" na FORTE Omega-3
- **Stranica Proizvodi:** "Möller's ponuda" (uvodni tekst je od klijenta, komentari 05.11.2026)
- **Omega-3:** nadnaslovi "ALA, EPA i DHA", "Omega-3 i zdravlje"
- **Vitamini:** naslov "Zdrave navike za ceo život" (fraza sa početne strane focusimcshop.rs/mollers)
- **Möller's priča:** "Möller's kroz vreme"
- **Kontakt:** "Pozovite nas ili nam pišite i odgovorićemo vam u najkraćem roku." (na izvoru: "Popunite formu ili nas pozovite...", ali ovaj sajt nema formu), "Pratite Möller's Srbija", "Möller's Srbija je na Facebooku i Instagramu."
- **404:** "Stranica nije pronađena", "Stranica koju tražite ne postoji ili je premeštena."
- **Footer:** "© Möller's Srbija. Distributer: Focus IMC d.o.o."
- **Cookie baner:** ceo tekst (uskladiti sa politikom kolačića kad stigne)
- **SEO:** svi `<title>` i `meta description`

## 4. Urađeno / odlučeno

- [x] Lista od 10 proizvoda proverena na focusimcshop.rs (poklapa se)
- [x] Kontakt: podaci sa focusimcshop.rs (0800 15 15 16, office@focusimc.com, Bulevar Zorana Đinđića 125)
- [x] Domen: `https://www.mollers.co.rs` (sa www), `.htaccess` preusmerava sve na https + www
- [x] Greške u kucanju u izvornim tekstovima ispravljene ("prepodučuje", "vitaminaD", "Omega-3ulje", "baklara", "elovanje", "sunčenovoj", "ulje ulje", "salizorida", "Moller's" -> "Möller's" i dr.)
- [x] Duge crte ("–") iz izvornih tekstova pretvorene u obične crtice ("-")
- [x] Blog: preneto 5 Möller's članaka. Članci drugih brendova sa blog liste shopa nisu preneti. U Möller's člancima nema drugih brendova.
- [x] Komentari klijenta (PDF "Mollers website komentari", 05.11.2026), deo koji ne čeka odgovor:
  - zvanični nazivi proizvoda: pun naziv u naslovu stranice, skraćeni (regulatorni) na kartici; svuda "Möller's" (umlaut + ravan apostrof)
  - kategorije po obliku: Ulje / Gumene ribice / Kapsule i tablete (Total je u "Kapsule i tablete")
  - novi uvodni tekst na stranici Proizvodi
  - obrisan kratak uvod (`shortDescription`) na svih 10 stranica proizvoda
  - FORTE: oznaka "112 ili 30 kapsula" (dok ne stigne slika kutije od 30 kapsula)
  - blog: uklonjeni datumi i napomena o izvoru (canonical ka focusimcshop.rs ostaje)
  - otvorena pitanja za klijenta: `otvorena-pitanja-mollers.txt`
- [x] Komentari klijenta (isti PDF, deo od 15.12.2026):
  - uklonjeno svako "Naruči" (header, hero, početna, stranice proizvoda, kartice, Kontakt, Möller's priča, lepljivo dugme na mobilnom) i svaki tekst koji pominje samo focusimcshop.rs (footer, početna, meta opisi)
  - ispod svakog proizvoda i na početnoj (sekcija "Gde kupiti") lista od 11 prodavnica kao male zaobljene oznake, redosled kao u komentarima klijenta; merenje klikova: `prodavnica_klik`
  - na Möller's priči "Naruči" zamenjeno sa "Pogledaj proizvode"; na početnoj "Pogledaj proizvode" je sada glavno dugme
  - kartice linija na početnoj: ukusi u nominativu (jabuka, tutti-frutti, limun / kola, jagoda, narandža, marakuja)
  - kapsule: oznake "112/30 kom.", "60 kom.", "14+14 kom." uz "kapsule" / "kapsule + tablete"
  - schema.org `url` proizvoda vodi na stranicu proizvoda (ranije focusimcshop.rs); polje `shopUrl` uklonjeno (bilo je isto kao `sourceUrl`)
- [x] Redirekcije: stari sajt popisan preko Wayback Machine arhive (55 adresa), vidi `redirect-map.csv` i `.htaccess`. Stara vest o brendu LITOZIN i ostale vesti vode na Blog.
- [x] 16.12.2026:
  - blog: 5 naslovnih slika zamenjeno fotografijama iz paketa "Heritage photos" (1200x563 px, isti nazivi fajlova, novi alt tekstovi). Neiskorišćene: ORKLA_bildepakke_full_5, 6, 10, 13 i 14.
  - FORTE Omega-3: slika kutije od 30 kapsula (`forte-omega-3-30.png`, nova slika na istoj zelenoj podlozi kao ostale kapsule) i dugmad "112 kapsula" / "30 kapsula" koja menjaju sliku, ispod naziva proizvoda (na mestu oznake "112/30 kom."). Pakovanja se upisuju u polje `packs` u `products.json`; isto radi za svaki proizvod.
  - blog članci: fotografija je pozadina preko celog ekrana, naslov stoji na njoj, a tekst u beloj kartici se skroluje preko slike, koja se pomera sporije i blago udaljava (`.article-stage`, `data-scroll-bg`). Pozadine: `<ime>-bg.jpg` (1920x1280) i `<ime>-bg-m.jpg` (1080x1920, telefon).
