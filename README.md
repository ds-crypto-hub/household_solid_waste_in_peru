# Predviđanje godišnje količine otpada iz domaćinstava u distriktima Perua

Projekat 1 iz predmeta Mašinsko učenje. Regresioni problem na Kaggle skupu iz kategorije „Cities and Urban Areas".

Autor: Danica Stojanović

## Problem

Predviđamo **godišnju količinu kućnog čvrstog otpada (u tonama)** za jedan okrug u jednoj godini.

- **Instanca:** jedan okrug (`UBIGEO`) u jednoj godini (`PERIODO`), 2014–2021.
- **Cilj:** `QRESIDUOS_DOM` (tone godišnje).
- **Ulazi (poznati u trenutku predviđanja):** `POB_URBANA`, `POB_RURAL`, `PERIODO`, `REG_NAT`, `DEPARTAMENTO`.
- **Podela:** vremenska. Trening je 2014–2020, a test 2021 (ne koristi se do konačnog poređenja). Validacija su 4 podele sa proširivim trening prozorom (trening do 2016 → validacija 2017, ..., trening do 2019 → validacija 2020).
- **Glavna metrika:** MAE (u tonama). Pored nje se prate RMSE i tipična relativna greška.

## Podaci

- **Izvor:** SIGERSOL (sistem za upravljanje čvrstim otpadom), koji vodi Ministarstvo životne sredine Perua (MINAM). Skup je preuzet sa Kaggle-a: https://www.kaggle.com/datasets/edsonmarin/household-solid-waste-in-peru
- **Fajl:** `data/Annual generation of household solid waste.csv` (14 978 redova, 12 kolona; separator `;`, kodiranje latin-1, decimalni zarez). Originalni fajl nije menjan.
- U skupu nema kolone sa količinom po stanovniku. Cilj se ponaša kao količina po stanovniku × urbana populacija; to je zaključak iz ponašanja podataka, a ne iz dokumentacije skupa, i uzet je u obzir pri definisanju problema.

## Metode

Baseline-ovi (medijana, domenski i pravilo sa prošlogodišnjom količinom po stanovniku), Ridge, Random Forest, Gradient Boosting, stacking sa predviđanjima van uzorka, podešavanje hiperparametara (GridSearchCV na vremenskim podelama), smanjenje broja kolona (izbor atributa i PCA), konačno poređenje dva modela na testu sa 95% intervalom pouzdanosti (upareni bootstrap), permutaciona važnost i analiza reziduala. Priprema podataka (skaliranje, one-hot, izbor atributa, PCA) je uvek unutar Pipeline-a, pa se uči samo na trening delu.

## Rezultati

MAE je prosek preko 4 validacione godine, odnosno vrednost na testu (2021).

<div align="center">

| Model | MAE validacija(t) | Rel. greška valid.(%) | MAE test(t) | Rel. greška test(%) |
|---|---|---|---|---|
| Baseline: medijana | 2730.9 | 87.9 | 2954.8 | 90.0 |
| Baseline: domenski | 708.5 | 8,2 | 874.3 | 10.4 |
| Baseline: pravilo (prošla godina) | 160.8 | 1.5 | 206.5 | 0.7 |
| Ridge | 524.8 | 61.4 | – | – |
| Random Forest (podrazumevani) | 326.9 | 4.3 | – | – |
| Gradient Boosting (podrazumevani) | 384.4 | 16.8 | – | – |
| **Random Forest (podešen)** | **302.7** | **5.4** | **315.3** | **7.1** |
| Gradient Boosting (podešen) | 333.5 | 6.2 | 337.8 | 7.9 |
| Stacking (RF + GB) | 306.2 | 7.1 | – | – |

</div>

Boldiran je najbolji model mašinskog učenja. Pravilo „količina po stanovniku iz prošle godine × nova populacija" nije model mašinskog učenja, već baseline koji koristi istoriju okruga, i ima manju grešku od svih modela.

Glavni zaključci:

- Najbolji model mašinskog učenja je podešeni Random Forest (MAE 315.3t na testu), prema 874.3t kod domenskog baseline-a.
- Razlika između Random Foresta i Gradient Boostinga nije statistički značajna (razlika 22.5t, 95% interval [−13.8; 60.7]).
- Stacking, izbor atributa i PCA ne poboljšavaju tačnost, pa konačni modeli koriste svih 31 pripremljenu kolonu.
- Najveće greške su u velikim okruzima (432 okruga sa 1000t i više nose 91.4% ukupne greške Random Foresta). Potiču od promena količine po stanovniku koje nisu među ulazima modela i od okruga čija se stabilna količina po stanovniku razlikuje od one koju model izvodi iz ulaza.
- Jednostavno pravilo sa istorijom okruga ima MAE 206.5t na testu, dakle manju grešku od svih testiranih modela. Glavno ograničenje je što ulazi modela ne sadrže istoriju okruga; dalji rad je dodavanje količine po stanovniku iz prethodne godine kao ulaza.

Detaljna diskusija je u poslednjem odeljku notebook-a.

## Pokretanje

Potrebni su Python 3 i VS Code sa ekstenzijama Python i Jupyter. U terminalu (Windows) u glavnom folderu projekta:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Zatim otvori `notebooks/household_waste_prediction.ipynb` u VS Code-u, izaberi kernel iz foldera `.venv` i pokreni **Run All**. Sve ćelije se izvršavaju redom, a podaci se učitavaju relativnom putanjom iz foldera `data`.

Trajanje izvršavanja: 11 minuta. Najduže traju eksperimenti sa ulaznim kolonama, konkretno sa `UBIGEO` i PCA u Pipeline-u kod Gradient Boosting-a.

Napomena: Slučajnost je fiksirana (`random_state=42`), ali se Random Forest rezultati mogu razlikovati u poslednjoj cifri na drugom računaru ili sa drugim verzijama paketa. Zaključci se ne menjaju.

## Struktura repozitorijuma

```
data/        CSV sa podacima (original, nepromenjen)
notebooks/   household_waste_prediction.ipynb (ceo postupak, kod i diskusija)
README.md
requirements.txt
```