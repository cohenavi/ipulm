# Prompt for AI App Builder (WordPress / Static Web Server Deployment)

Build a fast, clinical decision-support web application designed for a medical provider running an **Incidental Pulmonary Nodule Clinic**. The app must calculate malignancy risk, determine standard-of-care Fleischner Society guidelines, render a visual follow-up timeline, and generate a plain-text clinical note ready to paste into Epic EHR.

## 1. WordPress & Web Server Deployment Architecture

* **Single-File Standalone Bundle (`index.html`):** Output the entire application as **one self-contained `index.html` file** containing all HTML, inline CSS, and vanilla JavaScript. **Do not** require Node.js, npm, React build pipelines, bundlers, or external local asset folders.
* **CDN-Only Dependencies (Optional):** Use Tailwind CSS via CDN (`https://cdn.tailwindcss.com`) or clean embedded CSS so the file runs immediately upon upload without compiling.
* **WordPress Subdirectory & Iframe Ready:**
  * Ensure all paths and scripts are 100% relative/self-contained so the file can be dropped directly into a subfolder on the web server (e.g., `yourdomain.com/nodule-clinic/index.html`) via FTP/cPanel File Manager without conflicting with WordPress's root `.htaccess` or PHP routing.
  * Ensure responsive container sizing with no fixed viewport locks (`100vh` traps) so it can also be cleanly embedded inside a WordPress page via a Custom HTML block (`<iframe src="/nodule-clinic/index.html" ...></iframe>`) without double scrollbars or layout clipping.
* **Zero Data Storage (Strict Statelessness & HIPAA-Safe Design):** The application must run 100% client-side in active browser RAM. **Do not** use `localStorage`, `sessionStorage`, cookies, IndexedDB, PHP sessions, WordPress database calls, or any external analytics/tracking scripts.
* **Session Reset:** Include a prominent **"Reset / Next Patient"** button in the header that immediately wipes all inputs and outputs from active memory.

## 2. User Inputs (Left Panel)

Create a streamlined, intuitive input form grouped logically:

