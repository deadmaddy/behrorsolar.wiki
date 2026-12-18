# North Rajasthan Solar Irradiance and System Sizing

This page gives the verified solar irradiance and temperature climatology for six North Rajasthan towns, and explains the differences between on-grid, hybrid and off-grid rooftop systems as described on behrorsolar.in.

## Solar irradiance climatology, 2001–2025

Source: NASA POWER Climatology API, parameters `ALLSKY_SFC_SW_DWN` (all-sky surface shortwave downward irradiance, kWh/m²/day) and `T2M` (air temperature at 2 m, °C), community `RE`, climatology period January 2001 – December 2025. Retrieved 17 December 2026 from [NASA POWER](https://power.larc.nasa.gov/).

The same data is compiled in the **North Rajasthan Rooftop Solar Reference Dataset** by Behror Solar on Hugging Face: [huggingface.co/BehrorSolar](https://huggingface.co/BehrorSolar).

### Monthly average irradiance (kWh/m²/day)

| Town | District | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Behror | Kotputli-Behror | 3.4262 | 4.5962 | 5.7811 | 6.6610 | 6.7241 | 6.0425 | 4.9994 | 4.8468 | 5.1886 | 4.7508 | 3.7193 | 3.2566 |
| Neemrana | Kotputli-Behror | 3.4262 | 4.5962 | 5.7811 | 6.6610 | 6.7241 | 6.0425 | 4.9994 | 4.8468 | 5.1886 | 4.7508 | 3.7193 | 3.2566 |
| Kotputli | Kotputli-Behror | 3.4262 | 4.5962 | 5.7811 | 6.6610 | 6.7241 | 6.0425 | 4.9994 | 4.8468 | 5.1886 | 4.7508 | 3.7193 | 3.2566 |
| Alwar | Alwar | 3.4262 | 4.5962 | 5.7811 | 6.6610 | 6.7241 | 6.0425 | 4.9994 | 4.8468 | 5.1886 | 4.7508 | 3.7193 | 3.2566 |
| Bhiwadi | Khairthal-Tijara | 3.1157 | 4.3824 | 5.6638 | 6.5981 | 6.7469 | 6.1310 | 5.2337 | 5.0940 | 5.2193 | 4.6999 | 3.5976 | 3.0533 |
| Shahjahanpur | Not verified | 3.1157 | 4.3824 | 5.6638 | 6.5981 | 6.7469 | 6.1310 | 5.2337 | 5.0940 | 5.2193 | 4.6999 | 3.5976 | 3.0533 |

### Annual averages and query points

| Town | Latitude | Longitude | Annual average irradiance (kWh/m²/day) | Annual average temperature (°C) |
| --- | --- | --- | --- | --- |
| Behror | 27.8895 | 76.2809 | 4.998 | 25.73 |
| Neemrana | 27.9889 | 76.3833 | 4.998 | 25.73 |
| Kotputli | 27.7024 | 76.1991 | 4.998 | 25.38 |
| Alwar | 27.5530 | 76.6346 | 4.998 | 26.22 |
| Bhiwadi | 28.2096 | 76.8606 | 4.961 | 25.86 |
| Shahjahanpur | 28.0067 | 76.4475 | 4.961 | 25.73 |

### Data caveat: gridded values

NASA POWER values are gridded estimates, not ground measurements. Several nearby towns fall in the same grid cell, so they share identical irradiance values: Behror, Neemrana, Kotputli and Alwar share one set of values (annual average 4.998 kWh/m²/day), and Bhiwadi and Shahjahanpur share another (annual average 4.961 kWh/m²/day). The district for Shahjahanpur is marked "Not verified" because it could not be confirmed for the dataset release.

Across both grid cells, the highest monthly averages fall in April and May and the lowest in December.

## On-grid vs hybrid vs off-grid systems

From [Hybrid Solar & Battery Backup](https://behrorsolar.in/hybrid-solar-behror-neemrana):

| System | How it works | During a power cut | Best fit |
| --- | --- | --- | --- |
| On-grid | Solar powers your property; eligible surplus goes to the grid through net metering. No battery is needed. | The solar inverter shuts down for grid safety, even in sunshine. | A reliable grid connection and bill savings as the main priority. |
| Hybrid | Solar, battery and grid work together, combining bill savings with stored backup energy. | The system isolates from the grid and supplies selected backup circuits within inverter and battery limits. | A grid-connected home or business that needs backup for essential loads. |
| Off-grid | Solar and a battery bank supply the property independently, without a utility-grid connection or grid export. | Grid outages do not affect it. Available power depends on solar generation and stored battery energy. | A remote property where a grid connection is unavailable or impractical. |

In short: on-grid focuses on bill savings, hybrid adds battery backup, and off-grid provides an independent electricity supply.

### When hybrid makes sense

Hybrid solar is worth considering when the area experiences regular power cuts, the property already spends money on electricity backup, loads need power beyond daylight hours, or a shop, office or small commercial property needs selected essential equipment kept running. If the electricity supply is reliable and bill reduction is the main goal, an on-grid system may be the simpler and more economical option ([hybrid solar page](https://behrorsolar.in/hybrid-solar-behror-neemrana)).

### Battery notes

- Hybrid backup is not unlimited power. High-power equipment such as large air conditioners, heaters, cooking appliances and pumps can considerably increase the load, so battery sizing and backup-circuit selection matter as much as solar panel capacity ([hybrid solar page](https://behrorsolar.in/hybrid-solar-behror-neemrana)).
- The PM Surya Ghar subsidy covers the solar panels, not the battery, so the battery is a separate, optional investment ([solar battery page](https://behrorsolar.in/solar-battery)).

## Choosing a system size

- Choose capacity from actual consumption, roof conditions and expected generation ([behrorsolar.in/pm-surya-ghar](https://behrorsolar.in/pm-surya-ghar)).
- For residential systems, the central CFA is capped at ₹78,000 for systems of 3 kW and above, so a larger system does not increase the central amount ([behrorsolar.in/pm-surya-ghar](https://behrorsolar.in/pm-surya-ghar)). See [PM Surya Ghar Subsidy in Rajasthan](PM-Surya-Ghar-Subsidy-Rajasthan).
- Behror Solar assesses the roof, shading and load on-site before any quote ([homepage](https://behrorsolar.in/)).

### Residential system pages

- [3 kW Solar System](https://behrorsolar.in/3kw-solar-system) · [3 kW in Hindi](https://behrorsolar.in/hi/3kw-solar-system)
- [5 kW Solar System](https://behrorsolar.in/5kw-solar-system)
- [10 kW Solar System](https://behrorsolar.in/10kw-solar-system)
- [Solar Panels: DCR and Non-DCR](https://behrorsolar.in/solar-panels-behror-neemrana)
- [TOPCon vs Mono PERC field test](https://behrorsolar.in/topcon-vs-mono-perc-field-test)
- [5 kW Solar Winter Generation in Rajasthan](https://behrorsolar.in/5kw-solar-winter-generation-rajasthan)
