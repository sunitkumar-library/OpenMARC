# OpenMARC
Client-side web tool to convert Excel (.xlsx/.xls) and CSV spreadsheets into ISO 2709 MARC21 (.mrc/.mrk) records for Koha, Alma, Sierra, and MarcEdit.

✨ Key Features

* **100% Client-Side & Private:** Zero server uploads. Your catalog data stays completely secure in your browser.
* **Multi-Format Input:** Supports `.xlsx`, `.xls`, and `.csv` spreadsheets (automatically processes the first sheet).
* **Smart Column Auto-Detection:** Automatically maps spreadsheet headers to MARC21 tags and subfields, with manual dropdown overrides.
* **Customizable Cataloging Rules:**
  * **Record Types (Leader/06-07):** Books (`am`), Serials (`as`), Notated Music (`cm`), Sound Recordings (`im`), Visual Materials (`vm`), Computer Files (`mm`), and Cartographic Maps (`em`).
  * **Language Codes (008/35-37):** Built-in support for 20+ languages (English, Hindi, French, German, Spanish, etc.).
  * **Subject Thesauri (6XX ind2):** Supports LCSH (`0`), MeSH (`2`), Source not specified (`4`), and Source in `$2` (`7`).
  * **Automated Formatting:** Optional ISBD punctuation (`245` / `264`), nonfiling article detection (`245 ind2`), multi-value cell splitting (`;` or `|`), and RDA fields (`336` / `337` / `338`).
* **Duplicate Handling:** Detect duplicates via normalized ISBN-13, normalized Title + Author, or Control Number (`001`), with options to keep the first occurrence, merge fields, or flag duplicates.
* **Validation & Preview:** Built-in MRK preview, error/warning reporting, duplicate inspection, and source data view before exporting.
* **ILS-Ready Exports:** Export strictly compliant **ISO 2709** UTF-8 files (`.mrc`, `.mrk`, `.txt`) ready for direct import into **Koha, Sierra, Millennium, Alma, Evergreen, or MarcEdit**.

---

## 🚀 How to Use

1. **Upload Spreadsheet:** Drag and drop your `.xlsx`, `.xls`, or `.csv` file into the upload zone (or download the built-in sample `.xlsx` to test).
2. **Map Columns:** Review the auto-detected MARC targets alongside your sample values and adjust any dropdowns as needed.
3. **Configure Conversion Options:**
   * Select your **Record Type**, **Default Language**, and **Subject Thesaurus**.
   * Set your **Auto Control-Number Prefix (`001`)** and **MARC Organization Code (`040 $a`)**.
   * Choose your duplicate detection rules and toggle ISBD/RDA formatting options.
4. **Convert & Inspect:** Click **Convert to MARC** and review the generated records in the **MRK Preview**, **Validation**, or **Duplicates** tabs.
5. **Export:** Download your batch as a MARC21 binary (`.mrc`), MarcEdit text (`.mrk`), or plain text (`.txt`) file.

---

## 🛠️ Local Development

Since OpenMARC runs entirely in the browser:

1. **Clone the repository:**
   ```bash
   git clone https://github.com<sunitkumar-library>/openmarc.git
   cd openmarc
   ```
2. **Run locally:**
   * If using static HTML/JS/CSS: Open `index.html` directly in your browser, or use a local server like VS Code Live Server or `npx serve .`.
   * If using a bundler (Vite/React/Next.js):
     ```bash
     npm install
     npm run dev
     ```

---

## 🤝 Contributing

Contributions, bug reports, and feature requests from librarians, catalogers, and developers are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

