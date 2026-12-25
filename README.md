# **sdv-racing-data-repository** <a href='https://py.sportsdataverse.org'><img alt="sportsdataverse-py logo" src='https://raw.githubusercontent.com/sportsdataverse/sportsdataverse-py/main/docs/static/img/sdv-py-logo.png' align="right" width="20%" min-width="100px"/></a>

**NASCAR, IndyCar and other racing schedules and results as CSV files, from 1905 to spring 2024.**

<!-- badges: start -->

[![Racing Reference](https://img.shields.io/github/actions/workflow/status/sportsdataverse/sdv-racing-data-repository/update_racing_reference.yml?branch=main&label=Racing%20Reference&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/sdv-racing-data-repository/actions/workflows/update_racing_reference.yml?query=branch%3Amain)
[![NASCAR](https://img.shields.io/github/actions/workflow/status/sportsdataverse/sdv-racing-data-repository/weekly_nascar_update.yml?branch=main&label=NASCAR&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/sdv-racing-data-repository/actions/workflows/weekly_nascar_update.yml?query=branch%3Amain)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg?style=for-the-badge)](https://github.com/sportsdataverse/sdv-racing-data-repository/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/sportsdataverse/sdv-racing-data-repository?style=for-the-badge)](https://github.com/sportsdataverse/sdv-racing-data-repository/graphs/contributors)
[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/sdv-racing-data-repository?logo=github&style=for-the-badge)](https://github.com/sportsdataverse/sdv-racing-data-repository)
[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

<!-- badges: end -->

This repository holds motorsport data as plain CSV files from two sources: NASCAR's own feed (`cf.nascar.com`), with
lap times, pit stops and stage results, and [Racing Reference](https://www.racing-reference.info), with schedules and
results for about 30 series.

**The data stops in spring 2024.** NASCAR feed results end in the middle of April 2024. Racing Reference covers 2023 only through
May and 2024 only through April. Formula One is not covered: its folder is an empty placeholder.

## **Pipeline diagram**

```mermaid
flowchart LR
    N[cf.nascar.com feed] --> A[parse_nascar_json.py]
    R[racing-reference.info] --> B[parse_racing_reference.py]
    A --> C[nascar_api/]
    B --> D[racing_reference/]
    C --> E[CSV files on main]
    D --> E
```

## **What it produces**

### **NASCAR feed, `nascar_api/`**

Series 1 is the Cup Series, 2 Xfinity and 3 Trucks (`series_id`).

| Folder | What it holds | Seasons |
|---|---|---|
| `schedule/` | One row per race | 2015-2024 |
| `race_info/` | Track, distance, field size, cautions and margin of victory | 2018-2024 |
| `race_results/` | Finishing order | 2018-2024 |
| `race_cautions/`, `race_leaders/` | Caution periods and lead changes | 2018-2024 |
| `weekend_runs/` | Practice and qualifying | 2018-2024 |
| `race_stage_results/`, `race_pit_stops/`, `race_infractions/` | Stages, pit stops and penalties | 2020-2024 |
| `lap_times/` | One file per race, one row per driver and lap | 2020-2024, some races missing |
| `live_points/` | Points standings; the current script no longer writes these | 2019-2022 |

Files are named `{year}_{folder}.csv`. Lap times are `{year}_{race_id}_lap_times.csv`.

### **Racing Reference, `racing_reference/{series}/`**

Each series has a `schedule/` folder and most have a `race_results/` folder, with one file for each season that has data.

| Series | Folder | Seasons |
|---|---|---|
| NASCAR Cup | `nascar_cup` | 1949-2024 |
| NASCAR Xfinity (Busch) | `nascar_busch` | 1982-2024, results from 1984 |
| NASCAR Trucks | `nascar_trucks` | 1995-2024 |
| ARCA | `nascar_arca` | 1979-2024 |
| ARCA East and West | `nascar_arca_east`, `nascar_arca_west` | 1954-2019, 1987-2019 |
| IndyCar | `indycar` | 1996-2024 |
| CART | `cart` | 1979-2007 |
| USAC Champ Car | `usac_champ_car` | 1905-1995 with gaps, no 1953 results |
| Indy Lights | `indy_lights` | 1986-2022 |
| Supercars | `supercars_championship` | 1995-2022, schedules only |

The folder also has the NASCAR modified and regional tours, IROC, A1 Grand Prix and several late model tours.

## **Usage**

### **Read a file**

```python
import pandas as pd

base = "https://raw.githubusercontent.com/sportsdataverse/sdv-racing-data-repository/main"

laps = pd.read_csv(f"{base}/nascar_api/lap_times/2024_5468_lap_times.csv")
laps.shape
# (6487, 12)

cup = pd.read_csv(f"{base}/racing_reference/nascar_cup/race_results/2024_race_results.csv")
cup.loc[cup["finish_position"] == 1, "driver_name"].value_counts().head(2)
# William Byron    3
# Denny Hamlin     2
```

### **Refresh the files**

```sh
pip install pandas requests tqdm beautifulsoup4 lxml
python parse_nascar_json.py        # last year and this year
python parse_racing_reference.py   # this year only
```

Neither script takes options. Both read live sites, with pauses between requests, and write into the folders above.
To fill the gap in 2023 and 2024, change the years in the script first.

## **Repository layout**

<!-- BEGIN GENERATED: layout -->

```
sdv-racing-data-repository/
├── nascar_api/
│   ├── lap_times/
│   ├── live_points/
│   ├── race_cautions/
│   ├── race_info/
│   ├── race_infractions/
│   ├── race_leaders/
│   ├── race_pit_stops/
│   ├── race_results/
│   └── … 3 more
└── racing_reference/
    ├── a1_grand_prix/
    ├── act_late_model/
    ├── asa_national_tour/
    ├── cars_tour/
    ├── cart/
    ├── formula_one/
    ├── indy_lights/
    ├── indycar/
    └── … 23 more
```

<!-- END GENERATED: layout -->

## **Reports & explainers**

There are no reports. `nascar_api_status.json` and `racing_reference_status.json` record when each script last ran.

<!-- BEGIN GENERATED: reports -->

| Report | What it is | Last updated |
|---|---|---|
| _none yet_ | — | — |

<!-- END GENERATED: reports -->

## **Automation & status**

Two workflows are set to run every day from February to November and commit to `main`: Racing Reference at 00:00 UTC and
NASCAR at 04:30 UTC. Neither has added new results since spring 2024.

<!-- BEGIN GENERATED: status -->

| workflow | schedule | last run |
|---|---|---|
| [![update_racing_reference.yml](https://github.com/sportsdataverse/sdv-racing-data-repository/actions/workflows/update_racing_reference.yml/badge.svg)](https://github.com/sportsdataverse/sdv-racing-data-repository/actions/workflows/update_racing_reference.yml) | daily 00:00 UTC in Feb-Nov | no recent run |
| [![weekly_nascar_update.yml](https://github.com/sportsdataverse/sdv-racing-data-repository/actions/workflows/weekly_nascar_update.yml/badge.svg)](https://github.com/sportsdataverse/sdv-racing-data-repository/actions/workflows/weekly_nascar_update.yml) | daily 04:30 UTC in Feb-Nov | no recent run |

<!-- END GENERATED: status -->

## **Consumers**

No SportsDataverse package loads these files. Read them directly, as above.
[sportsdataverse-data](https://github.com/sportsdataverse/sportsdataverse-data) lists this repository among the data
sources.

## **Stage inventory**

| Script | Reads | Writes |
|---|---|---|
| `parse_nascar_json.py` | `cf.nascar.com` | `nascar_api/`, `nascar_api_status.json` |
| `parse_racing_reference.py` | `racing-reference.info` | `racing_reference/`, `racing_reference_status.json` |

## **Maintainer setup**

The scripts need Python 3.10 or later and the packages above. They need no keys. Commit the changed CSV files to
`main` after a run; the workflows do that by themselves.

## **The SportsDataverse**

`sdv-racing-data-repository` is part of the [SportsDataverse](https://sportsdataverse.org/), a set of
open-source packages for sports data. It holds racing schedules, results and lap times as CSV files.

| Package | Sport / Scope |
|---|---|
| [**cfbfastR**](https://cfbfastR.sportsdataverse.org/) | College football |
| [**hoopR**](https://hoopR.sportsdataverse.org/) | Men's basketball (NBA and NCAA) |
| [**wehoop**](https://wehoop.sportsdataverse.org/) | Women's basketball (WNBA and NCAA) |
| [**fastRhockey**](https://fastRhockey.sportsdataverse.org/) | Hockey (NHL and PWHL) |
| [**baseballr**](https://billpetti.github.io/baseballr/) | Baseball (MLB, MiLB, NCAA) |
| [**softballR**](https://github.com/sportsdataverse/softballR) | College softball |
| [**oddsapiR**](https://oddsapiR.sportsdataverse.org/) | Sports betting odds |
| [**recruitR**](https://recruitR.sportsdataverse.org/) | College football recruiting |
| [**usfootballR**](https://usfootballR.sportsdataverse.org/) | US soccer |
| [**cfbseedR**](https://cfbseedR.sportsdataverse.org/) · [**cfb4th**](https://cfb4th.sportsdataverse.org/) | CFB playoff simulation · fourth-down decisions |
| [**cfbplotR**](https://cfbplotR.sportsdataverse.org/) · [**sdvplotR**](https://sdvplotR.sportsdataverse.org/) · [**sportyR**](https://sportyR.sportsdataverse.org/) | Logos, colors, tables · playing surfaces |
| [**sportsdataverse-R**](https://r.sportsdataverse.org/) | Umbrella R metapackage |
| [**sportsdataverse-py**](https://py.sportsdataverse.org/) · [**sportsdataverse.js**](https://js.sportsdataverse.org/) | Python and Node.js |

See the full ecosystem at [sportsdataverse.org](https://sportsdataverse.org/).

## **Follow the [SportsDataverse](https://x.com/SportsDataverse) on X and star this repo**

[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/sdv-racing-data-repository.svg?color=eee&logo=github&style=for-the-badge&label=Star%20sdv--racing--data--repository&maxAge=2592000)](https://github.com/sportsdataverse/sdv-racing-data-repository)

## **Our Authors**

- [Saiem Gilani](https://x.com/saiemgilani)
  <a href="https://x.com/saiemgilani" target="blank"><img src="https://img.shields.io/twitter/follow/saiemgilani?color=blue&label=%40saiemgilani&logo=x&style=for-the-badge" alt="@saiemgilani" /></a>
  <a href="https://github.com/saiemgilani" target="blank"><img src="https://img.shields.io/github/followers/saiemgilani?color=eee&logo=Github&style=for-the-badge" alt="@saiemgilani" /></a>

## **Citations**

To cite this data in publications, please use:

```bibtex
@misc{sdv_racing_data_repository,
  author = {Gilani, Saiem},
  title = {sdv-racing-data-repository: racing data files for the SportsDataverse},
  url = {https://github.com/sportsdataverse/sdv-racing-data-repository},
  year = {2026}
}
```

## **License**

The data in this repository and its releases is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE). You may share and adapt SportsDataverse's part of it for any purpose, including commercially, as long as you give credit. Suggested credit: "Data: SportsDataverse (sportsdataverse.org), CC BY 4.0."

The license covers SportsDataverse's rights in the data: how it was collected, cleaned, joined and modeled. It doesn't grant rights a source holds itself, such as league or team names and logos or a provider's own terms, and it doesn't cover betting lines or odds that appear in the data.

How this applies to private research, commercial use and upstream providers' terms: see [DATA-USE.md](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md).
