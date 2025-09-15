# Sales Performance Dashboard

An interactive, client-side Sales Performance Dashboard comparing 2023 vs 2024 performance. It supports CSV or Excel upload and (optionally) auto-loads a bundled `Book4.csv` file for demo purposes when deployed (e.g., GitHub Pages).

## ✨ Features
- Upload CSV or Excel (`.csv`, `.xlsx`, `.xls`) with instant parsing in the browser (no backend required)
- Automated KPIs:
  - 2023 & 2024 Sales and Profit
  - YoY Growth (Sales & Profit)
  - Gross Margin per year
- Top Performance Visuals:
  - Top 10 E-COMM Categories (2023 vs 2024)
  - Top 5 Brands (2023 vs 2024)
  - Top 10 Products (2023 vs 2024)
- Deep Dive: BABY & CHILD category (custom KPIs + Sub-Group + Top Brands)
- Pareto (80/20) analysis table for BABY & CHILD products
- Data quality panel (flags items where `Cost > Selling Price`)
- Auto-load fallback: If `Book4.csv` exists in the root, it is loaded automatically
- Fully responsive layout using Tailwind CSS

## 🗂️ Expected Columns
Your dataset should contain (case-sensitive recommended):
```
2023 QTY
2024 QTY
2023 VALUE
2024 VALUE
COST
E-COMM CATEGORY
GROUP
Brand
Description
```
Additional columns are ignored gracefully.

## 🚀 Getting Started (Local)
1. Place `index.html` and optionally `Book4.csv` in the same folder.
2. Open `index.html` directly OR (recommended) serve via a simple local server for consistent behavior.
3. Upload your CSV/Excel file OR rely on auto-load if `Book4.csv` is present.

### Optional: Start a quick local server (Python)
```bash
python -m http.server 8000
```
Then open: http://localhost:8000/

## 🌐 Deploy to GitHub Pages
1. Create (or use) your repo: `sales-dashboard`
2. Add these files (`index.html`, `README.md`, `Book4.csv`, etc.)
3. Commit & push (see instructions below)
4. In GitHub: Settings → Pages → Source: `main` branch → `/root` → Save
5. Access your dashboard at: `https://<your-username>.github.io/sales-dashboard/`

## 🧪 Updating the Data
Just replace `Book4.csv` in the repository (same name) and push. The live site will auto-load it on refresh.

## 🛠️ Customization
- Change color palette: adjust Chart.js dataset `backgroundColor` in `index.html`
- Change Top N limits: modify calls to `getComparisonData(..., n)`
- Add new deep dives: follow the pattern used for BABY & CHILD

## 🧩 Tech Stack
- Tailwind CSS (CDN)
- Chart.js
- PapaParse (CSV parsing)
- SheetJS / XLSX (Excel parsing)
- Pure static hosting (no backend)

## 🔍 Data Validation
The Inaccurate Data panel highlights rows where cost exceeds derived selling price (value / qty) for either 2023 or 2024.

## 📊 Pareto Method
1. Filter products with 2024 sales > 0
2. Sort descending by 2024 VALUE
3. Accumulate contribution until cumulative % >= 80%
4. Highlight those rows visually

## 📦 Repository Structure
```
index.html        # Main dashboard
Book4.csv         # (Optional) Demo dataset
README.md         # Documentation
```

## 🧾 License
You can add an MIT License (see below) if you plan to share publicly.

## 🖥️ Git Commands (Initial Push)
```bash
git init
git add .
git commit -m "Initial commit: Sales Performance Dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/sales-dashboard.git
git push -u origin main
```

## 🔄 Updating After Changes
```bash
git add .
git commit -m "Update dashboard"
git push
```

## 📝 MIT License Template
```
MIT License

Copyright (c) 2025 <Your Name>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 📌 Roadmap Ideas
- Add filtering by category/brand
- Add export to CSV for Pareto results
- Add trend line charts (monthly if data available)
- Integrate AI insights (e.g., auto summary)

---
Feel free to customize and extend. PRs welcome!
