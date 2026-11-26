# 🩸 Khoon — Lahore Blood Connect

**Live App:** [khoon-lahore.streamlit.app]([https://streamlit.app](https://khoon-lahore.streamlit.app/))  
**Donor Registration Form:** [Register via Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSd3krS-WmWd_lShF0ERhxWOzqUmDhXoEZpE5gnjm0FRC2UNYQ/viewform)

A lightweight, real-time web application built to help patients and families in Lahore locate verified, medically compatible blood donors during urgent blood shortages.

---

## 📌 Problem & Motivation
During medical emergencies in Lahore, finding a matching blood donor often depends on scattered WhatsApp forwards and unverified social media posts—wasting critical time and risking ineligible matches. **Khoon – Lahore Blood Connect** centralizes donor discovery with automated eligibility filtering, ABO/Rh compatibility matching, and one-click WhatsApp outreach.

## ✨ How It Works & Key Features
1. **Self-Service Donor Onboarding (Google Forms):**  
   Volunteers register through the linked **Khoon – Donor Registration** form by providing their name, blood group, Lahore area, last donation timeframe, WhatsApp number, and explicit consent.
2. **Automated Safety & Eligibility Filtering:**  
   Every entry synced from the backing Google Sheet is validated in Python before appearing in search results. A donor is only listed if they meet all five criteria:
   * **Age:** `18+` (`Yes`)
   * **Availability:** `Willing to donate` (`Yes`)
   * **Consent:** `Agree to register` (`Yes`)
   * **Safe Donation Interval:** Last donated `Never` or `More than 3 months ago`
   * **Admin Verification:** Manually reviewed and marked `Approved = Yes`
3. **ABO / Rh Blood Compatibility Engine:**  
   Maps the patient's required blood type (`O-` through `AB+`) to all medically compatible donor groups and automatically prioritizes **Exact Match** donors at the top of the list ahead of compatible universal donors.
4. **Lahore Area-Based Search:**  
   Filters available donors across major Lahore localities (*DHA, Johar Town, Model Town, Gulberg, Cantt,* and *Other*).
5. **One-Click WhatsApp Outreach (`wa.me`):**  
   Automatically formats Pakistani phone numbers (`03xx...` → `923xx...`) and generates pre-filled, URL-encoded WhatsApp messages so families can contact donors immediately.
6. **Privacy & Data Removal Support:**  
   Includes a dedicated support channel (`khoonlahore.support@gmail.com`) allowing donors to update or remove their listing at any time.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Frontend & Hosting:** Streamlit, Streamlit Community Cloud
* **Data Pipeline:** Google Forms + Published Google Sheets CSV Feed (`urllib.request`, `csv`, `io`, `@st.cache_data` with 60s TTL)
* **Messaging Integration:** WhatsApp Click-to-Chat URL Scheme (`urllib.parse`, `wa.me`)

## 🚀 Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd khoon-lahore
   ```
2. **Install Streamlit:**
   ```bash
   pip install streamlit
   ```
3. **Add your Google Sheet CSV secret:**  
   Create `.streamlit/secrets.toml` in the project root:
   ```toml
   SHEET_CSV_URL = "your_published_google_sheet_csv_url"
   ```
4. **Start the app:**
   ```bash
   streamlit run app.py
   ```


## ⚠️ Disclaimer
This is an independent student-built community project and **not** an official emergency medical service. For life-threatening emergencies in Punjab, always call **Rescue 1122**.

---
Built by **Muhammad Rehan Javed** | [GitHub]([https://github.com](https://github.com/scoutfossil10/khoon-lahore)) • [LinkedIn]([https://linkedin.com](https://www.linkedin.com/in/muhammad-rehan-javed-847701211/))
