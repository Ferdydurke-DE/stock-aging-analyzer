# Stock Aging Analyzer

Un tool care iti arata cat te costa stocul care sta degeaba.

Incarci un CSV cu inventarul (titluri, preturi, stoc, vanzari lunare, ultima vanzare) si aplicatia iti clasifica automat fiecare produs in 4 bucket-uri de vechime: de la "Active" (se misca bine) pana la "Dead" (sta de peste 2 ani).

Ce vezi instant:
- **Cat capital ai blocat** in stoc lent si mort, si ce procent din portofoliu reprezinta
- **GMROII** (cat castigi per euro investit in stoc) — real vs. "curatat" de stocul problematic
- **Provizionul IAS 2** pe care ar trebui sa-l inregistrezi contabil
- **Costul de oportunitate** — cat ai fi castigat daca banii din stocul mort ar fi fost in stoc activ
- Un **simulator de lichidare** — pui discount pe fiecare bucket si vezi cum se schimba turnover-ul si GMROII-ul dupa

Practic, iti raspunde la intrebarea: *"Cat ma costa ca nu am curajul sa lichidez stocul vechi?"*

Ruleaza direct in browser, fara instalare, fara cloud — datele raman la tine.

## Features

- **CSV Import** — Upload your inventory data (comma or semicolon separated, auto-detected). Supports date columns as days-ago numbers or date strings (YYYY-MM-DD, DD/MM/YYYY, DD.MM.YYYY).
- **Aging Buckets** — Automatic classification into 4 buckets:
  - **A** Active (1–180 days)
  - **B** Slow (181–360 days)
  - **C** Problematic (361–720 days)
  - **D** Dead (>720 days)
- **Dashboard Layout** — Sticky sidebar with category navigation on the left, main content on the right. Responsive: collapses to horizontal pill bar on screens < 900px.
- **Capital vs Margin Chart** — Dual horizontal bar chart showing capital blocked vs margin generated per bucket, with efficiency ratio.
- **Category Analysis** — KPI cards (turnover, GMROII, sell-through, provision IAS 2, opportunity cost, etc.) scoped to the selected category. Aging matrix (Category × Bucket) with clickable cells for drill-down.
- **Title Detail Table** — Sortable, filterable table with all titles. Search by ISBN/title, filter by bucket or category. Includes computed columns: capital blocked, provision, annual margin, GMROII per title.
- **Liquidation Simulator** — Set discount percentages per bucket, capped at title margin. See projected capital recovery, new turnover, and new GMROII.
- **Configurable Parameters** — Annual capital cost rate, storage cost per unit/month, depreciation factors per bucket (IAS 2 provision).
- **Multi-currency** — EUR, USD, GBP, RON.
- **CSV Export** — Export enriched data with all computed columns.
- **Built-in Lexicon** — Parameter definitions in English and Romanian.
- **User Guide** — Separate `ghid-utilizare.html` with detailed explanations (in Romanian).

## CSV Format

```
ISBN, Title, Category, Retail Price, Purchase Price, Current Stock, Sales/Month, Last Sale Date, Last Purchase Date
978-3-551-55711-3,Harry Potter 1,Fiction,24.99,14.99,8,6.5,106,273
978-3-442-15494-9,Sapiens,Science,15.00,9.00,3,0.9,300,520
```

| Column | Type | Description |
|--------|------|-------------|
| ISBN | Text | Unique identifier (ISBN, SKU, or any code) |
| Title | Text | Product title |
| Category | Text | Product category (e.g. Fiction, History, Science) |
| Retail Price | Number | Selling price per unit |
| Purchase Price | Number | Cost per unit |
| Current Stock | Integer | Units currently on hand |
| Sales/Month | Number | Average monthly sales rate |
| Last Sale Date | Number or Date | Days since last sale (e.g. `106`) or a date |
| Last Purchase Date | Number or Date | Days since last purchase, used as fallback |

## Usage

Open `index.html` in any modern browser. No server required.

1. Upload a CSV file or click **Load Sample Data**
2. Use the sidebar to navigate between categories
3. Adjust parameters (capital rate, storage cost, depreciation factors) — results update instantly
4. Use the Liquidation Simulator to model discount scenarios
5. Export enriched data via **Export CSV**

## License

[CC BY-NC 4.0](LICENSE) — Free to use and adapt. Commercial use requires explicit permission from the copyright holder.
