# Mini-projekat 3: Objekat od delova

**Igra:** Kristalna kula
**Objekat:** čuvar kule sa kristalnim mačem

![Sprite sheet: straža, zamah, doskok](slike/sprite-sheet.png)

| Fajl | Sadržaj |
|---|---|
| `Prezime_Ime_MP3.svg` | lik i tri poze (Inkscape) |
| `Prezime_Ime_MP3_sprite.png` | izvoz iz Inkscape-a, 360 × 140 px, providna pozadina |
| `Prezime_Ime_MP3_paleta.png` | vraćeno u paletu, bez ditheringa |
| `Prezime_Ime_MP3_paleta_dither.png` | vraćeno u paletu, Floyd–Steinberg |
| `Prezime_Ime_MP3_x4_sused.png`, `Prezime_Ime_MP3_x4_bikubna.png` | uvećanje 4× |
| `Prezime_Ime_MP3_x4_indeks.png`, `Prezime_Ime_MP3_x4.jpg`, `Prezime_Ime_MP3_x4_bez_gubitaka.webp`, `Prezime_Ime_MP3_x4_q90.webp` | poređenje formata |
| `kristalna-kula.gpl` | paleta za GIMP |

## 1. Objekat

### Paleta

![Paleta](slike/paleta.png)

Šest boja potiče iz moje ANSI scene iz Mini-projekta 2. Dve nijanse su dobijene promenom samo V u HSV-u.

| Boja | Hex | Odakle | HSV |
|---|---|---|---|
| crna | `#000000` | `ESC[30m` | (0°, 0 %, 0 %) |
| siva | `#AAAAAA` | `ESC[37m` | (0°, 0 %, 67 %) |
| bela | `#FFFFFF` | `ESC[97m` | (0°, 0 %, 100 %) |
| vino | `#4D0013` | `ESC[48;2;77;0;19m` | (345°, 100 %, 30 %) |
| kristal | `#D700AF` | `ESC[38;5;163m` | (311°, 100 %, 84 %) |
| zlatna | `#FFFF55` | `ESC[93m` | (60°, 67 %, 100 %) |
| tamnosiva | `#555555` | siva, V 67 % → 33 % | (0°, 0 %, 33 %) |
| tamni kristal | `#800068` | kristal, V 84 % → 50 % | (311°, 100 %, 50 %) |

Kad se menja samo V, sva tri broja se množe istim brojem:

- tamnosiva je siva puta 1/2: (170, 170, 170) · 1/2 = (85, 85, 85);
- tamni kristal je kristal puta 50/84 ≈ 0,595: (215, 0, 175) · 0,595 ≈ (128, 0, 104).

### Delovi i hijerarhija

```
poza
└── telo (plašt, noge, torzo)
    ├── glava (šlem, perjanica)      zglob: vrat N (57, 56)
    └── nadlaktica                   zglob: rame R (60, 62)
        └── podlaktica               zglob: lakat L (60, 82)
            └── mač                  zglob: šaka H (76, 82)
```

Objekat ima 5 delova, a ispod tela postoje 3 nivoa ugnežđavanja (nadlaktica → podlaktica → mač).

- **Bezijeove krive:** plašt, perjanica i šlem (komande `C` i `Q` u atributu `d`).
- **Naramenica:** to je krug sa centrom u ramenu. Zato izgleda isto pod svakim uglom i pokriva spoj ruke i tela.

### Poze

| Deo | 1. straža | 2. zamah | 3. doskok |
|---|---|---|---|
| cela poza | (0, 0) | pomeranje (120, 0) | pomeranje (240, 0) |
| telo | — | — | skaliranje 1,2 × 0,8 oko G (57, 132) |
| glava | — | −15° oko N | +15° oko N |
| nadlaktica | — | −150° oko R | −30° oko R |
| podlaktica | — | +90° oko L | +60° oko L |
| mač | — | — | +120° oko H |

U SVG-u y-osa raste nadole, pa pozitivan ugao izgleda kao okretanje u smeru kazaljke na satu (slajd 30).

**Rotacija u Inkscape-u:**

1. Deo se izabere u panelu *Layers and Objects* (Ctrl+Shift+L). Treba da bude izabrana cela grupa dela, a ne jedan oblik u njoj.
2. Još jednim klikom na izabrani deo pojave se strelice za rotaciju.
3. Krstić (centar rotacije) se prevuče na zglob.
4. Deo se okreće povlačenjem strelica uz Ctrl, u koracima od 15°. Svi uglovi u tabeli su deljivi sa 15.
5. Ugao se proveri u XML editoru (Ctrl+Shift+X), na primer `transform="rotate(-150,60,62)"`.

