# wormhole-anec-analysis

Numerical analysis of Morris-Thorne traversable wormhole geometries: averaged null energy condition (ANEC) integrals along null paths through the throat, shape-function sweeps, a thin-shell model, and comparison with quantum-inequality (QI) and Casimir-scale estimates.

**Status: exploratory analysis. Not a no-go result.** The code evaluates the ANEC integral for the shape functions it tests. For those tested configurations, the author's earlier notes report ANEC satisfied but the required negative energy density is far larger than the Casimir-scale estimates used for comparison. Earlier versions of this README described the approach as "CLOSED", "impossible" and "unbridgeable". Those labels overstate the work. The comparison depends on the author's choices of shape function, throat size and Casimir-scale estimate, and the repo does not prove that no other configuration or source could work.

## Layout

| Area | Location | Notes |
|---|---|---|
| Geometry | `src/geometry/`, `src/metrics/` | Morris-Thorne metric and shape-function code |
| Stress-energy | `src/stress_energy/` | Stress-energy tensor calculations |
| ANEC | `src/anec/` | Null-path ANEC integrals |
| Optimisation | `src/optimization/` | Shape-function optimiser |
| Scripts | `run_comprehensive_analysis.py`, `run_optimizer.py`, `run_wormhole_anec_sweep.py` | Top-level analysis runs |
| Tests | `tests/` | Tests for the coordinate mapping, Morris-Thorne metric and thin-shell model |
| Docs | `docs/` | Phase notes and historical status reports |

## Setup

Install the scientific Python packages you need (`numpy` and `scipy` at minimum). The repo does not pin dependencies.

```bash
pip install numpy scipy matplotlib pytest
```

## Running

```bash
python run_wormhole_anec_sweep.py
python run_optimizer.py
python run_comprehensive_analysis.py

python -m pytest tests/
```

## Limitations

- Results depend on the shape function, throat radius and redshift choices in the sweep.
- The Casimir-scale and squeezed-state comparisons use estimates that are inputs to the comparison, not measured values.
- The analysis considers energy conditions for the stated metrics. It does not rule out other metrics, sources, or quantum states.
- Older notes compare these results with the warp-drive and scalar-tensor analyses in other repositories. Those comparisons inherit the same limitations.

## Licence

See [LICENSE](LICENSE).
