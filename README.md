<!-- ==================== PURE VECTOR SVG HERO BANNER ==================== -->
<div align="center">
  <img src="hero-banner.svg" width="100%" alt="Zero-Cost Smart Billing System Banner" />
</div>

<br/>

<!-- ==================== ACTION & TRUST BADGES ==================== -->
<div align="center">
  <a href="https://maheshwarofficial.github.io/zero-cost-billing-system/" target="_blank">
    <img src="https://img.shields.io/badge/🚀_LAUNCH_LIVE_APP-1D4ED8?style=for-the-badge&logoColor=white" height="32" />
  </a>
  <img src="https://img.shields.io/badge/COST-₹0_LIFETIME_FREE-059669?style=for-the-badge" height="32" />
  <img src="https://img.shields.io/badge/DATA_PRIVACY-100%25_YOUR_GOOGLE_DRIVE-0F172A?style=for-the-badge" height="32" />
  <a href="https://wa.me/918709828459?text=Hi%20Maheshwar%2C%20I%20saw%20your%20Zero-Cost%20Billing%20System%20on%20GitHub%20and%20want%20to%20get%20a%20custom%20software%20built." target="_blank">
    <img src="https://img.shields.io/badge/💬_CUSTOM_SOFTWARE_ON_WHATSAPP-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" height="32" />
  </a>
</div>

<br/>

> **💡 Zero-Cost Promise:** This is a **100% free, serverless, lifetime zero-payment billing software** built for **Hotels, Schools, and Small Businesses**. No monthly subscription, no hidden renewal fees in the future, and no third-party server holding your business records.

---

### ⚡ Why This ₹0 Software Is Fast, Useful & Lifetime Free

Most billing software charges **₹3,000–₹15,000/year** in subscriptions and locks your customer data inside their paid servers. This system removes all recurring costs forever:

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🚀 Fast &amp; Practical for Daily Operations</h4>
      <ul>
        <li><b>3-in-1 Single-Page App:</b> Instant switching between <b>Print Bill</b>, <b>Billing Entry</b>, and <b>Admin Panel</b> with zero page reloads.</li>
        <li><b>Smart Auto-Calculation:</b> Automatic <b>Subtotal + GST (0%, 5%, 12%, 18%) = Grand Total</b> calculation.</li>
        <li><b>Live UPI Payment QR:</b> Generates an instant scannable UPI QR (GPay / PhonePe / Paytm) directly on the receipt.</li>
        <li><b>1-Click WhatsApp Bill Share:</b> Sends a cleanly formatted digital bill straight to the customer's WhatsApp.</li>
        <li><b>Smart Fallback Dispenser:</b> Matched bill numbers print verified bills; unmatched numbers dispense a <b>Blank Bill (<code>DATA NOT FOUND</code>)</b> for manual entry.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>💰 ₹0 Forever — No Future Payments</h4>
      <ul>
        <li><b>₹0 Hosting Cost:</b> Runs statically on GitHub Pages or directly from your local PC/mobile browser.</li>
        <li><b>₹0 Database Cost:</b> Powered by your own free <b>Google Sheets + Google Apps Script</b> backend.</li>
        <li><b>₹0 Lock-In or Renewals:</b> Even 5 years from now, you never have to pay any subscription or license fee to keep using it or accessing your data.</li>
        <li><b>Plug &amp; Play Deployment:</b> Anyone can use this software immediately — just paste your Apps Script Web App URL in the Admin Panel.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🛡️ How Your Business Data Stays 100% Protected

* **🔒 100% Ownership in Your Google Drive:** Every bill you enter is saved directly into **your own private Google Sheet**. No external company or developer can view, sell, or delete your records.
* **🔐 Password-Protected Admin Control:** Branding (Hotel/School Name, Address), Google Sheet URL, and UPI ID settings are locked behind an Admin Password (default: `BILL2026`, easily changeable in code).
* **💾 Offline LocalStorage Backup:** Even if internet drops temporarily, recent bills remain cached safely in your browser and sync smoothly.
* **📊 1-Click Excel (`.xlsx`) Export & Import:** Download your entire billing database as an Excel file anytime for accounting, CA filing, or offline backup.

---

### 🗺️ Complete System Architecture & Working Chart

Here is the end-to-end visual pipeline showing how **Billing Entry**, **Google Sheets Backend**, **Admin Control**, and **Thermal Bill Printing** work together automatically:

```mermaid
flowchart TD
    subgraph ADMIN["🔐 1. Admin Control Panel (Password: BILL2026)"]
        A1["🏨 Set Hotel / School Name<br/>+ Address &amp; UPI ID"] --> A2[("💾 Browser LocalStorage<br/>(Persistent Config)")]
        A3["🔗 Paste Google Apps Script<br/>Web App URL"] --> A2
    end

    subgraph ENTRY["📝 2. Billing Entry Page"]
        B1["✍️ Enter Guest / Student Details<br/>+ Subtotal + GST (%)"] --> B2["🧮 Auto-Calculate<br/>GST &amp; Grand Total"]
        B2 --> B3["📤 HTTP POST Request<br/>(Auto-Creates Sheet Columns)"]
        B3 --> DB[("☁️ Your Private Google Sheet<br/>(100% Owned &amp; Protected Data)")]
        B2 --> CACHE[("⚡ Local Browser Cache<br/>+ 1-Click .XLSX Export")]
    end

    subgraph PRINT["🖨️ 3. Customer Bill Print &amp; Dispenser Page"]
        C1["🔎 Enter Bill Number<br/>(e.g., HTL-101 / SCH-201)"] --> C2{"⚡ Bill Number Match<br/>in Google Sheet / Cache?"}
        DB -->|Live GET Sync| C2
        CACHE --> C2
        A2 --> D1
        A2 --> D2

        C2 -- "✅ YES (Match Found)" --> D1["🧾 Verified Customer Bill<br/>+ GST Breakdown + Live UPI QR"]
        C2 -- "❌ NO (Not Found)" --> D2["📄 Blank Bill Receipt<br/>(Stamped: DATA NOT FOUND)"]

        D1 --> OUT["🖨️ 80mm Thermal / PDF Print<br/>💬 1-Click WhatsApp Share"]
        D2 --> OUT
    end