1. **Discovery Date:** Date picker (defaults to today's date) representing the initial scan date.

2. **Patient & Clinical Factors:**
   * **Age:** Numeric input (years).
   * **Smoking History:** Toggle/Radio (`No` = 0, `Yes (Current or Former)` = 1).
   * **Extrathoracic Cancer Diagnosis ≥5 Years Prior:** Toggle/Radio (`No` = 0, `Yes` = 1).

3. **Nodule Characteristics (for Risk Calculator & Fleischner):**
   * **Nodule Dimensions (mm):**
     * Include a mode toggle: **`2 Dimensions (Short & Long Axis)`** (default) vs. **`3 Dimensions (Short, Long & Craniocaudal/3rd Axis)`**.
     * **2D Mode Inputs:** Numeric inputs for **Short-Axis Diameter (mm)** and **Long-Axis Diameter (mm)**.
     * **3D Mode Inputs:** Numeric inputs for **Short-Axis Diameter (mm)**, **Long-Axis Diameter (mm)**, and **3rd Axis / Craniocaudal Diameter (mm)**.
     * **Live Computed Readouts (displayed clearly beneath the dimension inputs):**
       * **Average Diameter (rounded to nearest whole mm):** $\text{round}\left(\frac{\text{Short Axis} + \text{Long Axis}}{2}\right)$ — *Use this rounded whole-number average diameter as the `diameter_mm` input for both the SPN Malignancy Risk Score and the Fleischner Society size thresholds.*
       * **Estimated Nodule Volume (only displayed when 3D mode is active and all 3 axes are entered):** Calculate using the standard ellipsoid volume formula:
         $$\text{Volume (mm}^3\text{)} = \text{round}\left(\frac{\pi}{6} \times \text{Axis}_1 \times \text{Axis}_2 \times \text{Axis}_3\right)$$
         *(Display alongside the Fleischner volume reference tiers: `<100 mm³`, `100–250 mm³`, `>250 mm³`).*
   * **Upper Lobe Location:** Toggle/Radio (`No` = 0, `Yes` = 1).
   * **Spiculated Margins:** Toggle/Radio (`No` = 0, `Yes` = 1).
   * **Nodule Consistency / Type:** Dropdown/Segmented control (`Solid`, `Ground-Glass (GGN)`, `Part-Solid`).
     * *Conditional Input:* If `Part-Solid` is selected, show an optional input for **Solid Component Size (mm)** (noting that persistent solid components ≥6 mm warrant heightened suspicion).
   * **Multiplicity:** Toggle (`Single` vs. `Multiple`).
   * **Clinical Risk Tier Override:** Auto-select **High Risk** if the calculated baseline SPN Malignancy Risk Score is **>5%** (or if the user toggles a manual override for heavy smoking/suspicious morphology), otherwise default to **Low Risk**.

4. **Optional FDG-PET/CT Integration:**
   * Toggle: **"Include FDG-PET/CT Results?"** (Off by default).
   * If toggled On, display a selector for **FDG Avidity / Uptake**:
     * `Faint uptake` (+2.322)
     * `Moderate uptake` (+4.617)
     * `Intense uptake` (+4.771)

## 3. Clinical Calculation Engine

### A. Solitary Pulmonary Nodule (SPN) Malignancy Risk Score

Calculate dynamically as inputs change, using `diameter_mm` = $\text{round}\left(\frac{\text{Short Axis} + \text{Long Axis}}{2}\right)$:

1. **Baseline Malignancy Probability (Mayo Clinic Model):**
   $$x = (0.0391 \times \text{age}) + (0.1274 \times \text{diameter\_mm}) + (0.7917 \times \text{smoker}) + (1.3388 \times \text{cancer}) + (0.7838 \times \text{upper\_lobe}) + (1.0407 \times \text{spiculation}) - 6.8272$$
   $$\text{Probability (\%)} = 100 \times \frac{e^x}{1 + e^x}$$

2. **Post-PET Malignancy Probability (Herder Model — if PET toggle is active):**
   * Let $P_{\text{decimal}} = \frac{\text{Baseline Probability (\%)}}{100}$ (e.g., `0.12` for `12%`).
   * Let $\text{PET\_points} = 2.322$ (Faint), $4.617$ (Moderate), or $4.771$ (Intense).
     $$y = -4.739 + (3.691 \times P_{\text{decimal}}) + \text{PET\_points}$$
     $$\text{Post-PET Probability (\%)} = \frac{100}{1 + e^{-y}}$$

*(Note: Use the Post-PET Probability for downstream triage thresholds if PET is enabled; otherwise use Baseline Probability).*

### B. Clinical Management Triage Rules

* **If Malignancy Risk is 0% – 5%:**
  * Display badge: **Low Probability (≤5%) — Surveillance per Fleischner Society Guidelines**.
* **If Malignancy Risk is >5%:**
  * Display badge: **Elevated Probability (>5%) — Additional Workup Recommended**.
  * Provide interactive checkboxes so the provider can select which workup steps they are ordering for this patient (to populate into the Epic note):
    * `[ ] Short-Term Surveillance CT`
    * `[ ] PET/CT`
    * `[ ] Blood Markers / Biomarkers`
    * `[ ] Tissue Biopsy (CT-guided / Navigational Bronchoscopy)`
    * `[ ] Thoracic Surgery Consultation`
    * `[ ] Empiric Stereotactic Radiation (SBRT)`
    * `[ ] Multidisciplinary Tumor Board Discussion`

### C. Fleischner Society Guideline Decision Matrix

Implement the exact 2017 Fleischner logic using the rounded average diameter (with a note that guidelines apply to incidental nodules in patients ≥35 years without known active malignancy or immunosuppression):

* **SOLID — SINGLE:**
  * **<6 mm (<100 mm³):**
    * *Low-risk:* No routine follow-up required.
    * *High-risk:* Optional CT at 12 months (particularly with suspicious morphology and/or upper lobe location).
  * **6–8 mm (100–250 mm³):**
    * *Low-risk:* CT at 6–12 months, then consider CT at 18–24 months.
    * *High-risk:* CT at 6–12 months, then CT at 18–24 months.
  * **>8 mm (>250 mm³):**
    * *Low-risk & High-risk:* Consider CT at 3 months, PET-CT, or tissue sampling.

* **SOLID — MULTIPLE:**
  * **<6 mm (<100 mm³):**
    * *Low-risk:* No routine follow-up required.
    * *High-risk:* Optional CT at 12 months.
  * **6–8 mm (100–250 mm³):**
    * *Low-risk:* CT at 3–6 months, then consider CT at 18–24 months.
    * *High-risk:* CT at 3–6 months, then CT at 18–24 months.
  * **>8 mm (>250 mm³):**
    * *Low-risk & High-risk:* CT at 3–6 months, then consider CT at 18–24 months.
  * *Footnote:* When multiple nodules are present, the most suspicious nodule guides individualized management.

* **SUBSOLID — SINGLE GROUND-GLASS (GGN):**
  * **<6 mm (<100 mm³):** No routine follow-up required.
  * **≥6 mm (>100 mm³):** CT at 6–12 months, then if persistent, CT every 2 years until 5 years.

* **SUBSOLID — SINGLE PART-SOLID:**
  * **<6 mm (<100 mm³):** No routine follow-up required *(note: part-solid nodules cannot be discerned as such when <6 mm)*.
  * **≥6 mm (>100 mm³):** CT at 3–6 months, then if persistent and solid component remains <6 mm, annual CT until 5 years. (Flag if solid component is ≥6 mm: *Highly suspicious—consider further diagnostic evaluation*).

* **SUBSOLID — MULTIPLE:**
  * **<6 mm (<100 mm³):** CT at 3–6 months, then if stable, consider CT at 2 and 4 years in high-risk patients.
  * **≥6 mm (>100 mm³):** CT at 3–6 months, then subsequent management based on the most suspicious nodule(s).

## 4. Output Dashboard (Right Panel)

1. **Risk Score & Triage Summary Cards:**
   * Large, clear display of **Baseline Risk %** (and **Post-PET Risk %** if applicable) with color-coded visual indicators (Green for ≤5%, Amber/Red for >5%).
   * Clear statement of the **Fleischner Recommendation** and **Clinical Triage Action**.

2. **Interactive Follow-Up Timeline Graphic:**
   * Render a clean horizontal visual timeline (using inline SVG or styled HTML/CSS milestone nodes) anchored to the user-entered **Discovery Date**.
   * Automatically calculate and display exact target calendar dates/windows (e.g., `+3 months`, `+6–12 months`, `+18–24 months`, `+5 years`) based on the active Fleischner recommendation (and/or `3 months` if Short-Term Surveillance is checked under >5% workup).
   * Display both the interval label (e.g., *"6–12 Month Follow-Up CT"*) and the calculated calendar date range (e.g., *"Jun 3, 2027 – Dec 3, 2027"*).

3. **Epic EHR Plain-Text Note Generator:**
   * Provide a dedicated read-only/editable `<textarea>` containing a cleanly formatted, **strictly plain-text note** (no markdown asterisks, no hashtags, no HTML symbols, no emojis) ready for direct copy-pasting into Epic.
   * **Conditional Size & Volume Formatting Rule:**
     * If **2D mode** is used (volume is not calculated), display only the two dimensions and the rounded average diameter (e.g., `Nodule Size: 8 mm x 10 mm (Average: 9 mm) (Single, Solid)`). Do **not** include a volume line or placeholder.
     * If **3D mode** is used and volume is calculated, include all three dimensions, the rounded average diameter, and the calculated volume (e.g., `Nodule Size: 8 mm x 10 mm x 9 mm (Average: 9 mm; Estimated Volume: 377 mm3) (Single, Solid)`).
   * Include a **"Copy to Clipboard"** button with a temporary `"Copied!"` confirmation badge (using `navigator.clipboard.writeText` with a `document.execCommand('copy')` fallback so it works reliably inside WordPress iframes).
   * **Note Structure:**

     ```text
     INCIDENTAL PULMONARY NODULE CLINIC EVALUATION
     
     Nodule Discovery Date: [MM/DD/YYYY]
     Patient & Nodule Profile:
     - Age: [X] years
     - Smoking History: [Yes/No]
     - Prior Extrathoracic Cancer (>=5 yrs): [Yes/No]
     - Nodule Size: [If 2D: [Short] mm x [Long] mm (Average: [Avg] mm)] [If 3D: [Short] mm x [Long] mm x [3rd] mm (Average: [Avg] mm; Estimated Volume: [Vol] mm3)] ([Single/Multiple], [Solid/Ground-Glass/Part-Solid])
     - Location: [Upper Lobe / Non-Upper Lobe]
     - Margins: [Spiculated / Non-spiculated]
     
     Malignancy Risk Assessment:
     - Estimated Malignancy Risk (Mayo Model): [X.X]%
     [If PET included: - Post-FDG-PET Malignancy Risk (Herder Model): [X.X]% ([Faint/Moderate/Intense] uptake)]
     - Risk Stratification: [Low Risk (<=5%) / High Risk (>5%)]
     
     Guideline & Clinical Recommendations:
     - Fleischner Society Recommendation: [Exact Fleischner text]
     - Management Plan: [Surveillance per Fleischner guidelines OR Selected >5% workup items]
     
     Recommended Imaging Timeline:
     - Baseline Scan: [MM/DD/YYYY]
     - [Milestone 1 Label]: [Calculated Date or Date Range]
     - [Milestone 2 Label]: [Calculated Date or Date Range]
     ```

4. **Collapsible Reference Drawer ("Fleischner Practical Points & Measurement Criteria"):**
   * Add a clean accordion/drawer at the bottom containing the technical imaging parameters (thin slices ≤1.5 mm, lung windows, axial measurement, rounding to nearest mm, ≥2 mm growth threshold, and perifissural nodule exceptions) so the provider can verify imaging standards without cluttering the primary workspace.
