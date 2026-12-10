Z-Axis — Autonomous Structural Modeling & Analysis
Converts 2D floor plans into 3D structural models with automated material analysis.

What It Does

Z-Axis takes a floor plan (image or sketch) and processes it through a structural engineering pipeline:
1. Detects walls, doors, windows, and rooms using OpenCV
2. Classifies walls:
   - Load-Bearing Walls: walls holding window openings (lintel & stress concentration analysis)
   - Partition Walls: walls without window openings (lightweight infill & acoustic analysis)
3. Generates a 3D structural model using Three.js
4. Generates Bill of Materials and engineering specifications (RCC, Red Brick, AAC Blocks, etc.)

Tech Stack
- Frontend: HTML, CSS, JavaScript, Three.js
- Backend: Flask (Python)
- Computer Vision: OpenCV, NumPy
- 3D Rendering: Three.js



# Z-Axis — Autonomous Structural Modeling & Analysis

**Z-Axis** is an automated architectural floor-plan processing and interactive 3D reconstruction platform. It converts 2D floor plan images or sketches into interactive 3D structural models complete with wall classification, material specifications, and an automated Bill of Materials (BoM).

🔗 **Live Deployment:** [Z-Axis Live Demo](https://z-axis-obqs.onrender.com/)

---

## Key Features

- **Automated Feature Detection:** Uses **OpenCV** and **NumPy** to detect walls, doors, windows, and room boundaries from 2D architectural floor plans.
- **Structural Wall Classification:**
  - **Load-Bearing Walls:** Identifies walls supporting window openings for lintel and stress concentration analysis.
  - **Partition Walls:** Distinguishes non-load-bearing walls without openings for lightweight infill and acoustic analysis.
- **Interactive 3D Reconstruction:** Converts extracted 2D spatial coordinates into structured 3D geometry rendered interactively in the browser via **Three.js**.
- **Bill of Materials (BoM) & Engineering Specs:** Automatically estimates material requirements and structural specifications (RCC, Red Brick, AAC Blocks, etc.).

---

## System Architecture & Workflow

### System Architecture
![System Architecture](./system-architecture.jpeg)

### Processing Workflow
![Workflow](./work%20flow.png)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript, Three.js |
| **Backend** | Python, Flask |
| **Computer Vision** | OpenCV, NumPy |
| **Deployment** | Render (`render.yaml`, `Procfile`) |

---

## Project Structure

```text
Z-axis/
├── backend/                  # Flask API, OpenCV image processing & structural analysis
├── frontend/                 # Web UI & Three.js interactive 3D model viewer
├── outputs/                  # Generated 3D reconstruction & analysis outputs
├── system-architecture.jpeg  # High-level architecture diagram
├── work flow.png             # End-to-end processing pipeline diagram
├── requirements.txt          # Python dependencies
├── Procfile                  # Process declaration for cloud deployment
└── render.yaml               # Render infrastructure configuration
