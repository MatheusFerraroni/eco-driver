# Eco Driver

Can a truck use less fuel by adjusting its speed before a climb? Eco Driver compares a neural speed controller, two fuzzy controllers and a SUMO reference on simulated routes with changing road gradients.

The neural controller uses the current speed, the previous controller output, the current slope and five slope readings up to 50 metres ahead. A genetic algorithm searches for network weights. The fuzzy controllers encode driving decisions as rules, which makes it possible to inspect how a particular road profile affects the speed recommendation.

## Fuel use and travel speed

Across the 15 maps in the original validation plot, the first fuzzy controller used about **10.5% less estimated fuel** than the SUMO reference on average. It also travelled more slowly, averaging 94.4 km/h against 101.0 km/h. The comparison leaves travel speed free to vary.

![Simulated fuel use by controller on the 15 validation maps](plots/fuel.png)

| Controller | Mean fuel per route (mL, as plotted) | Mean speed (km/h) | Mean simulation steps |
| --- | ---: | ---: | ---: |
| Neural network | 2,611.8 | 91.4 | 197.1 |
| Fuzzy 1 | 2,548.1 | 94.4 | 190.7 |
| Fuzzy 2 | 2,646.8 | 91.7 | 196.4 |
| SUMO reference (KraussPS) | 2,846.3 | 101.0 | 178.0 |

These are descriptive averages from the saved simulations. Each map has equal weight. The [fuel model](ConsuptionModel.py) estimates consumption from vehicle motion and includes a random component. The numbers apply to the recorded runs and should not be interpreted as measured savings for a real truck.

See the companion plots for [speed](plots/speed.png), [travel time](plots/time.png) and [fuel per kilometre](plots/fuel_km.png).

## Reproduce the table without SUMO

The repository contains 30 validation networks. The [original plotting script](plot_validation.py) takes the first 15 filenames in lexicographic order. The following Python snippet uses the same selection and reads the last recorded step for each controller.

```python
import json
from pathlib import Path
from statistics import mean

results = json.loads(Path("final_res_complete.json").read_text())
maps = sorted(p.name for p in Path("mapas_validation").glob("*.net.xml"))[:15]

for controller in ("Model", "Fuzzy", "Fuzzy2", "KraussPS"):
    rows = [results[name][controller][-1] for name in maps]
    fuel = mean(row["total_fuel"] for row in rows)
    speed = mean(row["mean_speed"] * 3.6 for row in rows)
    steps = mean(row["step"] for row in rows)
    print(f"{controller:10} {fuel:8.1f} {speed:6.1f} {steps:6.1f}")
```

Run it from the repository root with Python 3. To regenerate the figures, install NumPy and Matplotlib and run `python plot_validation.py`. That script writes to the tracked `plots/` directory.

## Explore the simulation

- [GA2.py](GA2.py) implements the genetic search. The [saved histories](results/) contain candidate weights and scores.
- [Fuzzy 1](fuzzy_in_two.py) and [Fuzzy 2](fuzzy_in_four.py) define the membership functions and rules.
- [final_res2.py](final_res2.py) shows how the controllers read vehicle state and set speed through TraCI. The [scenario files](mapas/) and [validation networks](mapas_validation/) contain the road layouts.

This is a course project with the original experiment scripts preserved. Simulation work requires SUMO on the executable path, `SUMO_HOME` pointing to its installation, TraCI, Keras, NumPy, Matplotlib and scikit-fuzzy. Dependency versions were not pinned.

Check the active code paths before rerunning experiments. [main.py](main.py) currently returns after route preparation. The genetic training loop is commented out. The active comparison in `final_res2.py` uses a different SUMO reference from the archived chart and its JSON export is commented out.

## Team

Aissa Hadj, Lucas Zanco Ladeira, Matheus Ferraroni, Maria Vitória Rodrigues Oliveira and Oscar Ciceri developed Eco Driver for [Introduction to Artificial Intelligence](https://www.dac.unicamp.br/portal/caderno-de-horarios/2020/1/S/P/IC/MO416) at the University of Campinas (UNICAMP) in 2020.
