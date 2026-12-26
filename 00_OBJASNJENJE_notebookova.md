# Objašnjenje notebookova za master rad

Tema: fine-tuning VITS modela za sintezu srpskog govora, polazeći od poljskog modela `facebook/mms-tts-pol`.

## Pregled

| Br. | Notebook | Ukratko |
|---|---|---|
| 01 | `01_trening_v1_bez_prosirenja_vokabulara_rekonstrukcija` | Prvi trening, bez slova č, š, ž, đ, v u vokabularu |
| 02 | `02_trening_v2_prosiren_vokabular` | Dodata slova koja nedostaju |
| 03 | `03_trening_v3_init_informisana_inicijalizacija` | Kao v2, ali nova slova kreću od sličnih postojećih |
| 04 | `04_trening_v3_cist_ociscen_dataset` | Kao v3_init, na očišćenom datasetu |
| 05 | `05_trening_D_transliteracija` | Srpski tekst prebačen u poljsku ortografiju |
| 06 | `06_trening_D_cist_transliteracija_ociscen_dataset` | Kao D, na očišćenom datasetu |
| 07 | `07_kriva_ucenja_v3_cist_po_checkpointima` | Kako se v3_cist menja tokom treninga |
| 08 | `08_evaluacija_svih_modela_CER_WER` | Razumljivost svih modela |
| 09 | `09_evaluacija_svih_modela_UTMOS_i_F0` | Prirodnost i visina glasa (F0) svih modela |
| 10 | `10_UTMOS_dodatna_analiza_multispeaker_i_F0` | Starija UTMOS verzija sa dodatnim analizama |
| 10b | `10b_UTMOS_dodatna_analiza_multispeaker_i_F0_ispravljen_F0` | Kopija 10 sa ispravljenim F0, treba je pokrenuti |
| 11 | `11_referentne_mere_trening_snimci_klaster2` | Iste mere na pravim trening snimcima |
| 12 | `12_slike_za_master_rad` | Slike za tekst rada, bez slike 7.1 |
| 12b | `12b_slike_za_master_rad_ispravka_slike_7_1` | Kasnija verzija sa izmenom za sliku 7.1, treba je pokrenuti |

## Modeli koji se porede

| Naziv u rezultatima | Šta je | Notebook |
|---|---|---|
| `baseline` | Originalni poljski model, srpski tekst bez izmena | nema treninga |
| `B_translit` | Originalni poljski model, tekst transliterisan u poljsku ortografiju | nema treninga |
| `v1` | Fine-tuning bez proširenja vokabulara | 01 |
| `v2` | Fine-tuning sa proširenim vokabularom | 02 |
| `v3_init` | v2 sa informisanom inicijalizacijom | 03 |
| `v3_cist` | v3_init na očišćenom datasetu | 04 |
| `D_translit_finetuned` | Fine-tuning na transliterisanom tekstu | 05 |
| `D_cist` | D na očišćenom datasetu | 06 |

Zajedničko za sve treninge: 200 epoha, learning rate 2e-5, seed 456, govornik iz klastera 2 (457 snimaka).
"Očišćen dataset" je verzija kojoj je isečen šum na ivicama snimaka (`srpski_vits_dataset_isecen_sum`).

## Mere

- **CER / WER**: udeo pogrešnih slova / reči kada Whisper large-v3 prepoznaje generisani govor. Manje je bolje.
- **UTMOS**: automatska procena prirodnosti, skala 1 do 5. Više je bolje. "Pun" je ceo klip, "isečen" je samo govorni deo.
- **F0**: osnovna frekvencija, odnosno visina glasa u Hz.

## Trening

### 01 - v1 (rekonstrukcija)
- **Original:** `srpski_vits_v1_finetuning_rekonstruisano.ipynb`, 2026-09-21
- Naknadno sastavljen zapis prvog treninga. Slova v, č, š, ž i đ nisu bila u vokabularu, pa su se tiho brisala iz teksta.
- Prema napomeni u notebooku, WER je posle treninga bio lošiji (0,744) nego kod baznog modela (0,591). To je motivisalo v2.
- Nema sačuvanih izlaza, samo kod i objašnjenja.

