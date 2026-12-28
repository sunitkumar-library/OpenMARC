# Contributing to OpenMARC

Thank you for helping improve OpenMARC for libraries!

## Reporting Issues
* Clearly describe the spreadsheet structure or MARC21 rule involved.
* Include a sample anonymized row (CSV/Excel) if reporting a parsing, ISBD punctuation, or ISO 2709 encoding bug.
* Mention which target ILS (e.g., Koha, Alma, MarcEdit) showed an error during import, if applicable.

## Pull Requests
1. Fork the repository and create your branch from `main` (`git checkout -b feature/your-feature`).
2. Test your changes thoroughly with `.xlsx`, `.xls`, and `.csv` files, including diacritics/UTF-8 characters.
3. Ensure exported `.mrc` files validate cleanly in MarcEdit or your target ILS.
4. Submit a clear pull request describing the changes made.