**Skaliranje oko tačke na tlu:** telu je u XML editoru upisano `transform="matrix(1.2,0,0,0.8,-11.4,26.4)"`. Poslednja dva broja dobijaju se iz P' = G + S(P − G):

- x' = 1,2x + 57 · (1 − 1,2) = 1,2x − 11,4;
- y' = 0,8y + 132 · (1 − 0,8) = 0,8y + 26,4.

## 2. Ručni račun: vrh mača u pozi 2

![Račun u dva koraka](slike/racun.png)

U osnovnoj pozi vrh mača je V = (76, 38). Koristi se formula sa slajda 33: P' = C + R(P − C).

Redosled je: prvo lakat, pa rame, pa pomeranje cele poze. Transformacija najdublje grupe se primenjuje prva, kao kod TRP na slajdu 36. Lakat L = (60, 82) je položaj lakta pre okretanja ramena.

**Korak 1: lakat, +90° oko L = (60, 82)**, uz cos 90° = 0 i sin 90° = 1:

- V − L = (76 − 60, 38 − 82) = (16, −44)
- x' = 16 · 0 − (−44) · 1 = 44
- y' = 16 · 1 + (−44) · 0 = 16
- V₁ = (60 + 44, 82 + 16) = **(104, 98)**

**Korak 2: rame, −150° oko R = (60, 62)**, uz cos(−150°) ≈ −0,866 i sin(−150°) = −0,5:

- V₁ − R = (104 − 60, 98 − 62) = (44, 36)
- x' = 44 · (−0,866) − 36 · (−0,5) = −38,104 + 18 = −20,104
- y' = 44 · (−0,5) + 36 · (−0,866) = −22 − 31,176 = −53,176
- V₂ = (60 − 20,104; 62 − 53,176) = **(39,896; 8,824)**

**Korak 3: pomeranje poze za (120, 0):**

- V = (159,896; 8,824) ≈ **(159,9; 8,8)**

**Inkscape:** u alatu za čvorove (N) izabran je čvor na vrhu sečiva. Polja u traci alata pokazuju X = 159,895 i Y = 8,823. Razlika u trećoj decimali dolazi od zaokruživanja cos 150° na 0,866.

**Provera redosleda:**

- Može i obrnuto, ali onda treba paziti na centar. Posle okretanja ramena lakat se pomeri na L' = (70; 44,68). Ako se zatim okreće oko L', dobija se isti rezultat.
- Ako se posle ramena okreće oko starog L = (60, 82), vrh završi u (187,2; 56,1), daleko od mača.

**Skaliranje u pozi 3**, po P' = G + S(P − G), uz G = (57, 132):

- Rame R = (60, 62) prelazi u (57 + 1,2 · 3; 132 + 0,8 · (−70)) = (60,6; 76). Posle pomeranja poze to je (300,6; 76).
- Vrh čizme (73, 132) prelazi u (76,2; 132). y ostaje 132, pa stopala ostaju na tlu. Zato se skalira oko tačke na tlu, a ne oko sredine lika.
- 1,2 · 0,8 = 0,96, pa je površina lika skoro ista: lik se spljošti, ali se ne smanji.

## 3. Sprite sheet

**Izvoz:** *File → Export* (Shift+Ctrl+E), oblast *Page*, 96 DPI. Dobija se slika 360 × 140 px: tri sličice 120 × 140 sa providnom pozadinom.

### Boje van palete

Paleta ima 8 boja, a izvezena slika ima:

- 765 različitih boja među neprovidnim pikselima;
- 1 478 poluprovidnih piksela;
- 2 735 neprovidnih piksela kojih nema u paleti, od ukupno 11 141 (oko 25 %).

Uzrok je antialiasing. Piksel na ivici koji je samo delimično pokriven oblikom dobija mešavinu dve boje, ili boje i providnosti. Najviše takvih piksela ima:

- na okrenutim delovima, jer im ivice nisu paralelne sa mrežom piksela;
- u pozi 3, jer skaliranje 0,8 stavlja ivice između piksela.

**Vraćanje u paletu (GIMP):**