### 02 - v2
- **Original:** `srpski_vits_v2_finetuning.ipynb`, 2026-09-20
- Vokabular je proširen slovima koja nedostaju. Njihovi embedding redovi kreću od nasumičnih vrednosti.
- **Model na Hub-u:** `srpski-vits-finetuned-v2`
- Nema sačuvanih izlaza.

### 03 - v3_init
- **Original:** `modelv3-2.ipynb`, 2026-10-18 (trening završen 2026-09-28)
- Jedina razlika u odnosu na v2: novi redovi se kopiraju od osnovnog slova (č iz c, š iz s, ž iz z, đ iz d, v iz w), uz mali šum.
- **Model na Hub-u:** `srpski-vits-finetuned-v3-init`
- Isti kod je pokrenut dva puta 28. 9. i oba puta je slao model na isti repozitorijum. Ovo je kasnije pokretanje, a ranije je u `starije_verzije`.

### 04 - v3_cist
- **Original:** `v3-cist.ipynb`, 2026-11-04
- Isti postupak kao v3_init, na očišćenom datasetu. Čuva i checkpointe na svakih 500 koraka, koje koristi notebook 07.
- **Model na Hub-u:** `srpski-vits-finetuned-v3-cist`
- Uvodni i završni tekst u notebooku su ostali od v3_init i pominju stari repozitorijum. Merodavna je konfiguracija u kodu.

### 05 - D
- **Original:** `model-d.ipynb`, 2026-10-17 (trening završen 2026-09-22)
- Vokabular se ne menja. Tekst se prilagođava modelu: v→w, š→sz, č→cz, ž→ż, đ→dź, nj→ń, dž→dż.
- I pri generisanju tekst mora prvo da se transliteriše.
- **Model na Hub-u:** `srpski-vits-finetuned-translit-d`

### 06 - D_cist
- **Original:** `model-d-sa-novim-datasetom.ipynb`, 2026-11-18 (trening završen 2026-10-17)
- Isti postupak kao D, na očišćenom datasetu.
- **Model na Hub-u:** `srpski-vits-finetuned-translit-d-cist`
- I ovde je završni tekst ostao od prethodne verzije i pominje stari repozitorijum.

## Evaluacija

### 07 - Kriva učenja za v3_cist
- **Original:** `kriveucenjabolji.ipynb`, 2026-12-09
- Meri CER i UTMOS za 11 checkpointa (500 do 5500 koraka) i finalni model, i crta grafikon po epohama.
- CER pada sa 0,571 (korak 500) na 0,363 (korak 5000), a finalni model ima 0,383.
- Ovo je prosek na prirodnom govoru i brzalicama, pa se ne poredi direktno sa tabelom ispod.

### 08 - CER i WER svih modela
- **Original:** `evaluacija-sa-v3-3.ipynb`, 2026-11-11
- Generiše govor za tri test skupa (prirodan govor, brzalice, palatalizacija) sa 5 seed-ova po rečenici i računa CER, WER i akustičke mere.
- Razlike između modela proverava uparenim bootstrapom i Holm korekcijom.
- Uvodni tekst pominje šest modela, ali kod poredi svih osam.

### 09 - UTMOS i F0 svih modela
- **Original:** `nova-verzija-f0.ipynb`, 2026-12-26
- Ponovo pokrenuta verzija sa ispravljenim računanjem F0. Zamenjuje `utmos-mera-sa-v3-6.ipynb`. UTMOS i CER rezultati po modelima su isti kao ranije.
- Čita `.wav` fajlove iz notebooka 08, pa se pokreće posle njega. Sadrži istu statističku proveru i poređenje razumljivosti sa prirodnošću.

Rezultati na prirodnom govoru (iz notebooka 09):

| Model | CER | UTMOS (isečen) |
|---|---|---|
| Ljudski govor (FLEURS) | 0,032 | 2,549 |
| `B_translit` | 0,113 | 3,495 |
| `D_translit_finetuned` | 0,171 | 1,887 |
| `baseline` | 0,177 | 3,535 |
| `D_cist` | 0,183 | 1,949 |
| `v3_cist` | 0,216 | 1,965 |
| `v3_init` | 0,220 | 1,836 |
| `v1` | 0,341 | 1,950 |
| `v2` | 0,615 | 1,613 |

