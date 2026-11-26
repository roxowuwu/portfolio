Anant Chauhan — Personal Portfolio

Personal developer portfolio showcasing systems engineering, local-first Linux automation, and Graph Neural Network (GNN) security research. Built as a single-file editorial neo-brutalist web application with zero build steps and automated CI/CD deployment via Vercel.

Live Site: (https://portfolio-rosy-one-nrgr151jb5.vercel.app)

Featured Projects

* Bot.sh — Local-First Linux Desktop Assistant**
  * Modular pipeline architecture combining rule-based fast-path matching (`rules.yaml`), intent routing, SQLite long-term memory, system environment scanning, and optional local LLM reasoning via Ollama.
  * Automates application control, media playback, file/storage diagnostics, and system settings on Linux without cloud lock-in.

* Packet Witness — Packet-Level GNN Network Forensics**
  * B.Tech major project applying Graph Attention Networks (GAT) in PyTorch Geometric to packet-level network intrusion detection (`17,540` packet nodes, `34,902` directed edges).
  * Evaluated under a leakage-free, flow-grouped 5-seed protocol achieving **95.96% ± 7.65% accuracy** and **81.59% ± 18.02% macro-F1**, with full ablation benchmarks across splits, class-weighted loss, and per-flow inter-arrival time features[cite: 5].

* Hack with Uttar Pradesh — 36-Hour Rapid Prototype**
  * Collaborative end-to-end UI and frontend engineering built under a 36-hour hackathon sprint.


 Tech Stack & Design

* Markup & Styling: Semantic HTML5, Tailwind CSS (CDN), custom CSS neo-brutalist shadows and grid utilities
* Typography: Playfair Display, Plus Jakarta Sans, JetBrains Mono
* Interactivity: Vanilla JavaScript (collapsible architecture and experiment-metrics drawers, one-click email copy, toast notifications, and Formspree-ready dispatch form)
* Hosting & CI/CD: GitHub + Vercel automatic deployments on every push to `main`


 Project Structure

```text
portfolio/
├── index.html      # Complete single-page portfolio (markup, styles, and interactive drawers)
├── photo.jpeg      # Hero portrait image
└── README.md       # Repository documentation
