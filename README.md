# Do Nutrition Labels Show the Right Information?

**Authors:** Andrew Kozlevcar, Naman Patel, Asif Mohammadi, Ryan Fryer, Theodore (TJ) Smith, Tamiru Workneh

DS 6021 final project. We use NHANES 2017–2018 to test whether the 13 nutrients on the FDA Nutrition Facts label are the right 13 for predicting a health outcome (waist-to-height ratio), and whether a more accessible or a more informative label of the same size does better.

- Project updates: https://docs.google.com/document/d/1-J-k8PDvO7hYxooZr8Si403sg_9ENZJX7bt5ec4qVgc/edit?tab=t.0
- Slides:[ https://docs.google.com/presentation/d/1P6fpK7wTi9Rtvl9S8S-zK26FOtCJvF5Lr7d4W4ak5rA/edit?usp=sharing](https://docs.google.com/presentation/d/1ICV5Out0xENnHh3UpBSNHuSarOPKzSh_/edit?slide=id.p12#slide=id.p12)

## Repository layout

```
ModelingFP/
├── data/
│   ├── raw/2017_2018/      unmodified NHANES and USDA source files (+ README_raw_data.md)
│   ├── raw_csv/2017_2018/  the same raw files saved as CSV
│   ├── processed/          outputs of notebook 01 (analytic cohort, exclusion cascade, food tables, costs)
│   └── data_dictionary/    variable descriptions for the processed data
├── notebooks/
│   ├── 01_cleaning_combining.ipynb
│   ├── 02_eda.ipynb
│   └── 03_modeling.ipynb
├── features.py                    feature lists (pool, FDA label, heuristic) and derived features
├── environment.yml                conda environment
├── RethinkingNutritionLabel.pdf   final presentation slides
├── Dashboard.md                   links to the interactive dashboard and its repo
└── AI_Use_Log.md                  record of AI assistance
```

## Getting the data

**All data is already in this repository.** NHANES and the USDA databases are public, free and need no account or data-use agreement, so the raw files are committed under `data/raw/2017_2018/`. If you clone the repo, you can skip this section and go straight to [Running the analysis](#running-the-analysis).

To download the raw files yourself (for example, to verify them or to rebuild `data/raw/` from scratch), follow the steps below and save every file in `data/raw/2017_2018/` with the filenames shown. Notebook 01 looks files up by these names.

### 1. NHANES 2017–2018 (CDC)

NHANES is run by the CDC's National Center for Health Statistics. The 2017–2018 cycle page is https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2017, with files grouped under Demographics, Dietary, Examination, Laboratory and Questionnaire data.

Each file can also be downloaded directly from:

```
https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/<FILE>.xpt
```

Replace `.xpt` with `.htm` for the file's documentation (variables, codes and eligibility).

| File | Component | Contents used |
|---|---|---|
| `DEMO_J.xpt` | Demographics | Age, sex, race/ethnicity, education, income-to-poverty ratio, pregnancy |
| `DR1IFF_J.xpt` | Dietary | Individual foods, recall day 1 |
| `DR2IFF_J.xpt` | Dietary | Individual foods, recall day 2 |
| `DR1TOT_J.xpt` | Dietary | Total nutrient intakes, day 1 (used to validate summed foods) |
| `DRXFCD_J.xpt` | Dietary | Food code descriptions |
| `BMX_J.xpt` | Examination | Waist circumference, height, BMI |
| `BPX_J.xpt` | Examination | Blood pressure |
| `GHB_J.xpt` | Laboratory | HbA1c |
| `HDL_J.xpt` | Laboratory | HDL cholesterol |
| `TCHOL_J.xpt` | Laboratory | Total cholesterol |
| `HSCRP_J.xpt` | Laboratory | High-sensitivity C-reactive protein |
| `DIQ_J.xpt` | Questionnaire | Diabetes diagnosis and medication (exclusions) |
| `SMQ_J.xpt` | Questionnaire | Smoking |
| `PAQ_J.xpt` | Questionnaire | Physical activity |
| `FSQ_J.xpt` | Questionnaire | Household food security |

### 2. USDA Food Patterns Equivalents Database (FPED) 2017–2018

Download from the USDA Food Surveys Research Group FPED page: https://www.ars.usda.gov/northeast-area/beltsville-md-bhnrc/beltsville-human-nutrition-research-center/food-surveys-research-group/docs/fped-databases/ (section "FPED 2017-2018").

| File | Download item on the page |
|---|---|
| `FPED_1718.xls` | Food Patterns Equivalents Database per 100 grams of FNDDS 2017-2018 foods |
| `fped_dr1tot_1718.sas7bdat`, `fped_dr2tot_1718.sas7bdat` | Food Patterns equivalents for foods in the WWEIA, NHANES 2017-2018 (day 1 and day 2 totals) |

The intake files come as self-extracting `.exe` archives. On macOS or Linux, open them with 7-Zip (`7z x file.exe`) or The Unarchiver instead of running them.

### 3. USDA FNDDS Flavonoid Database 2017–2018

Download from the FNDDS Flavonoid Database page: https://www.ars.usda.gov/northeast-area/beltsville-md-bhnrc/beltsville-human-nutrition-research-center/food-surveys-research-group/docs/fndds-flavonoid-database/ (section "2017-2018").

| File | Contents |
|---|---|
| `flavval.sas7bdat` | Flavonoid values per food code |
| `flavdesc.sas7bdat` | Flavonoid names and nutrient numbers |
| `mainfooddesc.sas7bdat` | Food code descriptions |
| `flav_dr1tot_1718.sas7bdat`, `flav_dr2tot_1718.sas7bdat` | Daily flavonoid intake totals for NHANES participants, days 1 and 2 |
| `FlavonoidDB_documentation_1718.pdf` | Documentation |

These also come as `.exe` archives; extract them the same way as the FPED files.

### 4. USDA FNDDS 2017–2018 "At A Glance" spreadsheets

Download from the FNDDS Download Databases page: https://www.ars.usda.gov/Services/docs.htm?docid=12068 (section "Applied to WWEIA, NHANES 2017-2018", FNDDS At A Glance). Save them with these names:

- `2017-2018 FNDDS At A Glance - FNDDS Ingredients.xlsx`
- `2017-2018 FNDDS At A Glance - FNDDS Nutrient Values.xlsx`
- `2017-2018 FNDDS At A Glance - Ingredient Nutrient Values.xlsx`

### Notes on the raw files

- `SEQN` is the participant ID and the merge key for every participant-level file.
- The `_J` suffix marks the 2017–2018 cycle.
- `.xpt` and `.sas7bdat` files load with `pandas.read_sas`. Notebook 01 handles column casing, integer `SEQN`, and SAS near-zero values.
- `data/raw/2017_2018/README_raw_data.md` describes every file and the variables we use.

## Running the analysis

1. **Create the environment**

   ```bash
   conda env create -f environment.yml
   conda activate ModelingFP
   ```

   Notebook 01 reads `.xls` and `.xlsx` files, which pandas needs extra packages for. If you get an import error, install them:

   ```bash
   conda install xlrd openpyxl
   ```

   If `conda env create` complains about the `prefix:` line in `environment.yml`, delete that line and try again.

2. **Run the notebooks in order** from the repository root or from `notebooks/`. The first cell of each notebook sets the working directory to the repository root, so paths resolve either way.

   | Notebook | What it does | Main outputs |
   |---|---|---|
   | `01_cleaning_combining.ipynb` | Reads the raw files, builds per-person diets from both recall days, merges demographics, exams and labs, and applies exclusions | `data/processed/analytic_cohort.csv`, `exclusion_cascade.csv`, food tables |
   | `02_eda.ipynb` | Missingness, distributions, collinearity, outcome choice, diet–outcome associations and clustering | Figures only |
   | `03_modeling.ipynb` | Size curve, cost-weighted lasso frontier, coefficient summaries and subgroup (conditional) analysis | Figures and tables |

   The processed files are already committed, so you can run 02 and 03 without rerunning 01.

## Citation for the data

- Centers for Disease Control and Prevention, National Center for Health Statistics. National Health and Nutrition Examination Survey Data, 2017–2018. Hyattsville, MD: U.S. Department of Health and Human Services.
- Bowman SA, Clemens JC, Friday JE, Moshfegh AJ. Food Patterns Equivalents Database 2017–2018: Methodology and User Guide. USDA Agricultural Research Service, Food Surveys Research Group; 2020.
- USDA Agricultural Research Service. USDA Food and Nutrient Database for Dietary Studies 2017–2018, and the FNDDS Flavonoid Database 2017–2018. Food Surveys Research Group.
