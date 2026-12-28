# GIC Site Plan — 3D Concept

Low-fidelity, walkable 3D concept of the proposed Georgetown Islamic Center site (7275 CR 110), based on MHR Engineering site plan C1.0: the masjid + multipurpose hall, the Darul Uloom Austin school, the Safa Square retail center, the existing GIC building, the courtyard, and the CR 110 entrance.

**Live:** https://musabdullah0.github.io/gic-plan/

## Using it
- **Orbit:** drag to rotate, right-drag to pan, scroll to zoom, WASD to move
- **Walk:** click "Walk (first person)", then click the scene; WASD + mouse, Shift to run, Esc to exit
- Use the panel to jump between views, cut away the masjid floors, and toggle labels, night, cars, and the property line

### Direct links to views
Add these to the URL:
- `?view=entrance`: CR 110 entrance, gate, and sign
- `?view=masjid&night=1`: masjid at night
- `?view=masjid&cut=f1`: masjid floor 1 cutaway (`cut=f2` for floor 2)
- Other views: `overview`, `school`, `retail`, `existing`, `street`, `top`

## Notes
This is a concept visualization, not construction documents. The site layout is traced from the plan sheet (1 unit = 1 ft) and is approximate. Building heights, facades, and interiors are placeholders for discussion.

Built as a single HTML file with [Three.js](https://threejs.org/) 0.160, loaded from a CDN. There is no build step.