Medijana F0 iz notebooka 09. Za modele je izmerena na samo jednoj rečenici (prirodan govor, prva rečenica, seed 0); za poređenje modela na više rečenica koristiti sliku 7.3 iz notebooka 12.

| Model | F0 (Hz) |
|---|---|
| `baseline` | 120,0 |
| `B_translit` | 113,9 |
| `v1` | 160,1 |
| `v2` | 163,9 |
| `v3_init` | 162,9 |
| `v3_cist` | 162,0 |
| `D_translit_finetuned` | 147,7 |
| `D_cist` | 163,9 |

Ljudski FLEURS snimci (25 rečenica): medijana 119,3 Hz, opseg 85,3 do 152,9 Hz. Svih 25 je ispod granice od 180 Hz, dok je ranije zbog greške 2 bilo iznad.

### 10 - Dodatna UTMOS analiza
- **Original:** `utmos-mera-sa-v3-3.ipynb`, 2026-10-18
- Starija verzija notebooka 09, bez modela v3_cist i D_cist.
- Zadržana je jer jedina ima sačuvane rezultate za multispeaker model (audio primeri) i za neočišćene snimke trening govornika (UTMOS 2,226, prosek samo prvih 10 snimaka).
- Poslednja ćelija, F0 kontura, prekinuta je greškom `IndexError`.

### 11 - Referentne mere
- **Original:** `referencaklastera2.ipynb`, 2026-12-11
- Iste mere na 457 očišćenih snimaka na kojima je model treniran. Pokazuje šta je realna gornja granica za taj glas.
- CER 0,025, UTMOS 2,300 (isečen), medijana F0 169,6 Hz.

### 12 - Slike za rad
- **Original:** `slikemaster.ipynb`, 2026-12-12
- 4.1 t-SNE embedding-a govornika po klasterima, 6.2 mel-spektrogrami, 7.2 talasni oblici, 7.3 raspodela F0 po modelu.
- Slika 7.1 (šum na ivicama snimka) nije napravljena, vidi ispod.

## Na šta treba obratiti pažnju

1. **F0 vrednosti u notebooku 10 su previsoke oko 1,38 puta.** Zvuk je učitan na 16000 Hz, ali funkciji `librosa.pyin` nije prosleđeno `sr`, pa ona računa sa podrazumevanih 22050 Hz. Ista greška postoji u svim starijim UTMOS verzijama koje računaju F0. Za rad koristiti F0 iz notebookova 09, 11 i 12.
   - **Notebook 09 je ispravljen i ponovo pokrenut** (2026-12-26).
   - **Notebook 10b** je kopija 10 sa dodatim `sr=sr`, ali još nije pokrenut. Izlazi ispravljenih ćelija su obrisani, a ostali su iz starog pokretanja.
   - **Pre pokretanja 10b:** potreban je neočišćen dataset (`srpski_vits_dataset`), koji u verziji od 2026-11-04 nije pronađen. Poslednja ćelija će i dalje pasti sa `IndexError` ako u tabeli nema modela `multispeaker_v3init`.
2. **Slika 7.1 nedostaje u notebooku 12.** Ćelija je pukla sa `AttributeError`. Notebook 12b (original `slike_za_rad-2.ipynb`, 2026-12-12 15:41) razlikuje se samo po izmeni na tom mestu. Nema sačuvanih izlaza, pa izmena nije potvrđena dok se ne pokrene.

## Podfolder `starije_verzije`

Jedanaest ranijih verzija, pod originalnim nazivima i sa datumom izmene:

| Fajlovi | Novija verzija |
|---|---|
| `modelv3` | 03 |
| `kriva_ucenja_v3_cist` (isti kod, bez izlaza), `srpski-vits-kriva-ucenja-checkpointi` i `-2` (29 umesto 28 koraka po epohi) | 07 |
| `evaluacija-sa-v3` i `-2` (bez v3_cist i D_cist) | 08 |
| `utmos-mera-sa-v3`, `-2`, `-4`, `-5` i `-6` (pogrešan F0) | 09 |

Originali svih notebookova su i dalje u folderu Downloads.
