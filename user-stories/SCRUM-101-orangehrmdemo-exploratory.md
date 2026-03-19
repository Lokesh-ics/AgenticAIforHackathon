

---

## **User Story: SCRUM‑103 Infinite.com Exploratory Testing**

**Title:** Exploratory Testing of Core Functional Areas on Infinite.com

**As a** QA tester
**I want** to perform exploratory testing on key sections of the Infinite.com website
**So that** I can uncover usability issues, content inconsistencies, navigation problems, and UI/UX defects before deeper QA activities

---

### **Description**

Infinite.com is a corporate website for **Infinite Computer Solutions**, a global digital engineering and IT services company offering cloud, AI, data, cybersecurity, and other enterprise solutions. ([Infinite Computer Solutions][1])

Exploratory testing in this context will involve interacting with key pages to evaluate navigation, content clarity, responsiveness, and user flows *without predefined scripts*, allowing the tester to observe real‑world behavior and unexpected issues.

---

### **Acceptance Criteria**

The exploratory testing session *must cover* the following 4 areas:

1. **Homepage Navigation**
2. **Services Overview**
3. **Contact & Support**
4. **Company Information**

Each tested area should include **observations of UI responsiveness, broken links, layout issues, readability, and interactive elements**.

---

### **Test Focus Areas**

#### **1. Homepage Navigation**

**Objectives:**

* Validate that the homepage loads successfully without errors.
* Explore main navigation menus and scroll‑through content.
* Check responsiveness and layout on different screen sizes.

**What to Observe:**

* Load time and content rendering.
* Menu links pointing to other pages.
* Missing images or broken links.
* Sticky header/menu behavior.

---

#### **2. Services Overview**

**Objectives:**

* Review the “Services” section to understand offerings such as AI, cloud, cybersecurity, etc. ([Infinite Computer Solutions][1])
* Navigate to some service detail pages.

**What to Observe:**

* Clear labelling of services.
* Proper landing pages on clicking items.
* Any content overlap or visual misalignments.
* Interactive element behaviors.

---

#### **3. Contact & Support**

**Objectives:**

* Explore the “Contact Us” section — presence of contact details, forms, phone/email links.
* Validate form behavior if present (e.g., mandatory fields, validation, error messages).

**What to Observe:**

* Presence and correctness of contact information.
* Form fields response to valid/invalid input.
* Error/success messages.

---

#### **4. Company Information**

**Objectives:**

* Navigate to “About Us” or similar corporate pages.
* Review text content for clarity and structure. ([Infinite Computer Solutions][2])

**What to Observe:**

* Content readability and organization.
* Any missing sections or links.
* Visual alignment and structure.

---

### **Exploratory Tasks**

For each focus area:

* Interact with pages in different ways (scroll, click, hover).
* Attempt unusual flows (e.g., open links in new tabs, use back/forward buttons).
* Try resizing browser window to simulate mobile/desktop.
* Note any UI lags, overlap, misalignment, text overflow, or broken links.

---

### **Expected Outputs**

Deliverables from the exploratory testing session:

* **Observation Log** — notes on behavior, issues found, unexpected outcomes.
* **Screenshots** of any UI or functional issues.
* **List of Broken or Misleading Links**
* **Usability Notes** — areas of confusion or unclear content.

---

### **Risks & Edge Cases**

* Verify pages load under different network speeds.
* Check content correctness (e.g., no placeholder text).
* Test with browser zoom changes.
* Verify header/footer links remain consistent throughout the site.

---

