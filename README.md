---
license: cc-by-4.0
pretty_name: Daylight Saving Time Clock Changes 2026-2030 (all time zones)
language:
  - en
tags:
  - daylight-saving-time
  - dst
  - clock-change
  - time-zones
  - iana-tz
  - calendar
size_categories:
  - 1K<n<10K
configs:
  - config_name: transitions
    data_files: dst-transitions.csv
  - config_name: rule_groups
    data_files: dst-rule-groups.csv
---

# Daylight Saving Time Clock Changes 2026-2030

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710405.svg)](https://doi.org/10.5281/zenodo.24710405)

Every clock change (daylight saving time starting or ending) from 2026 to 2030 in every time zone that has one: 1,302 changes in 130 IANA time zones across 70 countries and territories. Each row gives the exact UTC instant, the local time just before and just after, the UTC offset before and after, and whether the clocks go forward or back. A second file groups the zones that change on the same dates, such as the US and Canada, or the UK, Ireland and the EU.

The figures come from the same code as the free [Time Zone Converter on ToolWix](https://toolwix.com/time-zone-converter/), which converts any time between cities and applies daylight saving for the date you choose.

## Source and accuracy

- Computed from the **IANA tz database version 2025c**, as built into Node.js 24.14.1 (`process.versions.tz`). The version is also stored in `dst-transitions.json` (`tzdata`).
- **Future dates follow the rules in force in tz 2025c.** A government can change its rules later, sometimes at short notice, and then the real dates will differ from this file. Check the tz version before you rely on a date far ahead.
- **Morocco and Western Sahara** set their clocks back for Ramadan each year and forward again after it. The tz database estimates these dates from the expected Ramadan calendar, and Morocco announces the real dates each year. **Palestine** (Gaza, Hebron) also announces its dates each year. Treat these rows as forecasts.
- Cross-checked on 1 December 2026: the 2026 and 2027 dates for the US, UK, Ireland, the EU, Sydney, Melbourne, Hobart, Adelaide and New Zealand match the table on the [Time Zone Converter page](https://toolwix.com/time-zone-converter/). No other official source was checked, so this dataset has no `verified` column. Its accuracy is the tz database's.

## Key dates

| Rule group | Forward 2026 | Back 2026 | Forward 2027 | Back 2027 | Forward 2028 | Back 2028 |
|---|---|---|---|---|---|---|
| US and Canada (most areas), 02:00 local | 8 Mar | 1 Nov | 14 Mar | 7 Nov | 12 Mar | 5 Nov |
| UK, Ireland, EU, at 01:00 UTC | 29 Mar | 25 Oct | 28 Mar | 31 Oct | 26 Mar | 29 Oct |
| South-east Australia (NSW, ACT, Victoria, Tasmania) | 4 Oct | 5 Apr | 3 Oct | 4 Apr | 1 Oct | 2 Apr |
| New Zealand | 27 Sep | 5 Apr | 26 Sep | 4 Apr | 24 Sep | 2 Apr |
| Chile (mainland) | 6 Sep | 5 Apr | 5 Sep | 4 Apr | 3 Sep | 2 Apr |

2029 and 2030 are in `dst-rule-groups.csv`. In the southern hemisphere the clocks go back in April (autumn) and forward in September or October (spring), so "back" comes before "forward" in the calendar year.

Things the data shows that are easy to miss:

- The US and the EU change on different dates, so New York and London are 4 hours apart instead of 5 for about three weeks in March and one week around the end of October.
- Cuba changes on the US dates, but at midnight, so it is its own group.
- Moldova changes on the EU dates, but at 00:00 UTC instead of 01:00 UTC.
- Greenland (Nuuk) follows the EU rule at 01:00 UTC, which is 23:00 on Saturday in Nuuk, so its local dates are a day earlier than Europe's.
- Lord Howe Island moves its clocks by 30 minutes, and Troll research station in Antarctica by 2 hours. Every other change is 1 hour.
- Morocco has three changes in 2029: back for Ramadan in January, forward in February, and back again on 30 December 2029, before Ramadan 2030 starts in early January 2030.

## Files

| File | Rows | Contents |
|---|---|---|
| `dst-transitions.csv` | 1,302 | One row per zone and clock change |
| `dst-rule-groups.csv` | 17 | One row per group of zones that change on the same local dates at the same time, with the 2026-2030 dates |
| `dst-transitions.json` | | All of the above in one nested file, with the tz version |

### Columns: `dst-transitions.csv`

- `zone`: IANA time zone id, such as `Europe/London`.
- `intl_id`: filled only when Node's `Intl` still reports the zone under an older link name (`Europe/Kiev`, `America/Godthab`, `America/Indianapolis`, `America/Louisville`, `Atlantic/Faeroe`). `zone` holds the current name.
- `country_code`, `country`: the ISO 3166 region that the zone belongs to in the Unicode CLDR data built into Node (`Intl.Locale.prototype.getTimeZones`). If CLDR listed a zone under more than one region, the columns would be left empty. In this version every zone has exactly one. Antarctic stations show `AQ` (Antarctica).
- `year`: the local calendar year of the change.
- `transition_utc`: the instant of the change in UTC, such as `2026-03-08T07:00Z`.
- `local_time_before`, `local_time_after`: the wall-clock time an instant before and at the change. Going forward, `02:00` becomes `03:00` (the hour in between does not exist). Going back, `02:00` becomes `01:00` (that hour happens twice).
- `utc_offset_before`, `utc_offset_after`: such as `-05:00` and `-04:00`.
- `direction`: `forward` when the offset increases (clocks go forward), `back` when it decreases.
- `rule_group`: the group id in `dst-rule-groups.csv`.

### Columns: `dst-rule-groups.csv`

- `rule_group`, `name`: id and a short name. Well-known groups have a written name; the others are named after their countries.
- `zones`: number of zones in the group. `countries`: their countries.
- `timing`: when the change happens. Either one fixed UTC time (`at 01:00 UTC`) or a fixed local time (`forward at 02:00 local, back at 02:00 local`, which is the local time just before the change).
- `example_zone`: the zone whose dates fill the date columns.
- `forward_<year>`, `back_<year>`: the local date of each change (the date at the local time just before it). Two dates in one cell are separated by `;`.

Zones are grouped when all their changes from 2026 to 2030 fall on the same local dates in the same direction, and at the same UTC time or the same local time. A group spans countries only when the rules really agree (for example Bermuda and parts of Mexico change with the US).

## Method

For every zone in `Intl.supportedValuesOf('timeZone')`, the script walks from 30 December 2025 to 2 January 2031. It uses the Time Zone Converter's own `nextTransition` function, which steps a day at a time and then narrows to the exact minute where the UTC offset changes. A row is kept when its local year is 2026 to 2030. Offsets come from the tool's `getOffsetMinutes` (Intl `longOffset`). The tool's `canonicalZone` turns `Europe/Kiev` into `Europe/Kyiv`; the script renames the four other old link names listed above in the same way. Zones without any change in the period (for example `Asia/Kolkata`, `America/Phoenix`, `Australia/Brisbane`) are not included.

## License and attribution

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt the data, including commercially, if you give credit. Please credit it as:

> Source: ToolWix, [Time Zone Converter](https://toolwix.com/time-zone-converter/)

The underlying time zone rules are from the IANA tz database, which is in the public domain.

## Citation

Archived on Zenodo with a permanent DOI that always points to the latest version: [10.5281/zenodo.24710405](https://doi.org/10.5281/zenodo.24710405). Each release also has its own version DOI, listed on the Zenodo page.

> ToolWix (2026). *Daylight Saving Time Clock Changes 2026-2030 (all time zones)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24710405

## Updates

Regenerated when a new tz version changes any rule in the period. The files are generated by a script that runs the tool's own code (the ToolWix code base is not public), so they always match the tool on toolwix.com.

Corrections are welcome through the [ToolWix contact page](https://toolwix.com/contact/).
