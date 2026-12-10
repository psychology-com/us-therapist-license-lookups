# US therapist license lookups

Where to check a therapist's license in every US state, D.C. and Puerto Rico: the official board lookup for psychologists, professional counselors, marriage and family therapists, and clinical social workers.

211 rows, one per state and profession. Each row names the licensing board, links its official public lookup, and lists the credential titles that board issues. Every link was checked on the date in the `checked` column.

Maintained by [Psychology.com](https://psychology.com/verify-a-therapist-license/?utm_source=github&utm_medium=dataset), which uses it to check the therapists listed in its [directory](https://psychology.com/therapist/?utm_source=github&utm_medium=dataset).

## Files

- `data/license-lookups.csv`
- `data/license-lookups.json` (the same rows)

## Columns

| Column | Meaning |
|---|---|
| `state` | Two-letter code (DC and PR included) |
| `profession` | `psychology`, `counseling`, `mft`, `social_work` (`all` where one board covers every profession) |
| `board_name` | The licensing board |
| `lookup_url` | The board's official public license lookup |
| `credential_titles` | Licenses that board issues, as it names them |
| `checked` | Date the link was last checked |

## How to check a license

1. Find the state where the therapist practices and the profession on their profile (LPC, LMFT, LCSW, psychologist).
2. Open that row's `lookup_url` and search by name or license number.
3. Check that the license is active, that the name matches, and whether the board lists any discipline.

Online therapists must hold a license in the state where the client is located, not only where they live.

## Corrections

Boards move their lookup pages. If a link is broken, open an issue with the state and profession.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Psychology.com.
