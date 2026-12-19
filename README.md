# PDV kalkulator

Besplatan kalkulator PDV-a koji radi direktno u pregledniku. Za svaki mjesec upišete listu prihoda i listu rashoda, stavku po stavku, i odmah vidite izlazni i ulazni PDV, koliko trebate uplatiti, zaradu i maržu. Svaki mjesec se pamti, pa dobijate i pregled cijele godine.

**Probaj ga ovdje:** https://borojac.github.io/pdv-calculator/

## Mogućnosti

- **Liste stavki po mjesecima:** prihodi i rashodi se unose kao stavke (opis i iznos), koje se mogu mijenjati, brisati (uz vraćanje) i zalijepiti iz Excela više redova odjednom. Za svaku stavku kalkulator izdvaja osnovicu i PDV.
- **PDV za uplatu ili višak:** izlazni PDV minus ulazni PDV, uz rok za prijavu i uplatu (10. u narednom mjesecu).
- **Unos sa PDV-om ili bez:** iznosi se mogu upisivati kao bruto (sa PDV-om) ili kao osnovica.
- **Stavke bez PDV-a:** prihod bez PDV-a (izvoz, oslobođeni promet) i rashod bez odbitka (plate, doprinosi, naknade) ulaze u zaradu, ali ne u PDV.
- **Stopa PDV-a:** podrazumijevano 17 %, može se promijeniti po mjesecu.
- **Statistika:** prihodi i rashodi bez PDV-a, zarada prije poreza, marža, PDV na 100 KM prihoda i koliko ostaje od 100 KM naplate.
- **Pregled godine:** grafikon i tabela po mjesecima, ukupni i prosječni PDV, najveća uplata, najbolji mjesec i poređenje s prethodnom godinom.
- **Izvoz i kopija:** CSV za Excel sa svim stavkama i zbirom po mjesecima, štampa, kopiranje obračuna i kopija svih podataka u JSON fajl koja se može ponovo učitati.
- **Valute:** BAM (KM), EUR i RSD.
- **Miran izgled** u bojama papira, tamnozelene i terakote, sa svijetlom i tamnom temom, prilagođen telefonu.

## Privatnost

Sve se računa u vašem pregledniku. Upisani podaci čuvaju se samo lokalno (localStorage) i nikamo se ne šalju. Stranica nema praćenje, kolačiće ni skripte trećih strana.

## Kako se računa

Uz stopu `s` (npr. 17 %):

- osnovica = iznos sa PDV-om ÷ (1 + s), za 17 % to je ÷ 1,17;
- PDV = iznos sa PDV-om × s ÷ (100 + s), za 17 % to je × 17/117 (preračunata stopa 14,5299 %);
- PDV za uplatu = izlazni PDV − ulazni PDV;
- zarada = prihodi bez PDV-a − rashodi bez PDV-a, uz stavke bez PDV-a;
- marža = zarada ÷ prihodi bez PDV-a.

PDV se zaokružuje na 2 decimale za svaku stavku, kao na fakturi, pa se stavke sabiraju. Rezultati su informativni i ne zamjenjuju knjigovođu.

## Pokretanje

Nije potrebna instalacija ni build. Dovoljno je otvoriti `index.html` u pregledniku, ili posjetiti stranicu iznad. Stranica se objavljuje preko GitHub Pages iz grane `main`.

## Struktura

| Fajl | Opis |
| --- | --- |
| `index.html` | cijela aplikacija: HTML, CSS i JavaScript u jednom fajlu |
| `fonts/` | font Schibsted Grotesk (SIL Open Font License, vidi `fonts/OFL.txt`) |
| `favicon.svg`, `apple-touch-icon.png`, `icon-512.png` | ikone |
| `og.png` | slika za pregled linka na društvenim mrežama |
| `manifest.webmanifest` | podaci za dodavanje na početni ekran telefona |
| `.nojekyll` | GitHub Pages objavljuje fajlove kakvi jesu |

## Tehnologije

Čisti HTML, CSS i JavaScript, bez biblioteka i bez frameworka.
