<h1 align="center">Altair Flux 2024 - Electromagnetic FEA Simulation Suite on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat" alt="Version 2026"></p>

<p align="center"><i>Altair Flux 2024 - electromagnetic FEA, electric machine design, actuator modeling, finite element simulation</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Altair Flux 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Launch the Installer</h2>

<p align="center">
  <a href="https://valeryhub62.github.io/altair-flux-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Altair Flux 2024 is a finite element analysis suite for electromagnetic device design, built around 2D and 3D field solving.
* On day one you open a motor or actuator model, assign materials and coils, then run a solve.
* After you press the solve button you get field plots, torque curves, and flux density maps in the results tree.

## First 3 clicks

1. Click File > Open and pick a sample project from the Flux examples folder to load a prebuilt model.
2. Click the Solve menu and choose Solve to launch the finite element computation on the active scenario.
3. Click the Results tab in the project tree and double-click a quantity such as Flux Density to display the field map.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open project |
| Ctrl+S | Save project |
| Ctrl+Z | Undo last edit |
| Ctrl+Y | Redo last edit |
| F5 | Run solve on active scenario |
| F6 | Open geometry editor |
| F7 | Open mesh generator |
| Ctrl+M | Open material library |
| Ctrl+Shift+R | Open results viewer |

## Next steps

* **Mesh refinement** - Learn how to adjust mesh density on critical regions before running a finer solve.
* **Parameter sweeps** - Set up a multi-run study to vary current or geometry across scenarios.
* **Material library** - Import custom B-H curves for your own steel grades and permanent magnets.

## FAQ

### How do I switch between 2D and 3D solving in Altair Flux 2024?

Open the Geometry context menu and choose the dimension mode before building or importing the model, since the solver type is fixed per project.

### Can I export field results to another format?

Yes, use File > Export from the results viewer to write field data to CSV or image formats for reports.

### Where do I set the solver tolerance and iteration limits?

Open the Solve settings dialog from the Solve menu, then adjust convergence criteria on the solver parameters tab.

## Notes

Altair Flux is a trademark of Altair Engineering, Inc. Screen layouts, menu names, and shortcut assignments may differ between releases and licensed configurations.

<!-- m:d1c16dd060 -->
