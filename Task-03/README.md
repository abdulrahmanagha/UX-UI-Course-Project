# UI/UX Design Course Project

## Task 3: Redesign & Low-Fidelity Prototype

### 📌 Task 3 Overview

* **Objective:** Redesign the selected hotel reservation website to resolve the usability problems identified in `Task 2`, and illustrate the improved layout and user flow through a **Hand-Drawn Low-Fidelity Prototype**.
* **Selected Website:** **Website 2: Park Plaza London Westminster Bridge** (`https://www.parkplazawestminsterbridge.com/`)
* **Reason for Selection:** Ranked **worst overall** in `Task 2` (**4.5/10 — Rank #3**), with 7 identified usability issues (including **1 Catastrophic issue [4/4]** that completely blocks booking completion and **3 Major issues [3/4]**), giving it the highest potential for structural improvement.
* **Standardized User Scenario (From Task 1):**
  * **User:** Mohammed (29, Software Engineer) and his younger brother (24) — **2 Adults / 0 Children**.
  * **Destination:** London, United Kingdom.
  * **Dates:** Friday, `January 15, 2027` to Monday, `January 18, 2027` (**3 Nights**).
  * **Essential Requirements:** 1 private room (Twin or Double) with a **Private En-suite Bathroom**.
  * **Target Budget:** `£130–£220/night` (`£390–£660` total for 3 nights, inclusive of taxes and mandatory charges).
  * **Preferred Requirements:** Free Wi-Fi, clear breakfast options, free/flexible cancellation, public transit access, and luggage storage info.
* **Mandatory Deliverable Format:** The low-fidelity prototype **must be hand-drawn** using simple shapes, boxes, labels, and arrows to demonstrate the layout and navigation between pages.

---

### 🧭 Consistent Header & Layout Rules (Required on All Sketches)

`Farah` and `Baraa` must follow the exact same header structure across every sketched page to satisfy **Consistency and Standards (H4)**:

```text
+---------------------------------------------------------------------------------+
| [LOGO: Park Plaza           |  Rooms | Offers | Restaurant & Bar | FAQs &       |
|  London Westminster Bridge] |                                      Policies     |
|                                                             [  Book a Room  ]   |
+---------------------------------------------------------------------------------+
```

* **Fixed Navigation Links:** Logo + `Rooms` + `Offers` + `Restaurant & Bar` + `FAQs & Policies` (adds direct access to cancellation terms, check-in/out times, and luggage storage) + one clear CTA button: `Book a Room`.
* **Sticky & High-Contrast Rule (add as a note beside the sketch):** The sticky header must have an **opaque background** with proper `z-index` layering to prevent page text from bleeding through during scroll (`P05`).
* **No Vanishing Links:** All primary navigation links must remain visible on **every subpage** (`P06`).
* **Standardized Breadcrumb:** Displayed directly below the header as `Home > Rooms > [Room Name]` (fixes the redundant `Home > Home` and singular `Room` trail in `P04` and `P06`).
* **Booking Progress Bar (Stepper — used on Baraa's booking pages):**
  `1. Search → 2. Rooms & Rates → 3. Guest Details → 4. Review & Confirm`

---

### 📋 The 7 Usability Problems to Address (Exact Match with Task 2)

| ID | Booking Stage | Usability Problem Description | Violated Nielsen Heuristic | Severity |
| :--- | :--- | :--- | :--- | :--- |
| **P01** | Stage 1: Homepage & Search Widget | The search widget wraps into two rows, pushing the primary `BOOK NOW` button below the fold; the header has an ambiguous `BOOK NOW` link (`href="#"`) next to an oversized teal menu icon, and no branch name appears in the search bar. | H6: Recognition Rather Than Recall | 3/4 (Major) |
| **P02** | Stage 1: Date Picker | The jQuery UI calendar overlaps the `OCCUPANCY` field, lacks a Month/Year dropdown, and closes after selecting Check-In instead of advancing to Check-Out. | H7: Flexibility and Efficiency of Use | 2/4 (Minor) |
| **P03** | Stage 1: Occupancy Popover | The `OCCUPANCY` popover clips the `ROOM 1` controls and `Done` button off the bottom of a laptop viewport, and uses faint low-contrast labels. | H8: Aesthetic and Minimalist Design | 2/4 (Minor) |
| **P04** | Stage 1→2: Search Submit & Copy | No nightly rates appear on the homepage, clicking `BOOK NOW` silently redirects to `radissonhotels.com` without warning, the breadcrumb reads `Home > Home`, and the copy misspells `Westminter`. | H1: Visibility of System Status | 3/4 (Major) |
| **P05** | Stage 2: Rooms Listing (`/rooms/`) | Body text bleeds over the dark sticky header on scroll; `/rooms/` lacks prices, filters, and explicit private bathroom tags; room descriptions are truncated (`Smart[...]`); and `+ View all amenities` navigates away instead of expanding inline. | H4: Consistency and Standards | 3/4 (Major) |
| **P06** | Stage 2–3: Detail & Policy Nav | Top header links disappear on room detail pages, selected dates reset to defaults, the breadcrumb reads `Home > Room > Studio Rooms`, and there is no standalone FAQ, Cancellation Policy, or Luggage Storage page. | H3: User Control and Freedom | 2/4 (Minor) |
| **P07** | Stage 2–4: External Booking Engine | After submitting valid search parameters, `radissonhotels.com` blocks access with an `Access Restricted` anti-bot warning and cookie modal, preventing live rate comparison and checkout completion with no recovery path. | H9: Help Users Recognize, Diagnose, and Recover from Errors | 4/4 (Catastrophe) |

---

### 👥 Detailed Team Task Distribution

#### 1. Abdulrahman — *Team Leader & Problem-to-Solution Mapping*

**Responsibilities:**
1. **Task 3 Introduction & Selection Rationale:** Summarize the goal of Task 3 and justify selecting `Park Plaza London Westminster Bridge` based on `Task 2` results (`4.5/10`, 1 Catastrophe `4/4`, 3 Major `3/4`).
2. **Problem-to-Solution Matrix:** Document all 7 problems (`P01–P07`), clearly explaining:
   * What the problem is and its **User Impact**.
   * The proposed **Design Solution** for each problem.
3. **Team Leadership & QA:**
   * Ensure `Farah` and `Baraa` follow the consistent header, button labels, and wireframe reference guides (`Part 1` + `Part 2`).
   * Review all deliverables and compile the final Task 3 submission.

**Deliverable:**
* Written section containing the Introduction + Website Selection Rationale + Problem-to-Solution Matrix (`P01–P07`).
* Compiled and proofread final Task 3 document.

---

#### 2. Farah — *Hand-Drawn Sketches: Entry & Search Flow*

**Responsibilities:**
Create the **hand-drawn low-fidelity prototype** for the entry and search stages, addressing **`P01`, `P02`, `P03`, and `P04`**:

1. **Screen 1: Redesigned Homepage**
   * Use the **Consistent Header** above (remove the ambiguous `href="#"` link and oversized menu icon).
   * Keep the **search widget in one compact horizontal row** visible above the fold, showing the branch name (`Park Plaza London Westminster Bridge`) and a clear primary CTA button: `Search Availability` (`P01`).
   * Display indicative pricing (`From £___/night`), fix the breadcrumb, and correct the spelling of `Westminster` (`P04`).
   * Clearly indicate an integrated booking flow or add an explicit redirect notice if leaving the site (`P04`).
2. **Screen 2: Search Form, Date Picker & Occupancy Popover**
   * Sketch the **Date Picker** anchored cleanly below the inputs (no overlap with `OCCUPANCY`), with **Month/Year dropdowns** and automatic focus transition from Check-In to Check-Out (`P02`).
   * Note on Jan 2027 dates: **Jan 15, 2027 is Friday (`F`)** and **Jan 18, 2027 is Monday (`M`)**.
   * Sketch the **Occupancy Popover** sized to fit above the viewport bottom with a visible `Done` button and high-contrast labels (`P03`).
3. **Labels & Arrows:** Draw navigation arrows showing the flow from the Homepage to the Available Rooms page, labeling each fix (e.g., `[Fix P01]`).

**Deliverable:**
* Clear, well-lit photos of the hand-drawn sketches for Screens 1 & 2.
* Short description (3–5 lines per screen) summarizing the improvements.

---

#### 3. Baraa — *Hand-Drawn Sketches: Rooms, Comparison, Error Recovery & Summary*

**Responsibilities:**
Create the **hand-drawn low-fidelity prototype** for the room selection, comparison, booking review, and error recovery stages, addressing **`P05`, `P06`, and `P07`**:

1. **Screen 3: Available Rooms Page (`/rooms/`)**
   * Use the **Consistent Header** marked as an **Opaque Sticky Header** to prevent text bleeding on scroll (`P05`).
   * Add a **Room Filter Bar** (e.g., `Price`, `Bed Type`, `Private Bathroom`, `Breakfast`, `Free Cancellation`).
   * Sketch **complete, non-truncated room cards** displaying `From £___/night` (plus 3-night total), clear badges (`Twin/Double`, `Private En-suite Bathroom`, `Free Wi-Fi`), and an inline expandable `+ View All Amenities` accordion (`P05`).
2. **Screen 4: Room Details & Price Comparison**
   * Keep **all header links visible**, persist the selected dates (`Jan 15–18, 2027, 2 Adults`) without resetting them to defaults, and fix the breadcrumb to `Home > Rooms > Superior Twin Room` (`P06`).
   * Add a **Rate Comparison Table** (Room Only / Non-Refundable vs. Breakfast Included / Free Cancellation).
   * Display clear links/footer access for **FAQs, Cancellation Policy, and Luggage Storage** (`P06`).
3. **Screen 5: Booking Summary & Error Fallback State**
   * Sketch the **Booking Summary & Final Review page** before payment (room name, dates, guests, itemized total incl. taxes, cancellation rules) with clear **`Edit Booking`** and `Confirm Booking` buttons.
   * Sketch a compact **Error Alert & Recovery State** solving `P07`: prioritize an integrated on-site booking flow, and show a helpful fallback banner with a Retry option plus direct phone/email contact details if a technical restriction occurs.

**Deliverable:**
* Clear, well-lit photos of the hand-drawn sketches for Screens 3, 4, & 5.
* Short description (3–5 lines per screen) explaining the improvements and navigation arrows.

---

#### 4. Abdullah — *Nielsen's Heuristics Justification & UX Impact*

**Responsibilities:**
1. **Heuristics Mapping (H1–H10):** Take every major design improvement created by `Farah` and `Baraa` and produce a structured table/section explaining:
   * Problem ID (`P01`–`P07`).
   * The exact design improvement shown in the hand-drawn prototype.
   * Which of **Jakob Nielsen’s 10 Usability Heuristics** it addresses.
   * How it improves the **User Experience (UX)** (making the booking easier, faster, and more understandable).
2. **Editing & Error Recovery Summary:** Briefly explain how the redesigned interface lets users easily edit their booking details without losing input and recover from errors instead of hitting a dead end (`P06`, `P07`).

**Deliverable:**
* Written **Heuristics Mapping & UX Justification** section and table covering all 7 problems (`P01–P07`).

---

### 🔄 Execution Workflow

1. **Step 1 (Parallel Work):**
   * `Abdulrahman` writes the Introduction, Selection Rationale, and Problem-to-Solution Matrix.
   * `Farah` sketches Screens `1` & `2` by hand using the Consistent Header and wireframe guides.
   * `Baraa` sketches Screens `3`, `4`, & `5` by hand using the Consistent Header, Stepper, and wireframe guides.
2. **Step 2 (Sequential):**
   * `Abdullah` reviews the completed sketches and solutions, then writes the Nielsen's Heuristics justification and UX impact analysis.
3. **Step 3 (Final Assembly):**
   * `Abdulrahman` compiles all sections, checks the Final Deliverables Checklist below, and prepares the final submission.

---

### ✅ Final Deliverables Checklist

* [ ] Selected **one website only**: `Park Plaza London Westminster Bridge` with clear justification from `Task 2`.
* [ ] All 7 problems (`P01–P07`) match the exact findings in `Task 2`.
* [ ] Every problem includes: description + user impact + proposed design solution.
* [ ] Redesign explicitly improves navigation, booking form clarity, room/price/facility display, button visibility, and editing/error correction.
* [ ] The low-fidelity prototype is **hand-drawn** (not a digital mockup).
* [ ] All photos are clear, well-lit, neatly cropped, and show labels and navigation arrows between pages.
* [ ] Every major improvement is mapped to one of **Nielsen’s 10 Usability Heuristics** with a clear UX explanation.
* [ ] All 4 team members' names and student IDs are listed on the cover page.