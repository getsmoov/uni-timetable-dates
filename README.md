# Australian university timetable dates (2027)

An open dataset of class allocation, preference and timetable release dates for 17 Australian universities for the first teaching period of 2027.

It covers 94 rows across Semester 1, Term 1 (UNSW), Autumn (UTS and Western Sydney), Session 1 (Macquarie) and Study Period 1 (Notre Dame).

Universities included: ACU, UNSW, UON (Newcastle), UTS, La Trobe, Monash, Victoria University, Macquarie, UQ, Notre Dame, QUT, Melbourne, USYD, RMIT, ANU, Western Sydney and UTAS. Western Sydney hasn't published its 2027 dates yet, so its only row is TBC.

## Files

- `data/allocation-dates-2027.csv`: flat table with one row per date.
- `data/allocation-dates-2027.json`: grouped by university, with a `notes` field per uni and a `smoov_page` link to that uni's page on Smoov.

## CSV fields

| Field | Meaning |
| --- | --- |
| `uni` | University name. |
| `uni_slug` | Slug used on `getsmoov.app/universities/<uni_slug>`. |
| `teaching_period` | The teaching period this uni's dates were collected for (for example, `Semester 1 2027` or `Autumn 2027`). A few rows are for a neighbouring period, such as VU's Summer Block or UTS's second-half allocation, and `event` says so. |
| `class_system` | Name of the uni's timetable system (for example, `Allocate+`, `myTimetable` or `Sydney Timetable`). |
| `event` | Description of the date or window. |
| `milestone` | `timetable`, `preferences`, `allocation`, `adjustment` or empty. Marks the row where a key window opens (timetable release, preference entry, allocation or allocation adjustment). Not every such row is tagged yet, so search `event` as well. |
| `status` | `published` or `TBC`. |
| `date_text` | The date as the uni published it, written in one standard format. Authoritative if the parsed fields disagree. |
| `start_date` | Start date in ISO 8601 (`YYYY-MM-DD`). Empty when `status` is `TBC`. |
| `start_time` | Start time in 24-hour `HH:MM` (local time as published by the uni). Empty when no time was given or the uni wrote "midnight" (see `date_text`). |
| `end_date` | End date in ISO 8601 (`YYYY-MM-DD`). Used for date ranges only. |
| `end_time` | End time in 24-hour `HH:MM` (local time as published by the uni). Empty when not given. |
| `source_label` | Title of the official university page or PDF. |
| `source_url` | Link to the official university page or PDF. |
| `checked_on` | Date Smoov last checked `source_url` (`YYYY-MM-DD`). |

## Sample rows

From `data/allocation-dates-2027.csv`:

```csv
uni,uni_slug,teaching_period,class_system,event,milestone,status,date_text,start_date,start_time,end_date,end_time,source_label,source_url,checked_on
La Trobe,la-trobe,Semester 1 2027,Allocate+,Preference Entry mode opens.,preferences,published,"Tuesday 15 December 2026, 10:30am",2026-12-15,10:30,,,La Trobe timetable dates,https://www.latrobe.edu.au/students/my-course/enrolment/timetables/dates,2026-12-15
La Trobe,la-trobe,Semester 1 2027,Allocate+,Preference Entry mode closes.,,published,"Wednesday 27 January 2027, 9am",2027-01-27,09:00,,,La Trobe timetable dates,https://www.latrobe.edu.au/students/my-course/enrolment/timetables/dates,2026-12-15
UQ,uq,Semester 1 2027,My Timetable,My Timetable preferencing closes.,,TBC,TBC,,,,,UQ academic calendar,https://about.uq.edu.au/academic-calendar,2026-12-09
```

## TBC rows

When a university has not published a date yet, `status` is `TBC`, `date_text` is `TBC` and the date and time columns are empty. Nothing is guessed.

There are currently 3 TBC rows:

- UQ preferencing close
- Western Sydney Autumn 2027 My Timetable dates
- UTAS class registration opening

## Sourcing and notes

Every row comes from the university's own page. Each row includes `source_label`, `source_url` and `checked_on` (the day Smoov last checked that source, between 24 November and 15 December 2026).

Per-university notes in `data/allocation-dates-2027.json` include:

- ACU times are NSW, ACT and Victoria (Queensland is an hour earlier).
- Notre Dame times are Sydney (Fremantle is three hours earlier).
- RMIT dates are for higher education only.
- La Trobe notes that its dates are subject to change.
- Notre Dame's dates cover Sydney and Fremantle courses except Full Year Medicine and Research.
- Macquarie's continuing undergraduates start class registration on different days by cohort, set by credit points left.

## JSON shape

The JSON file has `dataset`, `licence`, `source_repo`, `same_data_on` and `universities`. Each entry in `universities` has `uni`, `uni_slug`, `teaching_period`, `class_system`, `checked_on`, `notes` (empty when there's nothing to add), `smoov_page` and `events`. Each event has the same fields as a CSV row, minus the four uni columns.

## Check the source

Universities change dates. Check `source_url` before relying on any date in this dataset.

## Reporting a correction

If a date is wrong, has changed or is now published, open an issue on this repository with:

- the university
- the row
- the correct date
- a link to the official university page that shows it

No GitHub account? Email charlie@getsmoov.app with the same details.

## Where these dates appear on Smoov

The same dates appear on [getsmoov.app/blog/class-allocation-dates-2027](https://getsmoov.app/blog/class-allocation-dates-2027) and on each university's page at `https://getsmoov.app/universities/<uni_slug>` (for example, [getsmoov.app/universities/uts](https://getsmoov.app/universities/uts)). Both files here are generated from the same source file as those pages on [Smoov](https://getsmoov.app).

Smoov is independent and is not run by or affiliated with any of these universities.

## Licence

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`). To attribute it, credit `Smoov, getsmoov.app` and link to `https://github.com/getsmoov/uni-timetable-dates`.
