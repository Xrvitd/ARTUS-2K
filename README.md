# ARTUS-2K

**From Indoor Videos to Lightweight Artist-Mesh Scenes**

[Project page](https://ruixu.me/html/ARTUS/index.html) · [Dataset on Hugging Face](https://huggingface.co/datasets/Xrvitd/ARTUS-2K)

![A living-room example showing RGB video frames, a reconstructed point cloud, the assembled scene, and lightweight artist meshes](./teaser.jpg)

## Abstract

Reconstructing complete, lightweight, and simulation-friendly indoor scenes from casual RGB videos remains challenging. Classical multi-view reconstruction often yields incomplete, fused geometry, while RGB-D and LiDAR scanning typically require dedicated capture hardware. Generative reconstruction completes objects but produces over-tessellated meshes with high storage and computational costs. Artist meshes offer compact, structured topology for efficient editing, rendering, and simulation, yet existing generators largely target isolated objects. We introduce *ARTUS*, a geometry-grounded pipeline extending artist-mesh generation to complete static indoor scenes through multi-view parsing, asset synthesis and conversion, occlusion-aware assembly, architectural completion, and closed-loop VLM verification. This yields *ARTUS-2K*, comprising 2K real-world indoor scenes with paired dense physically based rendering (PBR) and lightweight artist meshes. The artist topology reduces mean textured-object file size by 215× while retaining comparable geometric and visual fidelity to their dense PBR counterparts, enabling reconstructed real-world environments practical to store, render, and simulate at scale.

## Release status

The paper, code, and dataset are coming soon.
