Mexico Choropleths
================
Diego Valle-Jones
November 27, 2026

- [What does it do?](#what-does-it-do)
- [Installation](#installation)
- [Quick Example](#quick-example)
- [Data](#data)
- [Municipios](#municipios)
- [Contributors](#contributors)

Master: [![R build
status](https://github.com/diegovalle/mxmaps/workflows/R-CMD-check/badge.svg)](https://github.com/diegovalle/mxmaps/actions)
[![codecov](https://codecov.io/gh/diegovalle/mxmaps/graph/badge.svg?token=9MCUkRiXqi)](https://codecov.io/gh/diegovalle/mxmaps)

|  |  |
|----|----|
| **Author:** | Diego Valle-Jones |
| **License:** | [BSD_3](https://opensource.org/licenses/BSD-3-Clause) |
| **Website:** | <https://www.diegovalle.net/mxmaps/> |
| **Forum:** | [Google Group](https://groups.google.com/forum/#!forum/mxmaps) |

## What does it do?

This package is based on
[choroplethr](https://CRAN.R-project.org/package=choroplethr) and can be
used to easily create maps of Mexico at both the state and municipio
levels. It also includes functions to create interactive maps using the
leaflet package, and format strings so they match the INEGI state and
municipio codes. Be sure to visit the [official
website](https://www.diegovalle.net/mxmaps/).

## Installation

For the moment this package is only available from github. For the
development version:

``` r
if (!require(devtools)) {
    install.packages("devtools")
}
devtools::install_github('diegovalle/mxmaps')
```

## Quick Example

``` r
library(mxmaps)

data("df_mxstate_2025")
df_mxstate_2025$value <- df_mxstate_2025$pop
mxstate_choropleth(df_mxstate_2025,
  title = "Total population, by state"
)
```

![](man/figures/readme-quick-example-1.png)<!-- -->

## Data

The data.frame that you provide to the plotting functions must have one
column named “region” and one column named “value”. The entries for
“region” must match the INEGI codes for states (“01”, “02”, etc) and
municipios (“01001”, “01002”, etc) either as a string with or without a
leading “0” or as numerics. The functions `str_mxstate` and
`str_mxmunicipio` are provided to easily format codes to the INEGI
specification. Also, two example data.frames, `df_mxstate_2025` and
`df_mxmunicipio_2025`, are provided with demographic variables from the
2025 census.

``` r
data("df_mxstate_2025")
knitr::kable(head(df_mxstate_2025))
```

| region | state_name | state_name_official | state_abbr | state_abbr_official | year | pop | pop_male | pop_female | afromexican | indigenous |
|:---|:---|:---|:---|:---|---:|---:|---:|---:|---:|---:|
| 01 | Aguascalientes | Aguascalientes | AGS | Ags. | 2025 | 1534416 | 736415 | 798001 | 9820 | 67054 |
| 02 | Baja California | Baja California | BC | BC | 2025 | 3978593 | 1970328 | 2008265 | 56496 | 366031 |
| 03 | Baja California Sur | Baja California Sur | BCS | BCS | 2025 | 955465 | 479273 | 476192 | 33919 | 103286 |
| 04 | Campeche | Campeche | CAMP | Camp. | 2025 | 967098 | 469392 | 497706 | 20309 | 398638 |
| 05 | Coahuila | Coahuila de Zaragoza | COAH | Coah. | 2025 | 3404559 | 1677826 | 1726733 | 44259 | 118138 |
| 06 | Colima | Colima | COL | Col. | 2025 | 758987 | 370780 | 388207 | 11005 | 102995 |

``` r
data("df_mxmunicipio_2025")
knitr::kable(head(df_mxmunicipio_2025))
```

| state_code | municipio_code | region | state_name | state_name_official | state_abbr | state_abbr_official | municipio_name | year | pop | pop_male | pop_female | afromexican | indigenous | metro_area | long | lat |
|---:|---:|:---|:---|:---|:---|:---|:---|---:|---:|---:|---:|---:|---:|:---|---:|---:|
| 1 | 1 | 01001 | Aguascalientes | Aguascalientes | AGS | Ags. | Aguascalientes | 2025 | 1025505 | 491035 | 534470 | 6666 | 46455 | Aguascalientes | -102.2960 | 21.87982 |
| 1 | 2 | 01002 | Aguascalientes | Aguascalientes | AGS | Ags. | Asientos | 2025 | 53631 | 25691 | 27940 | 499 | 2113 | NA | -102.0893 | 22.23832 |
| 1 | 3 | 01003 | Aguascalientes | Aguascalientes | AGS | Ags. | Calvillo | 2025 | 55794 | 26894 | 28900 | 385 | 1612 | NA | -102.7188 | 21.84691 |
| 1 | 4 | 01004 | Aguascalientes | Aguascalientes | AGS | Ags. | Cosío | 2025 | 17504 | 8276 | 9228 | 81 | 805 | NA | -102.3000 | 22.36641 |
| 1 | 5 | 01005 | Aguascalientes | Aguascalientes | AGS | Ags. | Jesús María | 2025 | 147302 | 71905 | 75397 | 1105 | 7439 | Aguascalientes | -102.3434 | 21.96127 |
| 1 | 6 | 01006 | Aguascalientes | Aguascalientes | AGS | Ags. | Pabellón de Arteaga | 2025 | 49372 | 23697 | 25675 | 267 | 2222 | NA | -102.2765 | 22.14920 |

## Municipios

Here’s another example showing Mexican municipios (similar to counties):

``` r
data("df_mxmunicipio_2025")
df_mxmunicipio_2025$value <- df_mxmunicipio_2025$indigenous / df_mxmunicipio_2025$pop
mxmunicipio_choropleth(df_mxmunicipio_2025,
  num_colors = 1,
  title = "Percentage of the population that speaks\nan indigenous language"
)
```

![](man/figures/readme-muncipios-1.png)<!-- -->

## Contributors

Thanks to all the contributors to mxmaps:

- [Diego Valle-Jones](https://github.com/diegovalle)
- [Roberto Garza](https://github.com/robibgeophy)