1. Paleta se učita iz `kristalna-kula.gpl`: u panelu *Palettes* desni klik → *Import Palette*.
2. *Image → Mode → Indexed → Use custom palette*, izabere se paleta „Kristalna kula”.
3. Dithering: *None*, pa posebno *Floyd–Steinberg (normal)*.

Poluprovidni pikseli postaju potpuno providni ili potpuno neprovidni (prag 50 %).

![Isečak: izvoz, paleta bez ditheringa, paleta sa ditheringom](slike/isecak.png)

- **Bez ditheringa** svaki piksel dobija najbližu boju palete. Neke tamnosive međuboje postale su vinske, jer su u RGB-u bliže vinskoj nego crnoj ili tamnosivoj. Za (42, 42, 42) rastojanja su: do crne 72,7, do tamnosive 74,5, a do vinske samo 59,3. Zato se na ivicama sivih delova vide tamnocrvene tačke (184 piksela).
- **Sa ditheringom** (Floyd–Steinberg) greška svakog piksela se prenosi na susede. Na ivicama u pozi 3 (pojas, noge) zato se pojavljuje šara kao šahovnica. Ova verzija se od verzije bez ditheringa razlikuje u 664 piksela.
- **Izbor:** dithering pomaže kod prelaza (nebo, senke), a ovaj lik je od ravnih boja. Zato je bolja verzija bez ditheringa.
- **Bela linija na sečivu** široka je 1 px. U pozi 1 poravnata je sa pikselima i ostala je cela (21 piksel). U okrenutim pozama od nje je ostalo samo 13 piksela.

### Uvećanje 4×

1. Slika se prvo vrati u RGB (*Image → Mode → RGB*). U indeksiranoj slici mogu da postoje samo boje iz palete, pa glatko uvećanje ne bi moglo da napravi nove boje.
2. Zatim *Image → Scale Image* na 1440 × 560, jednom sa interpolacijom *None* (najbliži sused), jednom sa *Cubic* (bikubna).

![Uvećanje: najbliži sused i bikubna](slike/uvecanje.png)

- **Najbliži sused:** svaki piksel postaje kvadrat 4 × 4. Boje ostaju iste: 8 boja i providna.
- **Bikubna:** ivice su zamućene, a slika ima 11 329 različitih RGBA vrednosti. Paleta je izgubljena i vraćaju se poluprovidne ivice.

Za pixel art bira se najbliži sused. Igra može da čuva malu sliku i da je uvećava tek pri prikazu (u Unity-ju *Filter Mode: Point*, u Godot-u *Nearest*).

### Formati

Poredi se uvećana slika (najbliži sused): 1440 × 560 = 806 400 piksela. Bez kompresije bi zauzela:

- RGBA, 4 B po pikselu: 3 225 600 B;
- indeksi, 1 B po pikselu: 806 400 B, plus paleta.

| Format | Veličina | Različitih boja | Providnost |
|---|---|---|---|
| PNG (RGBA) | 11 369 B | 8 + providna | da |
| PNG (indeksirani) | 5 732 B | 8 + providna | da |
| JPEG, kvalitet 90 | 59 558 B | 8 901 | ne (bela pozadina) |
| WebP bez gubitaka | 2 524 B | 8 + providna | da |
| WebP sa gubicima, kvalitet 90 | 10 254 B | 2 140 | da |

![PNG, JPEG i WebP sa gubicima](slike/formati.png)

- **JPEG** daje najveći fajl. Izgubio je providnost, a zbog promena oko oštrih ivica ima skoro 9 000 različitih boja. JPEG je za fotografije, ne za sprite-ove.
- **WebP sa gubicima** čuva providnost, ali menja boje. Fajl je manji od JPEG-a i od RGBA PNG-a, ali veći od indeksiranog PNG-a i WebP-a bez gubitaka.
- **Bez gubitaka** (PNG, WebP) ostaju tačno boje iz palete. Najmanji je WebP bez gubitaka. Indeksirani PNG je dvaput manji od RGBA PNG-a, jer za svaki piksel čuva jedan indeks umesto četiri broja (slajd 20).
- **Paleta i veličina:** već na originalnoj veličini vraćanje u paletu smanjilo je PNG sa 14 831 B na 3 098 B.

**Za igru:** sprite sheet od 360 × 140 px, kao indeksirani PNG ili WebP bez gubitaka, sa uvećanjem metodom najbližeg suseda u samoj igri.
