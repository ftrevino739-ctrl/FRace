# FRace

FRace is a browser-based 3D arcade racing prototype. Race four AI opponents around one closed circuit and complete three laps.

## Play

Open the GitHub Pages site and press **Start Race**.

- Desktop: W/A/S/D or arrow keys to accelerate, steer and brake; Space also brakes; R resets your car.
- Mobile/tablet: use the on-screen left/right and throttle/brake controls. Landscape orientation gives the widest view; portrait layout remains supported.

## Current build

- Three.js real-time 3D scene, procedural asphalt/grass textures, kerbs, trees, distant terrain, fog and directional shadows.
- Five individually coloured cars, four AI opponents, lap/position/time/speed HUD and three-lap race flow.
- Responsive touch HUD and reduced pixel ratio on smaller screens to help mobile GPU performance.
- Corrected road-mesh face winding so the road surface renders from above, corrected car heading relative to the camera, and connected Space as a brake input.

## Architecture and limitations

This is a static GitHub Pages game. The race simulation and bots run in the browser; it does not currently require a SQL database or a separate server. There is no online multiplayer, account system or persistent leaderboard yet. Three.js is loaded from jsDelivr, so an internet connection is required.

This is an evolving prototype, not a photorealistic console/PS5-grade production. Higher-fidelity vehicle/track assets, audio, collision/physics, performance profiling and device testing remain future work.
