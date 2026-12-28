# Qiskit Fall Fest 2026

## Circuits

**Single-qubit states.** Qubit states are built from statevectors and from circuits, then plotted on the qsphere to show measurement probability and relative phase. Exercises use the X, H, S and S† gates to reach |1⟩, |+⟩, |−⟩ and (|0⟩ − i|1⟩)/√2.

**Entanglement.** Two-qubit circuits use CNOT, CZ and SWAP gates to prepare the Bell states |Φ⁺⟩ and |Ψ⁻⟩. The notebook ends this part with a three-qubit GHZ state, (|000⟩ + |111⟩)/√2. Each circuit is checked against its exact statevector.

**Running on hardware.** 

1. **Map:** the problem is written as quantum circuits.
2. **Optimize:** the circuits are transpiled to the backend's native gate set, using the preset pass manager at optimization level 3.
3. **Execute:** all nine circuits are sent as a single job to the Sampler V2 primitive in Qiskit Runtime.
4. **Post-process:** the measured counts are plotted next to each other. On real hardware, the gap between the ideal and measured results shows the effect of device noise.

The notebook uses the Aer simulator by default. You can switch to running on an IBM quantum computer. The current output in the notebook is from a run on an IBM quantum computer

## Running it

You need Python 3.10 or later.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Credits

IBM Quantum's *First Step into Quantum Computing* hands-on, created by Sophy Shin and reviewed by Nate Earnest-Noble. © IBM Corp. 2025, licensed under [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0).
