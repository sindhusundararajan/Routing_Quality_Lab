Routing Quality Lab: Complete Project Documentation
🎯 Project Scope
Objective: Build a scalable, production-ready testing framework to validate and benchmark shortest-path routing algorithms (Dijkstra, A*, BFS) on massive real-world road networks, enabling logistics teams to catch correctness bugs, performance regressions, and data quality issues before deployment.

Scale:

Datasets: SNAP roadNet-CA (1.96M intersections, 5.5M roads) + McKinney TX subset + Kaggle NYC.

Performance: Benchmark 1,000+ route pairs in <5 minutes.

Outputs: Automated tests, runtime comparisons, visualizations, CLI reports.

Deliverables:

Core algorithms: Dijkstra, A* (with Manhattan heuristic), BFS (unweighted).

Graph loader for SNAP/Kaggle formats.

PyTest suite (correctness + data quality).

Benchmark engine with stats (mean/p95 time, node expansions).

Streamlit demo for interactive queries.

Click CLI for CI/CD integration.

Jupyter notebook for analysis.

📋 Architecture Overview
text
data/           # SNAP roadNet-CA.txt + subsets
├── graph.py    # Load/parse graphs
├── algorithms/ # Dijkstra, A*, BFS
├── tests/      # PyTest correctness
├── benchmark/  # Time/memory comparison
├── demo/       # Streamlit UI
└── cli.py      # Production runner
Data Flow:

text
Kaggle/SNAP (.txt) → Graph Loader → Algorithms → Benchmark → Pandas DF → Charts/Reports
                           ↓
                       PyTest Validation