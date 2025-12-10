# aimguard-research
# 🎯 AimGuard — Anti-Cheat & Aim-Analysis (Research & Education)

[![Status](https://img.shields.io/badge/status-research-orange.svg)]()
[![License](https://img.shields.io/badge/license-MIT-blue.svg)]()

> **Kein Cheat. Keine Exploits. Nur Forschung, Visualisierung und Anti-Cheat-Ideen.**  
> Dieses Repository dient ausschließlich Bildungs- und Forschungszwecken: Analyse von Maus-/Aim-Telemetrie, Entwicklung von Erkennungsmetrik-Prototypen und Visualisierungen mit **synthetischen** Daten.

---

## 🚀 Ziele
- Bereitstellung von **synthetischen** Telemetrie-Datensätzen (mouse path, timestamps, target events) für Forschungszwecke.  
- Beispiele für Feature-Engineering (Curvature, Velocity, Jerk).  
- Jupyter-Notebooks mit Visualisierungen und Baseline-Anomaly-Detection (nur offline).  
- Leitlinien für ethische Forschung, Datensicherheit und Zusammenarbeit mit Publishern/Dev-Teams.

---

## ⚠️ Wichtiger Hinweis
Dieses Projekt **enthält keinen Code**, der in Online-Multiplayer-Spielen ausgeführt, gejoint oder ausgenutzt werden darf. Kein Reverse-Engineering, kein Hooking, kein realer Cheat-Code. Daten sind synthetisch oder anonymisiert.

---

## 📁 Inhalt
- `tools/generate_synthetic_telemetry.py` — Script zum Erzeugen synthetischer Mauspfade (human-like vs bot-like) für Analyse & Visualisierung.  
- `notebooks/01_exploratory_analysis.ipynb` — Notebook: Visuals, Feature-Extraction, einfache Anomaly-Detection-Baselines.  
- `docs/detection_methods.md` — Übersicht möglicher serverseitiger/telemetriebasierter Erkennungsansätze (konzeptionell).  
- `data/synthetic/` — Beispiel-CSV Dateien (werden vom Script erzeugt).

---

## 🛠 Quickstart (lokal)
1. Repo klonen: `git clone https://github.com/<you>/aimguard-research.git`  
2. Virtuelle Umgebung erstellen: `python -m venv venv && source venv/bin/activate`  
3. Abhängigkeiten installieren: `pip install -r requirements.txt` (Notebook, pandas, matplotlib, scikit-learn)  
4. Synthetische Daten erzeugen:  
   ```bash
   python tools/generate_synthetic_telemetry.py --out data/synthetic --samples 50
