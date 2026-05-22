# AlgoViz — Interactive Algorithm Visualizer

![AlgoViz](https://img.shields.io/badge/JavaScript-ES6-yellow) ![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange) ![CSS3](https://img.shields.io/badge/CSS3-Animations-blue) ![Algorithms](https://img.shields.io/badge/Algorithms-10+-green)

> A beautifully designed, fully interactive web app that animates 10+ sorting, searching, and graph traversal algorithms with real-time Big-O complexity display and step-by-step explanations.

## 🎬 Live Demo
**[👉 Open AlgoViz](https://pritigirgaonkar.github.io/algoviz)**

## ✨ Features
- **6 Sorting Algorithms** — Bubble, Selection, Insertion, Merge, Quick, Heap Sort
- **2 Search Algorithms** — Linear Search, Binary Search
- **2 Graph Traversals** — BFS (Breadth-First), DFS (Depth-First)
- Real-time **comparison & swap counter**
- **Adjustable speed** (10 levels) and **array size** (8–60 elements)
- Dynamic **Big-O complexity panel** per algorithm
- **Step-by-step log** explaining each operation
- Color-coded bars: comparing (yellow), swapping (red), sorted (green), pivot (purple)
- Dark theme, fully responsive

## 🧠 Algorithms Covered

| Algorithm      | Best     | Average    | Worst      | Space  | Stable |
|----------------|----------|------------|------------|--------|--------|
| Bubble Sort    | O(n)     | O(n²)      | O(n²)      | O(1)   | ✅     |
| Selection Sort | O(n²)    | O(n²)      | O(n²)      | O(1)   | ❌     |
| Insertion Sort | O(n)     | O(n²)      | O(n²)      | O(1)   | ✅     |
| Merge Sort     | O(n log n)| O(n log n)| O(n log n) | O(n)   | ✅     |
| Quick Sort     | O(n log n)| O(n log n)| O(n²)      | O(log n)| ❌    |
| Heap Sort      | O(n log n)| O(n log n)| O(n log n) | O(1)   | ❌     |
| Linear Search  | O(1)     | O(n)       | O(n)       | O(1)   | —      |
| Binary Search  | O(1)     | O(log n)   | O(log n)   | O(1)   | —      |
| BFS            | O(V+E)   | O(V+E)     | O(V+E)     | O(V)   | —      |
| DFS            | O(V+E)   | O(V+E)     | O(V+E)     | O(V)   | —      |

## 🚀 Getting Started
```bash
git clone https://github.com/Pritigirgaonkar/algoviz.git
cd algoviz
# Just open index.html in any browser — no install needed!
open index.html
```

## 🛠 Tech Stack
- **Pure JavaScript (ES6+)** — Generator functions power the step-by-step animation engine
- **HTML5 & CSS3** — Flexbox layout, CSS variables, smooth transitions
- **No external dependencies** — zero npm, zero frameworks

## 📁 Project Structure
```
algoviz/
├── index.html       # Complete app — all JS, CSS, and HTML in one file
└── README.md
```

## 💡 Key Implementation Details
- Uses **JavaScript Generator functions** (`function*`) to produce algorithm steps lazily — pausing and resuming without blocking the UI
- **Animation engine** uses `setTimeout` for controllable speed
- Graph visualization built with raw **SVG DOM manipulation**
- All sorting algorithms implemented from scratch with step capture

## 👩‍💻 Author
**Priti Girgaonkar** — [LinkedIn](https://linkedin.com/in/priti-girgaonkar) | [GitHub](https://github.com/Pritigirgaonkar)

---
⭐ If this helped you prepare for interviews, please give it a star!
