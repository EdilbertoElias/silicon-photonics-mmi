# 2x2 Multimode Interferometer (Silicon Photonics)

Design of a 2x2 MMI coupler on silicon-on-insulator (Si core n = 3.476, SiO2 cladding n = 1.444) around 1550 nm.

Part of my silicon photonics training at the Federal University of Campina Grande (UFCG), in the LIHM lab with VIRTUS-CC, 2024–2025. Simulations use the Ansys Lumerical Python API (`lumapi`), so a Lumerical license is needed to run them. Notebook comments and plot titles are in Portuguese.

## Notebooks

- `MMI_MODE.ipynb` (MODE, EME solver): builds the MMI with input and output tapers, sweeps the length of the multimode region, then runs wavelength sweeps and plots transmission, imbalance, insertion loss and the phase shift between the outputs.
- `MMI_FDTD.ipynb` (FDTD): simulates the same device with four ports to check the EME results: field profile, transmission, imbalance and insertion loss.

`Laboratorio_09.pdf` is the lab report.
