# European Air Traffic Resilience and Aircraft Rotation Optimization

This project was coded with the help of Microsoft Copilot.

This is a small study project about network analysis, maximum flow, minimum cut, disruptions, and aircraft rotations. The capacities and flight schedules are model examples and not real-time data.

Most of the code and project explanations are written in German. The relevant airport, route, and resilience charts are presented in English, so they are easy to explore. Simply run the notebooks and look at the data and visualizations.

## What Makes This Project Interesting

The coolest part is seeing how even a simple network based on real-life data is affected by disruptions and how remarkable this network really is.

Maximum flow and minimum cut describe the same network from different angles: maximum flow shows how much traffic it can carry, while minimum cut reveals where its bottleneck lies. Residual paths also show how flow might be rerouted when part of the network is disrupted.

## Data Sources

- [OurAirports](https://ourairports.com/data/airports.csv) provides airport reference data and coordinates.
- [OpenFlights](https://github.com/jpatokal/openflights) provides community route data through its `routes.dat` dataset.
- A local `data/airports.csv` or `data/routes.dat` file is used first if available.
- If downloads or local files are unavailable, the notebook uses embedded airport coordinates and a documented fallback route backbone.

The route data is not a confirmed or real-time flight schedule. Network capacities and the aircraft rotation plan are illustrative model assumptions, not seat counts or operational traffic data.

## Getting Started

1. Open the folder in VS Code and install the **Python** and **Jupyter** extensions.
2. Open one of the notebooks and select a Python kernel.
3. Run the cells from top to bottom using **Run All**.
4. In the air traffic notebook, click the **Open dashboard** link after the dashboard cell finishes.

The notebooks check for the required packages when they start. If automatic installation does not work, run:

```bash
python -m pip install numpy pandas scipy matplotlib networkx nbformat plotly dash
```

## Project Structure

```text
FLIGHT/
├── Grundlagen_der_Optimierung.ipynb
├── European_Air_Traffic_Resilience_and_Aircraft_Rotation_Optimisation.ipynb
├── README.md
└── data/  (optional: airports.csv and routes.dat)
```

The [Grundlagen_der_Optimierung.ipynb](Grundlagen_der_Optimierung.ipynb) notebook introduces the optimization examples. The [European_Air_Traffic_Resilience_and_Aircraft_Rotation_Optimisation.ipynb](European_Air_Traffic_Resilience_and_Aircraft_Rotation_Optimisation.ipynb) notebook builds on those concepts and provides network analyses, a rotation plan, and an interactive dashboard. When external data services are unavailable, the notebook uses built-in example data.
