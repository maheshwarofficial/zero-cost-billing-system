<!-- ==================== CUSTOM PURE VECTOR SVG HERO BANNER ==================== -->
<div align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="Zero-Cost Automated Billing System Banner" />
</div>

<br/>

<!-- ==================== ACTION & STATUS BADGES ==================== -->
<div align="center">
  <a href="https://maheshwarofficial.github.io/zero-cost-billing-system/" target="_blank">
    <img src="https://img.shields.io/badge/🚀_LAUNCH_LIVE_APP-1D4ED8?style=for-the-badge&logoColor=white" height="32" />
  </a>
  <img src="https://img.shields.io/badge/COST-₹0_ZERO_SERVER-059669?style=for-the-badge" height="32" />
  <img src="https://img.shields.io/badge/ENGINE-SHEETJS_XLSX-10B981?style=for-the-badge" height="32" />
  <img src="https://img.shields.io/badge/DEPLOY-GITHUB_PAGES-0F172A?style=for-the-badge&logo=github&logoColor=white" height="32" />
</div>

<br/>

> **💡 Overview:** A **₹0 zero-cost automated billing & thermal receipt system** built for **Hotels, Schools, and Small Businesses**. Customize your Hotel or School name right at the top, upload any `.xlsx` / `.csv` sheet as your database, and print verified customer bills — or automatically dispense a **Blank Bill (`DATA NOT FOUND`)** when a bill number does not match.

---

### ⚙️ Backend & Data Processing Pipeline

This application uses a **Serverless Client-Side Backend Architecture** inside the browser — eliminating database hosting costs while keeping all Excel billing data 100% private on the user's device.

```mermaid
flowchart TD
    subgraph SETUP["1️⃣ Branding & Config Layer"]
        A["🏨 Custom Hotel / School Name<br/>+ Category & Address"] -->|Auto-Save| B[("💾 Browser LocalStorage<br/>(Persistent Branding)")]
    end

    subgraph INGEST["2️⃣ Automated Excel Backend Pipeline"]
        C["📊 Upload Excel / CSV<br/>(.xlsx, .xls, .csv)"] --> D["📂 FileReader API<br/>(ArrayBuffer Stream)"]
        D --> E["⚙️ SheetJS (XLSX) Parser<br/>(Binary → JSON Rows)"]
        E --> F["🧹 Column Normalizer<br/>(Maps BillNo, Name, Amount, Status)"]
        F --> G[("🗄️ In-Memory JSON Database<br/>(Instant O(n) Search Ready)")]
    end

    subgraph ENGINE["3️⃣ Bill Lookup & Dispenser Engine"]
        H["🔎 User Enters Bill Number<br/>(e.g., HTL-101 / SCH-201)"] --> I{"⚡ Exact Match<br/>in Excel DB?"}
        G --> I
        B --> J
        B --> K
        I -- "✅ YES (Match Found)" --> J["🧾 Verified Bill Template<br/>(Customer Details + Total + Paid Badge)"]
        I -- "❌ NO (Not Found)" --> K["📄 Blank Bill Template<br/>(DATA NOT FOUND + Fillable Lines)"]
        J --> L["🖨️ ATM Thermal Dispenser Animation<br/>+ 1-Click Print / Save PDF"]
        K --> L
    end
