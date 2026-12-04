

# ♻️ Smart Waste Classifier Ontology (OWL / Protégé)

A semantic knowledge-based ontology built in **Protégé** using **OWL (Web Ontology Language)** and Description Logic (**DL**) to automatically classify waste items, determine recyclability, and recommend the appropriate disposal bin based on material composition.

---

## 🎯 Project Overview
Traditional waste sorting systems rely on rigid, hardcoded rules. This project models waste classification semantically by separating **Waste Items** from their underlying **Materials**, allowing an automated **Reasoner (HermiT)** to infer waste categories, recyclability status, and disposal instructions dynamically.

### Core Objectives
* Model a clean, disjoint class hierarchy separating `Waste` and `Material`.
* Define semantic object and data properties with strict `Domain` and `Range` constraints.
* Implement **Necessary & Sufficient (`Equivalent To`)** axioms for automated reasoning.
* Validate dynamic inference through **Fact Change Testing** and **DL Queries**.

---

## 🏗️ Ontology Architecture

### 1. Class Hierarchy (`owl:Thing`)
All sibling classes are explicitly marked as **Disjoint** to prevent logical overlap and ensure semantic consistency:
* **`Waste`**
  * `Plastic`
  * `Paper`
  * `Glass`
* **`Material`**
  * `PlasticMaterial`
  * `PaperMaterial`
  * `GlassMaterial`

---

### 2. Properties (`Object` & `Data` Properties)

| Property Name | Type | Domain | Range | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`hasMaterial`** | Object Property | `Waste` | `Material` | Links a waste item to its constituent material sample. |
| **`isRecyclable`** | Data Property | `Waste` | `xsd:boolean` | Indicates whether the waste item can be recycled (`true`/`false`). |
| **`disposalMethod`** | Data Property | `Waste` | `xsd:string` | Specifies the target recycling bin for proper disposal. |

---

### 3. Reasoning Rules (`Equivalent To` & `SubClass Of`)

Each waste category is defined using **Necessary & Sufficient conditions (`Equivalent To`)** so the reasoner automatically classifies any matching `Waste` instance, alongside **Necessary conditions (`SubClass Of`)** that assign disposal attributes:

* **`Plastic`**
  * **Equivalent To:** `Waste and (hasMaterial some PlasticMaterial)`
  * **SubClass Of:** `isRecyclable value true`, `disposalMethod value "Plastic Recycling Bin"`
* **`Paper`**
  * **Equivalent To:** `Waste and (hasMaterial some PaperMaterial)`
  * **SubClass Of:** `isRecyclable value true`, `disposalMethod value "Paper Recycling Bin"`
* **`Glass`**
  * **Equivalent To:** `Waste and (hasMaterial some GlassMaterial)`
  * **SubClass Of:** `isRecyclable value true`, `disposalMethod value "Glass Recycling Bin"`

---

## 🧪 Individuals & Reasoning Validation

### Sample Individuals
* **Material Samples:** `pet_sample` (`PlasticMaterial`), `paper_sample` (`PaperMaterial`), `glass_sample` (`GlassMaterial`)
* **Waste Items:** `plastic_bottle_01`, `paper_sheet_01`, `glass_jar_01`, `test_item_01`

### Test Cases & Results (Verified via HermiT Reasoner)

| Test ID | Scenario | Input Assertion | Inferred Class | Inferred Properties | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Plastic Classification | `plastic_bottle_01` `hasMaterial` `pet_sample` | `Plastic` | `isRecyclable: true`, `"Plastic Recycling Bin"` | ✅ Pass |
| **TC-02** | Paper Classification | `paper_sheet_01` `hasMaterial` `paper_sample` | `Paper` | `isRecyclable: true`, `"Paper Recycling Bin"` | ✅ Pass |
| **TC-03** | Glass Classification | `glass_jar_01` `hasMaterial` `glass_sample` | `Glass` | `isRecyclable: true`, `"Glass Recycling Bin"` | ✅ Pass |
| **TC-04** | **Fact Change Test** (Step 1) | `test_item_01` `hasMaterial` `pet_sample` | `Plastic` | `isRecyclable: true`, `"Plastic Recycling Bin"` | ✅ Pass |
| **TC-05** | **Fact Change Test** (Step 2) | Changed `test_item_01` `hasMaterial` to `glass_sample` + Re-sync Reasoner | `Glass` | `isRecyclable: true`, `"Glass Recycling Bin"` | ✅ Pass |

---

## 🔍 Sample DL Queries

Executed in Protégé's **DL Query** tab with **HermiT** active (`Instances` checked):

1. **Retrieve all plastic waste items:**
   ```manchester
   Waste and (hasMaterial some PlasticMaterial)
2. **Retrieve all glass waste items:**
   `Waste and (hasMaterial some GlassMaterial)`
3. **Retrieve items assigned to the Paper Recycling Bin:**
   `disposalMethod value "Paper Recycling Bin"`

---

## 💡 Practical Implementation Tips & Lessons Learned (Tricks)

During the development and testing of this ontology in Protégé, several important modeling practices and tool behaviors were addressed:

1. **`Equivalent To` vs. `SubClass Of` Distinction:**
   * Placing material conditions under `SubClass Of` alone does **not** trigger automatic instance classification. Using `Equivalent To` provides the necessary and sufficient condition required for `HermiT` to infer class membership.
2. **Non-Destructive Fact Change Testing:**
   * Instead of altering primary domain examples (e.g., changing `plastic_bottle_01` to glass, which creates a naming-vs-type mismatch), a dedicated neutral individual (`test_item_01`) was used to demonstrate dynamic reclassification cleanly.
3. **Ontology IRI Prefix Handling in DL Queries:**
   * When an ontology uses an active session IRI prefix (e.g., `untitled-ontology-7:`), bare entity names trigger syntax errors in the `DL Query` parser. Using Protégé's auto-complete shortcut (**`Ctrl + Space`**) ensures exact prefixed entity resolution.
4. **Reasoner Synchronization Lifecycle:**
   * Any structural edit or assertion update puts the reasoner out of sync; running **`Reasoner -> Synchronize reasoner` (`Ctrl + R`)** is essential before executing DL Queries or inspecting inferred types.
5. **Enforcing Mutual Exclusivity (`Disjoint Classes`):**
   * Explicitly setting sibling classes as disjoint prevents logical ambiguity and allows the reasoner to immediately flag inconsistent assertions.

---

## 🚀 How to Run Locally
1. Download and install **Protégé Desktop (5.x)**.
2. Open `smartwasteclassifier.owl` via `File -> Open...`.
3. From the top menu, select **`Reasoner -> HermiT`**, then click **`Reasoner -> Start reasoner`** (or **`Synchronize reasoner`**).
4. Navigate to **`Individuals by class`** to inspect yellow-highlighted inferred types, or open **`DL Query`** to run custom class expressions.
٥.
