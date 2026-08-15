# Energy Balance & Metabolic Pathways: Solutions

## Short-Answer Questions

### 1. Write the net reaction of glycolysis and calculate the ATP yield.

**Net Reaction of Glycolysis (Embden-Meyerhof-Parnas Pathway):**
IM-Assignment-\text{Glucose} + 2\text{NAD}^+ + 2\text{ADP} + 2\text{P}_i \longrightarrow 2\text{Pyruvate} + 2\text{NADH} + 2\text{H}^+ + 2\text{ATP} + 2\text{H}_2\text{O}IM-Assignment-

**ATP Yield Accounting:**
* **Energy Investment Phase:**
  * Glucose -> Glucose-6-Phosphate: -1 ATP
  * Fructose-6-Phosphate -> Fructose-1,6-Bisphosphate: -1 ATP
  * Subtotal: -2 ATP
* **Energy Payoff Phase:**
  * 2 x (1,3-BPG -> 3-PG): +2 ATP
  * 2 x (PEP -> Pyruvate): +2 ATP
  * Subtotal: +4 ATP

**Net Direct ATP Yield** = +4 ATP - 2 ATP = **+2 ATP**

---

## Long-Answer Questions

### 1. Compare and contrast the Embden-Meyerhof (EMP), Pentose Phosphate (PPP), and Entner-Doudoroff (EDP) pathways with respect to intermediates, energy yield, and industrial significance.

| Parameter | Embden-Meyerhof Pathway (EMP) | Pentose Phosphate Pathway (PPP) | Entner-Doudoroff Pathway (EDP) |
| :--- | :--- | :--- | :--- |
| **Key Intermediates** | Fructose-1,6-bisphosphate, G3P, PEP | Glucose-6-phosphate, Ribulose-5-P, Sedoheptulose-7-P | 6-Phosphogluconate, 2-keto-3-deoxy-6-phosphogluconate (KDPG) |
| **Net Energy Yield** | 2 ATP | 0 ATP | 1 ATP |
| **Reducing Power Produced** | 2 NADH | 2 NADPH | 1 NADH + 1 NADPH |
| **Primary Function** | Universal glucose catabolism & rapid ATP production | Generates NADPH (reducing power) & ribose-5-P for nucleotide synthesis | Alternative pathway for glucose/sugar acid oxidation |
| **Industrial Significance** | Foundation for high-rate lactic acid and classical yeast ethanol fermentations | Critical in metabolic engineering for overproducing lipophilic compounds & aromatics | Preferred in *Zymomonas mobilis* for high-yield bioethanol (less cell biomass growth) |

---

## Numerical Problems

### 1. Calculate the total ATP yield from complete oxidation of one mole of glucose via glycolysis, pyruvate dehydrogenase, TCA cycle, and oxidative phosphorylation. Assume P/O ratios of 2.5 for NADH and 1.5 for FADH2.

#### Step-by-Step Accounting (per 1 mole of Glucose):

1. **Glycolysis (Cytosol):**
   * Direct Substrate-Level Phosphorylation: +2 ATP
   * Reducing Power: 2 NADH x 2.5 = **+5 ATP**

2. **Pyruvate Dehydrogenase Complex (Mitochondrial Matrix):**
   * 2 Pyruvate -> 2 Acetyl-CoA + 2 CO2
   * Reducing Power: 2 NADH x 2.5 = **+5 ATP**

3. **TCA Cycle (Mitochondrial Matrix - 2 turns):**
   * Direct Substrate-Level Phosphorylation (2 GTP / ATP): +2 ATP
   * Reducing Power (6 NADH): 6 x 2.5 = **+15 ATP**
   * Reducing Power (2 FADH2): 2 x 1.5 = **+3 ATP**

#### Summary:
* Direct ATP/GTP = 2 + 2 = **4 ATP**
* ATP from NADH = 10 x 2.5 = **25 ATP**
* ATP from FADH2 = 2 x 1.5 = **3 ATP**

**Total Net ATP Yield = 4 + 25 + 3 = 32 ATP**
