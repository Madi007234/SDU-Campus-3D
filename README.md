# SDU Campus 3D

Personal 3D modeling and web integration portfolio for **SDU Campus Assistant**, a collaborative academic project at SDU University.

**Madiyar Kystaubay — 3D Designer & Integrator**

## Explore the model

- **[Open the interactive 3D viewer](https://madi007234.github.io/SDU-Campus-3D/)** — rotate, zoom and inspect the campus directly in a web browser. No Blender or other desktop software is required.
- [Download the standalone GLB model (v13, 12.4 MB)](SDU_Blocks_v13.glb)
- [Live SDU Campus Assistant](https://sdu-campus-assistant-jade.vercel.app/) — open Campus Tour for the integrated navigation experience.
- [Full application — personal fork](https://github.com/Madi007234/sdu-campus-assistant)
- [Original team repository](https://github.com/sdhd-dev/sdu-campus-assistant)

## Project overview

The goal was to create a digital representation of the SDU campus that helps students explore its buildings, identify locations and orient themselves. My role focused on the 3D model, its preparation for browser-based rendering and integration into the campus assistant.

## My workflow

```mermaid
flowchart LR
    A[Campus references and Polycam] --> B[Blender reconstruction and refinement]
    B --> C[Web-ready 3D assets]
    C --> D[Interactive web viewer]
    D --> E[Campus Assistant integration]
    E --> F[GitHub and Vercel deployment]
```

### 1. Photogrammetry with Polycam

- Collected visual references of the campus and used Polycam photogrammetry to reconstruct three-dimensional geometry from overlapping photographs.
- Used the reconstructed geometry as a reference for the appearance, spatial proportions and organization of campus structures.
- Reviewed the resulting model and identified areas requiring manual reconstruction or refinement before integration.

### 2. Modeling and refinement in Blender

- Worked on campus geometry in Blender, refining the shape, alignment and layout of building blocks and interior landmarks.
- Organized the model into meaningful spatial elements so it could support the navigation experience.
- Prepared the model for real-time web rendering, balancing visual detail, geometry complexity and asset size.
- Exported the standalone model as binary glTF (GLB), which packages geometry, materials and embedded resources for practical web distribution.

The standalone asset in this repository is **SDU_Blocks_v13.glb**. Later iterations were integrated into the team application; this file is a portfolio snapshot, not a claim that it is identical to the current production model.

### 3. Integration with the campus website

The team application uses React and Vite on the frontend, with Django REST APIs and PostgreSQL on the backend. I contributed to the campus 3D experience by:

- Integrating the interactive WebGL campus viewer into the navigation interface.
- Aligning the model with room and building records and corresponding 2D maps.
- Supporting room search, floor switching, room selection, highlighting and route visualization.
- Refining the user experience through iterative testing and model corrections.

### 4. Deployment and release

- Kept application and 3D integration changes in GitHub, using versioned development and team review.
- Integrated the 3D experience into the React/Vite application and contributed to frontend deployment and verification.
- The team deployed the application on Vercel with public HTTPS access, static frontend assets and Django API functionality. The production database uses managed PostgreSQL (Neon); environment configuration and credentials remain server-side.
- Verified navigation and the 3D viewer in the deployed web application.

For this standalone portfolio, **GitHub Pages** serves the GLB and a lightweight HTML viewer from the repository, independently of the full React/Django application. The viewer uses Google’s open-source `<model-viewer>` Web Component to render the model in a modern browser.

## Repository structure

| File | Purpose |
| --- | --- |
| `SDU_Blocks_v13.glb` | Standalone campus model, approximately 12.4 MB |
| `index.html` | Responsive browser-based 3D viewer |
| `README.md` | Project context, workflow and deployment documentation |

## Technologies

Polycam · Photogrammetry · Blender · glTF/GLB · WebGL · HTML/CSS/JavaScript · React · Vite · Django · GitHub · GitHub Pages · Vercel

## Scope and attribution

This is an approximate educational campus representation for orientation, not a surveyed architectural or engineering model. The full SDU Campus Assistant was developed by a five-person university team. This repository documents my specific 3D modeling and integration contribution and preserves the link to the original collaborative project.
