# Schwartz PVQ-RR Interactive Assessment

A zero-dependency, single-page web application for administering the **57-item Portrait Values Questionnaire - Revised (PVQ-RR)** built entirely with vanilla HTML, CSS, and JavaScript.

Based on Shalom H. Schwartz's Refined Theory of Basic Human Values, this tool allows users to take the 57-item assessment, automatically calculates psychometrically adjusted scores, and generates interactive data visualizations.

## 🧮 Understanding the Scoring

People have different tendencies when taking questionnaires (e.g., some people rate everything highly, others rate everything neutrally). To capture a person's *true* value hierarchy, the PVQ-RR relies on **Centered Scores**:

1. **MRAT (Mean Rating):** The average score of all 57 items.
2. **Raw Mean:** The average score of the items belonging to a specific value.
3. **Centered Score:** `Raw Mean - MRAT`. 
   - A **positive** score indicates a value is prioritized *above* the person's baseline.
   - A **negative** score indicates a value is prioritized *below* the person's baseline.
  
In simple terms, the PVQ-RR *does not* intend to measure how significant (how much of a motivating force) any particular value is to an individual relative to other individuals. It intends to measure how significant any particular value is to an individual *relative to all their other values*.
Your results are therefore not absolute measures of the strength of your values, they are a measure of the relative hierarchy or prioritization between your values.

## ✨ Features

- **Privacy:** This is a client-side only application. No data is sent to or received from any server. All calculations happen locally in your browser.
- **Portrait Gender Selection:** Users can select their preferred pronouns (She/Her, He/Him, They/Them) to adapt the portrait-style questions dynamically.
- **Implementation Accuracy:**
  - Includes the precise official English 57-item question set (with the sole exception of fixing a missing period typo in one of the items in the official English item set). 
  - Automatically calculates the Mean Rating (MRAT) and centers all scores to correct for individual scale-use bias, in accordance with official scoring guidelines.
  - Groups values into the 4 Higher-Order domains, while properly treating *Humility* and *Face* as separate boundary values.
- **Interactive Visualizations:**
  - Color-coded bar charts with rich hover tooltips.
  - Dynamically generated interactive SVG circumplex chart mapping the theoretical circular continuum of values.
- **Data Export:**
  - Export results as CSV.
  - Download a High-resolution PNG of the circumplex chart.
  - Optimized print layout for PDF generation or physical reports.
- **Dark/Light Theme Toggle:** Defaults to Dark Mode.

## 📚 References

This tool implements the **PVQ-RR** developed by **Shalom H. Schwartz**.

*   **Original Paper:** Schwartz, S. H., et al. (2012). Refining the theory of basic individual values. [DOI: 10.1037/a0029393](https://doi.org/10.1037/a0029393)
