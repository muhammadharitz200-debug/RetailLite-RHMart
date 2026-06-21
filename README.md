# 🛒 RetailLite-RHMart Point of Sale (POS) & Retail Management System

A full-featured, browser-based Point of Sale (POS) and retail management system built for small businesses. It covers the full operational cycle of a store: sales transactions, inventory tracking with barcode and restock support, operational expense logging, automated financial reports, and an analytics dashboard with interactive charts. 

The app runs entirely client-side — no backend required — using local storage with full JSON backup/restore, multi-staff authentication with PIN security, PDF report export, and a light/dark theme toggle.

---

## ✨ Features

- **Sales Transactions & POS:** Fast and responsive checkout interface supporting automated calculations and receipt generation.
- **Inventory & Stock Management:** Real-time stock tracking with barcode scanner support, custom product additions, and restock logs.
- **Expense Logging:** Track operational costs and daily expenses to keep an accurate financial record.
- **Automated Financial Reports:** Real-time calculation of gross revenue, operational costs, net profit, and profit margins.
- **Analytics Dashboard:** Visualized business performance using interactive charts and key metric cards.
- **Data Security & Mobility:** Multi-staff login with secure PIN access and full JSON-based data backup and restore capabilities (no cloud database needed).
- **Modern UI/UX:** Sleek interface with a fluid Light/Dark theme toggle and a premium glassmorphic layout.

---

## 🔐 Default Access Credentials

To access the administrative and financial reporting features, use the following default login credentials:

| Field | Default Value |
| :--- | :--- |
| **Username** | `admin` |
| **PIN** | `1234` |

> ⚠️ **Note:** Make sure to change or secure these credentials in your local deployment if being used in a live store environment.

---

## 🛠️ Tech Stack & Architecture

- **Frontend:** Semantic HTML5, Modern CSS3 (Glassmorphism design, customized variables for Light/Dark mode).
- **Core Logic:** Vanilla JavaScript (ES6+) for state management, DOM manipulation, and financial logic.
- **Storage:** Web LocalStorage API / LocalForage for reliable client-side data persistence.
- **Libraries Used:** 
  - `jsPDF` / `html2pdf.js` for instant PDF report and receipt exports.
  - `Chart.js` for rendering interactive analytics and sales trends.

---

## 🚀 Getting Started & Deployment

Since this application runs entirely **client-side**, there is no complex backend server setup required.

### Local Run
1. Clone this repository or download the source code ZIP.
2. Open the `index.html` file directly in any modern web browser (Google Chrome, Microsoft Edge, or Mozilla Firefox).
3. *(Optional)* For the best development experience, open the folder in VS Code and run it via the **Live Server** extension.

