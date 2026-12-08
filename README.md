# Projekat 1: tip naselja iz lokalne infrastrukture (BharatPOI)

> **Status: u izradi.** Urađeni su koraci 1-3 zadatka: definisanje problema, podela podataka i
> eksplorativna analiza sa proverom curenja podataka i pripremom. Izbor metrike i modela,
> ansambli, redukcija dimenzionalnosti, završna evaluacija i interpretacija slede u narednim
> fazama (plan je na kraju notebook-a).

Višeklasna klasifikacija koja za tačku interesa u Indiji procenjuje tip naselja (`urban_class`:
`urban`, `peri_urban`, `semi_urban`, `rural`) **samo iz lokalne infrastrukture**: udaljenosti do
servisa i gustine tačaka interesa u okolini.

- **Podaci:** [BharatPOI: India Places Intelligence Dataset](https://www.kaggle.com/datasets/mansiaggarwal88/bharatpoi-india-places-intelligence-dataset) (Kaggle, OpenStreetMap, ODbL 1.0), fajl `bharatpoi.csv`
- **Primer:** jedna tačka interesa; nasumični uzorak od 150.000 od 509.139 tačaka
- **Podela:** test skup od 20% gradova (`GroupShuffleSplit` po `nearest_major_city`), validacija `StratifiedGroupKFold` po istoj koloni

## Curenje podataka

`urban_class` je determinističko pravilo nad `nearest_city_km` i `nearest_town_km`
(slaganje 100%), pa su te kolone izbačene. Izbačeni su i atributi izračunati na celom skupu
(`*_score`, `state_percentile_*`, `*_frequency`) i geografski identifikatori, a podela i
validacija su grupne po gradu. Sva priprema je u `Pipeline`-u. Objašnjenja i provere su u
odeljcima 1 i 3.6 notebook-a.

| Postavka validacije (HistGradientBoosting, 5 grupnih podela) | macro-F1 |
|---|---:|
| Ispravno: grupna validacija po gradu | 0,588 |
| Nasumična validacija | 0,862 |
| Grupna + koordinate | 0,615 |
| Grupna + kolone koje definišu cilj | 0,996 |

Ceo postupak i obrazloženja su u [`proj1v2.ipynb`](proj1v2.ipynb).

## Pokretanje

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# preuzeti bharatpoi.csv u ovaj folder, npr. (potreban Kaggle API ključ):
kaggle datasets download mansiaggarwal88/bharatpoi-india-places-intelligence-dataset -f bharatpoi.csv --unzip
jupyter nbconvert --to notebook --execute --inplace proj1v2.ipynb   # ili Run All u Jupyter-u
```

- Podaci se očekuju u `bharatpoi.csv` pored notebook-a. Druga putanja se zadaje promenljivom
  okruženja `BHARATPOI_PATH`. CSV (216 MB) nije u repozitorijumu (`.gitignore`).
- Broj paralelnih procesa zadaje promenljiva `N_JOBS` (podrazumevano 4). Izvršavanje traje oko
  2 minuta.
- Svi slučajni postupci koriste `RANDOM_STATE = 42`, pa se rezultati ponavljaju.
- Korišćene verzije biblioteka su u `requirements.txt` (Python 3.14).
- `proj1.ipynb` je nedovršena verzija ranije teme (cene stanova u evropskim gradovima) i nije deo
  ovog projekta.
