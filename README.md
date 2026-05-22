# 📦 PackVision AI

![Project Status](https://img.shields.io/badge/Status-Planning-blue?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0-orange?style=for-the-badge)
![Tech Stack](https://img.shields.io/badge/Platform-Web%20%2F%203D%20%2F%20AI-green?style=for-the-badge)

PackVision AI is an AI-powered packaging visualization and packaging engineering platform. It enables businesses to design, validate, optimize, and preview packaging around real-world products without requiring CAD software or packaging engineering expertise.

The platform transforms product images, videos, and reference objects into production-ready packaging designs by combining **Computer Vision**, **3D Reconstruction**, **Packaging Engineering**, **Manufacturing Rules**, and **Interactive 3D Rendering**.

---

## 🎯 Executive Summary & Core Problems

Traditional packaging design is time-consuming, expensive, and error-prone, requiring coordination between manual measurements, CAD designers, packaging engineers, and manufacturers. PackVision AI solves these challenges by:

1. **Automated Scale & Dimensioning**: Resolves the issue of unknown exact dimensions by using everyday reference objects (Credit Cards, Aadhaar Cards, Coins, Rulers, A4 sheets) to convert pixels into physical units.
2. **Intelligent Fitment Optimization**: Automatically calculates optimal box fitment, preventing wasteful "over-packaging" and high shipping costs.
3. **Interactive 3D Previews**: Allows users to visualize empty space, product placement, and folding animations (open/close/exploded views) before production.
4. **Engineered Decision Support**: Recommends appropriate board grades, box styles, and protective inserts based on product category, weight, and fragility.

---

## 🔄 Product Workflow

```mermaid
graph TD
    A[1. Project Creation] --> B[2. Product Image/Video Input]
    B --> C[3. Reference Object Selection]
    C --> D[4. AI Analysis & Scale Conversion]
    D --> E[5. Dimension Validation & Correction]
    E --> F[6. Packaging Recommendation Engine]
    F --> G[7. Package Structure Generation]
    G --> H[8. 3D Visualization & Animations]
    H --> I[9. Empty Space Optimization]
    I --> J[10. Production-Ready Export]
```

---

## ⚙️ Core Engines & Specifications

### 1. Packaging Intelligence Engine
Recommends optimal structures based on product properties:
*   **Electronics (< 1kg)**: Recommended Tuck End Box + Foam Insert.
*   **Electronics (> 1kg)**: Recommended Corrugated Box.
*   **Cosmetics**: Recommended Straight Tuck End Box (Premium: Sleeve or Rigid Box).
*   **Glass / Fragile**: Always requires Protective Insert + Corrugated Structure.
*   **Clothing**: Recommended Mailer Box (Premium: Sleeve Box).
*   **Luxury Goods**: Recommended Rigid Box + Magnetic Closure.

### 2. Clearance Rules
To prevent tight packaging, internal dimensions are calculated as:
$$\text{Internal Dimension} = \text{Product Dimension} + \text{Clearance}$$

| Product Category | Clearance Range |
| :--- | :--- |
| **Electronics** | 2 – 5 mm |
| **Cosmetics** | 2 – 4 mm |
| **Bottles** | 5 – 10 mm |
| **Glass** | 10 – 20 mm |
| **Clothing** | 10 – 15 mm |
| **Fragile Goods** | Min 10 mm |

### 3. Material Selection Engine
Recommends cardboard flute types based on product weight and logistics:
*   **E-Flute** (< 500g): Small electronics, cosmetics.
*   **B-Flute** (500g – 3kg): Standard consumer goods.
*   **C-Flute** (3kg – 8kg): Heavy consumer goods.
*   **BC-Flute** (> 8kg / Export): High strength, logistics/shipping.
*   **Rigid Board**: High-end luxury packaging.

### 4. Optimization & Efficiency Scoring
*   **Unused Volume**: $\text{Package Volume} - \text{Product Volume}$
*   **Efficiency Score**: $\frac{\text{Product Volume}}{\text{Package Volume}} \times 100$ (Target: 85%+)
*   **Flags**:
    *   *Over-Packaging*: Triggered if Unused Volume > 35%
    *   *Insufficient Clearance*: Triggered if product overlaps/touches walls.
*   **Overall Packaging Score**: A weighted calculation of **Protection** (40%), **Material Efficiency** (25%), **Shipping Efficiency** (20%), and **Sustainability** (15%).

---

## 🛠️ Proposed Tech Stack

For the MVP implementation, the following modern web technologies are recommended:

*   **Frontend**: Next.js (App Router) + React 19 + TypeScript.
*   **Styling**: Tailwind CSS + Shadcn/ui.
*   **3D Viewer & Animation**: Three.js + React Three Fiber (R3F) + Drei (for smooth GLB rendering, dieline folding animations, and exploded views).
*   **Computer Vision**: OpenCV.js or integration with Roboflow / Google Cloud Vision APIs (for card/coin reference object segmentation and bounding box estimation).
*   **State Management**: Zustand.
*   **Export formats**: PDF/SVG generators (jsPDF / SVG.js) and 3D export helpers (GLTFExporter).

---

## 📁 Repository Structure

*   `01_PROJECT_CONTEXT.md`: High-level business overview, user stories, problems, and success metrics.
*   `06_PACKAGING_ENGINE.md`: Detailed engineering rules, formulas, materials, clearance rules, and validation specs.
*   `README.md`: This project summary guide.