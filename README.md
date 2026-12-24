# Bangla Calendar data

`holidays.json` is the holiday list of the Bangla Calendar app. The app looks for a newer copy once a day at
`https://noobcrusher.github.io/bangla-calendar-data/holidays.json`.

## Changing the list

1. Edit `holidays.json`. Use only dates from an official government notice, and add the notice to `sources`.
2. Raise `version` by one and set `updated` to today. The app ignores a file whose version is not higher.
3. For a new year, also move `to` to the last day covered by the notice.
4. Copy the file to `app/src/main/assets/holidays.json` in the app repository and run
   `./gradlew :calendar-core:test`. If the file has a mistake, the app refuses all of it and keeps its last good list.
5. Commit here. Phones get it within about a day.

## Fields

| Field | Meaning |
| --- | --- |
| `start`, `end` | First and last day, `YYYY-MM-DD`. Leave out `end` for one day. |
| `type` | `general` and `executive` are government holidays, `special` is a national day that is not a holiday, `optional` is an optional holiday. |
| `group` | For optional holidays: `muslim`, `hindu`, `christian`, `buddhist` or `ethnic`. |
| `name_bn`, `name_en` | Full name. |
| `short_bn`, `short_en` | Short name for the widget, if the full name is long. |
| `note_bn`, `note_en` | Extra line, always both languages. |
| `moon_dependent` | `true` if the notice marks the date with `*`. |
| `regional` | `true` if only some districts have the holiday. It is then not shown as a day off. |
| `verified` | `false` shows a warning that no official source was found. |
| `source` | Key of the notice in `sources`. |

## Official sources

- Holidays and later changes: https://mopa.gov.bd/pages/public-holiday?archived=true
- National days: https://cabinet.gov.bd/pages/notification-circulars

## Privacy policy

`privacy.html` is the app's privacy policy, linked from the app and the Play Store listing at
`https://noobcrusher.github.io/bangla-calendar-data/privacy.html`. Do not move or rename it.
