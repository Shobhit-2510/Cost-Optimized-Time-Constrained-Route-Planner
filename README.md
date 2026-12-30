![Banner](./assets/banner.svg)

**[Live Demo](https://route-planner-pro.vercel.app/)** · `Next.js 15.5` · `React 19.1` · `Tailwind CSS v4` · `MongoDB 6.17` · `Leaflet 1.9` · `Google Gemini AI`

## Overview

**Cost-Optimized Time-Constrained Route Planner** is a full-stack spatial decision-support and algorithmic routing application built with **Next.js 15**, **React 19**, **Leaflet**, **MongoDB**, and **Google Gemini**. It models India's district and national highway network (`india_district_nodes.csv` and `india_highway_edges.csv`) to compute optimal paths while balancing travel budget and schedule constraints.

### Key Engineering Highlights

- **Dual-Objective Graph Engine (`app/lib/algorithms.js`)**: Implements `dijkstraSolver`, `aStar` (guided by a Haversine `hTime` heuristic), `bellmanFord`, `floydWarshall`, and `dijkstraMinCost` backed by a binary min-heap (`heap`) to optimize for either **time** (fastest route) or **cost** (minimum toll/transit expense).
- **Interactive Geospatial & Graph Views**: Pairs a **Leaflet / React-Leaflet** interactive map (`MapView.jsx`) with a node-edge topology canvas (`GraphView.jsx`) and step-by-step traversal playback (`AlgorithmVisualizer.jsx`).
- **Dynamic Network Management APIs**: Exposes Next.js App Router endpoints (`app/api/*`) for preset loading, CSV network ingestion (`uploadCSV`), and live edge/node CRUD operations (`addEdge`, `deleteEdge`, `nodeCollection`, `edgeCollection`) persisted in **MongoDB**.
- **AI Route Assistant (`app/api/ai`)**: Integrates `@google/generative-ai` (`AIPanel.jsx`) to interpret natural-language routing queries and summarize trade-offs between cost and travel time.

---

## Architecture & Algorithm Workflow

```mermaid
flowchart LR
    U["User Input (Origin, Destination, Max Time / Budget)"] --> RC["RouteControls.jsx"]
    RC --> API["Next.js API (/api/solve, /api/minCost)"]
    DB[("MongoDB / CSV Presets")] --> API
    API --> ADJ["buildAdj() Graph Construction"]
    ADJ --> ALG{"Optimization Mode"}
    ALG -->|"Time (Fastest)"| AS["aStar() / dijkstraSolver()"]
    ALG -->|"Cost (Cheapest)"| MC["dijkstraMinCost()"]
    ALG -->|"Comparison"| BF["bellmanFord() / floydWarshall()"]
    AS --> RES["buildPath() -> { cost, totalTime, path, steps }"]
    MC --> RES
    BF --> RES
    RES --> UI["MapView.jsx, GraphView.jsx & ResultPanel.jsx"]
    RES --> AI["AIPanel.jsx (/api/ai -> Google Gemini)"]
```

---

## Repository Structure

| Module / File | Responsibility |
| :--- | :--- |
| `app/page.js`, `app/layout.js` | Main Next.js App Router entry point, layout, and global styling (`globals.css`) |
| `app/lib/algorithms.js` | Core graph solvers (`dijkstraSolver`, `aStar`, `bellmanFord`, `floydWarshall`, `dijkstraMinCost`, `haversine`) |
| `app/lib/mongodb.js` | MongoDB connection client and database helper |
| `app/lib/indianCities.js`, `nationalHighways.js` | Built-in Indian district coordinates and highway network definitions |
| `app/api/*` | REST endpoints: `solve`, `minCost`, `ai`, `loadPreset`, `uploadCSV`, `nodeCollection`, `edgeCollection`, `addEdge`, `deleteEdge` |
| `app/components/*` | UI modules: `MapView.jsx`, `GraphView.jsx`, `AlgorithmVisualizer.jsx`, `RouteControls.jsx`, `ResultPanel.jsx`, `AIPanel.jsx`, `DistrictCombobox.jsx`, `ui.jsx` |
| `scripts/*` | Python dataset utilities (`extract_india_network.py`, `generate_all_india_datasets.py`, `generate_large_india_dataset.py`) |
| `india_district_nodes.csv`, `india_highway_edges.csv` | All-India district node and highway edge datasets |

---

## Verified Tech Stack

- **Framework & UI**: Next.js `^15.5.28` (App Router + Turbopack), React `19.1.0`, Tailwind CSS `^4`, Radix UI Primitives, Lucide React
- **Mapping & Visualization**: Leaflet `^1.9.4`, React-Leaflet `^5.0.0`, custom HTML5/SVG `GraphView` & `AlgorithmVisualizer`
- **Algorithms & Data Structures**: JavaScript ES Modules with `heap` (`^0.2.7`) min-priority queue
- **Database & AI**: MongoDB (`mongodb ^6.17.0`), Google Generative AI (`@google/generative-ai ^0.24.1`)

---

## Local Setup & Run Commands

1. **Clone the repository and install dependencies**
   ```bash
   git clone https://github.com/Shobhit-2510/Cost-Optimized-Time-Constrained-Route-Planner.git
   cd Cost-Optimized-Time-Constrained-Route-Planner
   npm install
   ```

2. **Configure environment variables**
   Create a `.env.local` file in the project root:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   GEMINI_API_KEY=your_google_gemini_api_key
   ```

3. **Run the application**
   ```bash
   # Development server (Turbopack)
   npm run dev

   # Production build and start
   npm run build
   npm run start

   # Lint check
   npm run lint
   ```
