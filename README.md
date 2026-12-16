# 🌾 CropCUE — Farmer Field Desk

**Connecting Farmers to Better Opportunities**

CropCUE is a lightweight, multilingual agricultural market intelligence and demand-pooling platform built to help small farmers maximize net earnings by connecting them directly with buyers, live mandi insights, and shared transport.

🔗 **Live Prototype:** [https://vercel.app](https://vercel.app)  
🎥 **Demo Video:** [Watch on YouTube](https://youtu.be)

---

## 🚨 The Problem

**Farmers sell at the wrong time, place, and price.**

Smallholder farmers frequently sell their harvest at local mandi rates without visibility into better prices in nearby markets. Combined with high individual transport costs and lack of storage or weather foresight, farmers lose substantial income every cycle and suffer **20–30% post-harvest losses**.

---

## 💡 Our Solution

CropCUE replaces guesswork with an accessible, all-in-one **Farmer Field Desk** that brings farmers, buyers, and transport providers onto a single platform:

* **True Net-Profit Calculation:** Instead of comparing misleading gross rates, farmers see exact net earnings after subtracting transportation, handling, and holding costs.
* **Demand Pooling & Shared Logistics:** Nearby farmers can pool produce into shared transport batches, splitting travel costs and unlocking higher-paying distant markets.
* **Actionable Field Intelligence:** Combines mandi price comparisons with localized weather alerts so farmers know *when* to harvest, hold, or sell.
* **Zero-Barrier Accessibility:** Designed with full multilingual support (**English**, **Hindi**, and **Kannada**) and an ultra-lightweight architecture that loads instantly even on low-bandwidth rural connections.

---

## ⚙️ How It Works

1. **Enter Harvest & Location:** Select the crop, quantity, and preferred language (English, Hindi, or Kannada).
2. **Compare Net Deals:** View offers from multiple buyers and nearby mandis ranked by *actual take-home profit* after logistics deductions.
3. **Pool Transport & Sell:** Join or create a demand pool with neighboring farmers to share transport and lock in the best deal.

---

## ✨ Key Features

* **Net Earnings Calculator:** Transparent breakdown of gross offer vs. transport, handling, and holding expenses.
* **Demand Pooling Engine:** Connects farmers with transport providers and aggregates shipments to cut travel overhead.
* **Mandi & Buyer Marketplace:** Direct comparison of multiple verified buyer offers in one view.
* **Weather & Spoilage Alerts:** Timely weather advisories to protect harvests and prevent post-harvest losses.
* **Multilingual Interface:** Seamless switching between **English**, **Hindi**, and **Kannada**.

---

## 🛠️ Tech Stack & Architecture

CropCUE is engineered as a **zero-dependency, static single-file HTML/CSS/JS bundle** built for instant load times and offline resilience in rural field environments:

* **Frontend & Client State:** HTML5 & Inline JavaScript (ES6+) handling client-side state persistence (`localStorage` for user sessions, active demand pools, and pending states), navigation restoration, and automatic light/dark mode detection.
* **Styling & Responsive UI:** Compiled **Tailwind CSS** utility layer combined with custom CSS variables, Flexbox layouts, and fluid typography (`clamp()`) for mobile-first field usability.
* **Self-Contained Assets:** All icons and illustrations are embedded as inline Base64 Data-URI SVGs, eliminating external asset requests.
* **Sandboxed & Offline-Ready:** Configured with a strict Content Security Policy (`connect-src 'none'`) so the core field desk operates reliably as a standalone bundle without fragile external dependencies.
* **Hosting:** Deployed on **Vercel**.

---

## 📈 Expected Impact

* **Higher Farmer Income:** Eliminates blind local selling by surfacing higher-margin buyers and transparent cost breakdowns.
* **Reduced Logistics Costs:** Shared demand pooling lowers per-farmer transport expenses.
* **Less Post-Harvest Waste:** Better market timing and weather visibility directly target the **20–30% post-harvest loss** gap.

---

## 🚀 Running Locally

Because CropCUE is built as a self-contained bundle, judges and developers can run it in seconds with zero setup:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Open the project folder:**
   ```bash
   cd CropCue
   ```
3. **Launch the app:**
   Double-click `index.html` (or open it in any web browser)—no Node.js installation, build tools, or API keys required.

---

## 🔮 Future Scope

* SMS / WhatsApp bot alerts for farmers using basic feature phones.
* Verified digital escrow and instant UPI settlement upon delivery confirmation.
* Integration with live government e-NAM / Agmarknet mandi APIs for real-time price feeds.
  
