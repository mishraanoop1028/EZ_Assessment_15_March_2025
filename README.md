# PPTX Smart-Migrate: Automated Content Transformation Engine

A Python-based pipeline designed to programmatically extract content from unstructured PowerPoint files and intelligently migrate them into professionally designed templates.

## 🎯 Objective
This project automates the transition of slide data between different presentation formats. It solves the challenge of "semantic loss" during migration by using a spatial-sort algorithm and a heuristic template-scoring engine to ensure content fits perfectly into new designs.

## 🛠️ System Architecture

### 1. Content Extraction (Part 1)
The system parses the `Source.pptx` using `python-pptx` to create a "digital twin" of the presentation.
* **Spatial Sorting:** Implements a coordinate-based sort (Top-Left) to preserve the logical reading order of complex grids (e.g., a 5-column strategy layout).
* **Metadata Extraction:** Captures slide titles, bullet hierarchies, and table structures.
* **Output:** Generates a structured `extracted_content.json` file, decoupling raw data from visual rendering.

### 2. Template Analysis & Scoring (Part 2 & 3)
The engine interrogates multiple templates to find the "best fit" using a weighted scoring model:
* **Placeholder Parity:** Compares the number of extracted text elements against the available placeholders in the master layouts.
* **Selection Logic:** The layout with the closest match to the required data slots is chosen to minimize manual formatting.
* **Decision Logging:** The system logs why a specific template was chosen (e.g., "Layout 3 selected due to 5-slot placeholder match").

### 3. Final Generation (Part 4)
The system rebuilds the presentation from the ground up:
* **Dynamic Injection:** Maps JSON data keys to specific Placeholder IDs in the selected template.
* **Design Preservation:** Ensures the final output inherits the professional styles (colors, fonts, and icons) of the target template.

## 📊 Scoring Heuristic
The selection is based on a **Structural Match Score**:
$$Score = (M_{ph} \times 2.0) + (C_{match} \times 1.5)$$

Where $M_{ph}$ is the Placeholder Count Match and $C_{match}$ is the Content-Type Compatibility.

## 💻 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/pptx-smart-migrate.git](https://github.com/your-username/pptx-smart-migrate.git)
