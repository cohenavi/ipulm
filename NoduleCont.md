# Prompt: Pulmonary Nodule Follow-Up & Volumetric Tracking Platform

Build a stateless, single-file clinical decision-support web application (`nodule-followup.html`) for longitudinal pulmonary nodule surveillance, designed to complement `index.html` (iPulm.com - Incidental Nodule Program).

## 1. Architecture & Privacy Requirements
- **Single-File, Zero Dependencies**: Deliver the entire application in one self-contained `.html` file using vanilla HTML, CSS, and JavaScript. No external CDNs, frameworks, fonts, or build steps.
- **Zero PHI Transmission or Storage**:
  - 100% client-side execution. No network requests, analytics, or external API calls.
  - No `localStorage`, `sessionStorage`, `IndexedDB`, or cookies. All data lives strictly in memory and resets on page reload (with a clear "Reset / New Patient" button).
  - Include a visible privacy badge in the header (e.g., "Stateless · No PHI Stored or Transmitted").

## 2. Visual Design & Color Palette
Match the clinical aesthetic of `index.html`:
- **Surfaces**: Canvas `#f3f6fa`, Surface `#ffffff`, Subtle `#f8fafc`, Muted `#f1f5f9`, Borders `#e2e8f0` / `#cbd5e1`
- **Typography**: System sans-serif (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) and monospace (`ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`) for dates, measurements, and calculated metrics.
- **Accent**: `#0369a1` (hover `#075985`, soft `#e0f2fe`, border `#bae6fd`)
- **Semantic Status Colors**:
  - Stable / Low risk: Text `#065f46`, Bg `#ecfdf5`, Border `#a7f3d0`, Dot `#10b981`
  - Indeterminate / Elevated: Text `#92400e`, Bg `#fffbeb`, Border `#fde68a`, Dot `#f59e0b`
  - Significant Growth / High risk: Text `#9f1239`, Bg `#fff1f2`, Border `#fecdd3`, Dot `#e11d48`
- **Layout**: Responsive `.app-shell` (`max-width: 1360px`), rounded cards (`10px`–`14px` radius) with subtle shadows, clean form controls, and a sticky/side-by-side summary & EHR note panel on desktop.

## 3. Core Functional Requirements

### A. Initial Discovery (Baseline Scan)
- **Discovery Date** (`date` input): Date of the initial CT where the nodule was first identified.
- **Baseline Nodule Characteristics**:
  - Nodule Type / Attenuation: Solid, Part-Solid, Ground-Glass (GGN)
  - Size / Diameter (mm): Mean diameter (or long × short axis with auto-calculated mean diameter)
  - Solid Component Size (mm, shown/enabled when Part-Solid is selected)
  - Volume ($\text{mm}^3$, optional direct entry or auto-estimated from diameter using spherical/ellipsoidal formula if not provided, clearly labeled as measured vs. estimated)
  - Location (e.g., RUL, RML, RLL, LUL, LLL)
  - Morphology / Margins (e.g., Smooth, Lobulated, Spiculated, Calcified)
  - Optional Notes (e.g., PET avidity, Fleischner baseline interval)

### B. Longitudinal Follow-Up Scans (Dynamic Repeatable Fields)
- Provide an **"+ Add Follow-Up CT"** button that appends a new follow-up scan entry.
- Each follow-up entry captures:
  - **Follow-Up CT Date** (`date` input)
  - **Nodule Characteristics** (same structured fields: Type/Attenuation, Diameter in mm, Solid Component in mm if Part-Solid, Volume in $\text{mm}^3$, Morphology, Notes)
  - Option to remove any added follow-up entry.
- Automatically sort or validate chronological order relative to the Discovery Date and previous scans, and display the **elapsed time** (days / months) from both the Discovery Date and the immediately preceding CT.

### C. Automated Change & Volumetric Calculations
For each follow-up scan (compared against **Baseline** and **Prior Scan**), calculate and display:
1. **Nodule Size Change**:
   - Absolute diameter change ($\Delta d$ in mm)
   - Percentage diameter change ($\%\Delta d$)
   - Solid component change (if Part-Solid)
2. **Volumetric Change**:
   - Absolute volume change ($\Delta V$ in $\text{mm}^3$)
   - Percentage volume change ($\%\Delta V$)
   - **Volume Doubling Time (VDT)** in days (when growth is positive: $\text{VDT} = \frac{\Delta t \cdot \ln(2)}{\ln(V_2 / V_1)}$), with clinical interpretation badges:
     - Rapid growth / High concern (e.g., VDT < 400 days or $\ge 25\%$ volume increase / $\ge 1.5\text{ mm}$ diameter increase)
     - Indeterminate / Borderline
     - Stable / Shrinking

### D. Visual Timeline & Summary Output
- **Longitudinal Timeline / Chart**: A clean inline SVG or HTML/CSS visual timeline showing Discovery Date through each Follow-Up CT, plotting diameter (mm) and/or volume ($\text{mm}^3$) over time.
- **EHR Plain-Text Note Generator**: Auto-generate a concise, copy-pasteable clinical summary note (with a one-click "Copy Note" button) summarizing the discovery date, each follow-up CT date, interval, size/volume measurements, $\Delta$ changes, and VDT.
