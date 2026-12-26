# VITS za srpski jezik - notebookovi za master rad

Fine-tuning VITS modela za sintezu srpskog govora, polazeći od poljskog modela `facebook/mms-tts-pol`, i evaluacija svih dobijenih modela.

Šta radi koji notebook i glavni rezultati: [00_OBJASNJENJE_notebookova.md](00_OBJASNJENJE_notebookova.md)

## Šta je neophodno za pokretanje

Notebookovi su pisani za **Kaggle** i koriste Kaggle putanje (`/kaggle/input`, `/kaggle/working`).

| Potrebno | Za šta |
|---|---|
| Kaggle nalog sa uključenim GPU-om (korišćen je T4) i internetom | svi notebookovi |
| Kaggle dataset `milospunosevac/srpski-vits-dataset` | trening (01-06), 10, 11, 12 |
| Hugging Face token, sačuvan kao Kaggle secret `HF_TOKEN` | 01-08, 12 |
| Izlaz notebooka 08, dodat kao Input | 09, 10 |

### 1. Dataset na Kaggle-u

U notebooku izabrati **Add Input** i dodati `milospunosevac/srpski-vits-dataset`. Dataset trenutno nije javno dostupan, pa za drugi nalog vlasnik mora da odobri pristup.

Koriste se dve verzije podataka:

| Verzija | Putanja | Notebookovi |
|---|---|---|
| Originalna | `/kaggle/input/datasets/milospunosevac/srpski-vits-dataset/srpski_vits_dataset` | 01, 02, 03, 05, 10 |
| Očišćena (isečen šum na ivicama) | `/kaggle/input/datasets/milospunosevac/srpski-vits-dataset/kaggle/working/srpski_vits_dataset_isecen_sum` | 04, 06, 11, 12 |

Ako se javi `Directory ... not found`, proveriti da li dodata verzija dataseta sadrži traženi folder. U novijoj verziji originalni folder nije pronađen, pa je za 01, 02, 03, 05 i 10 možda potrebno izabrati stariju.

FLEURS (`google/fleurs`, `sr_rs`) se preuzima automatski.

### 2. Hugging Face token

1. Na Hugging Face-u otvoriti **Settings → Access Tokens** i napraviti token:
   - **Write** za trening (01-06), jer se model šalje na Hub
   - **Read** je dovoljan za evaluaciju i slike (07, 08, 12)
2. U Kaggle notebooku otvoriti **Add-ons → Secrets**.
3. Dodati secret sa nazivom tačno `HF_TOKEN` i uključiti ga za taj notebook.

Token se nikada ne upisuje u kod i ne šalje na GitHub.

**Trening sa drugog naloga:** promeniti `hub_model_id` u konfiguraciji (u 01 naziv u `push_to_hub`) na svoj repozitorijum, inače slanje modela neće uspeti. U notebooku 04 zadnja ćelija samo ispisuje grane probnog repozitorijuma i može da se preskoči.

### 3. Modeli

| Model | Hugging Face repozitorijum |
|---|---|
| `baseline`, `B_translit` | `facebook/mms-tts-pol` |
| `v1` | `punosevacm/srpski-vits-finetuned` (nije javan) |
| `v2` | `punosevacm/srpski-vits-finetuned-v2` |
| `v3_init` | `punosevacm/srpski-vits-finetuned-v3-init` |
| `v3_cist` | `punosevacm/srpski-vits-finetuned-v3-cist` |
| `D_translit_finetuned` | `punosevacm/srpski-vits-finetuned-translit-d` |
| `D_cist` | `punosevacm/srpski-vits-finetuned-translit-d-cist` |
| multispeaker (samo 10) | `punosevacm/srpski-vits-finetuned-multispeaker-v3init` |

Notebook 08 učitava i `v1`, pa token mora da pripada nalogu koji ima pristup tom repozitorijumu. Whisper large-v3 i UTMOS22 se preuzimaju automatski.

### 4. Biblioteke

Instaliraju se u prvoj ćeliji. Najvažnija je verzija `transformers==4.36.2`. Trening koristi [ylacombe/finetune-hf-vits](https://github.com/ylacombe/finetune-hf-vits), koji notebook sam klonira.

## Redosled pokretanja

1. **Trening:** 01-06, svaki posebno. Sačuvani treninzi su trajali oko 2 sata.
2. **Kriva učenja:** 07, posle 04 jer koristi njegove checkpointe.
3. **Evaluacija:** 08, pa 09 sa izlazom notebooka 08 kao Input.
4. **Referentne mere i slike:** 11 i 12b.

Notebookovi se pokreću preko **Save Version → Save & Run All (Commit)**. Pošto su modeli već na Hub-u, za evaluaciju nije potrebno ponavljati trening.

U 09 i 10 je putanja do rezultata upisana u promenljivu `ROOT` (`/kaggle/input/notebooks/milospunosevac/evaluacija-sa-v3/evaluacija`). Ako se notebook 08 sačuva pod drugim imenom ili nalogom, treba je izmeniti.

## Poznata ograničenja

- **10** ima pogrešne F0 vrednosti. Ispravljena kopija je **10b**, još nije pokrenuta.
- **12** nema sliku 7.1. Izmena je u **12b**, još nije pokrenut.
- Notebookovi 09 i 10 imaju oko 30 MB zbog ugrađenog zvuka, pa ih GitHub možda neće prikazati.
