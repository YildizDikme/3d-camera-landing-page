# LUMEN Pro: interactive 3D camera page

A scroll-driven product page for a concept camera, LUMEN Pro. A real-time 3D camera turns and moves as you scroll, so each section shows a different part of it: the lens, the body, the display. Built with React Three Fiber, Three.js and GSAP ScrollTrigger in Next.js.

![The LUMEN Pro camera rendered in 3D on the hero section](docs/preview.png)

▶ **Video (Turkish):** [building this page with Claude](https://youtu.be/iYwCzKy6W40)

## What happens on the page

- **Six sections, six poses.** Hero, optical engineering, performance, compact body, vari-angle display and a final call to action. Each section has its own target position, rotation and scale for the model in `components/scrollStates.ts`.
- **Scrubbed, damped motion.** One GSAP ScrollTrigger timeline moves the model between poses with `scrub`, so the camera trails your scroll slightly instead of snapping.
- **Intro and loading screen.** The model loads behind a branded loading screen, then the hero text is revealed by the intro animation.
- **Light on phones and tablets.** Below 1024px the page caps the pixel ratio, turns off antialiasing and the rim light, and lights the model with Three.js's built-in `RoomEnvironment` instead of downloading an HDR file. The text centers above the camera in a single column.

## Tech stack

| Layer | Tool |
| --- | --- |
| Framework | Next.js 14 (App Router), TypeScript |
| 3D | Three.js, React Three Fiber, drei |
| Animation | GSAP + ScrollTrigger |
| Styling | Tailwind CSS |

## Getting started

```bash
git clone https://github.com/YildizDikme/3d-camera-landing-page.git
cd 3d-camera-landing-page
npm install
npm run dev
```

Open http://localhost:3000. For a production build: `npm run build` then `npm start`.

## Where things live

| Path | What it does |
| --- | --- |
| `app/page.tsx`, `app/layout.tsx` | Page shell and metadata |
| `components/CameraModel.tsx` | Loads `public/models/camera.glb`, fixes its materials and drives the scroll timeline |
| `components/scrollStates.ts` | The model's pose for each section |
| `components/ScrollSections.tsx` | The text of every section |
| `components/Scene.tsx`, `SceneClient.tsx` | Canvas, camera and lights |
| `components/ProceduralEnvironment.tsx` | Download-free lighting for mobile |
| `components/LoadingScreen.tsx` | Loading screen shown until the model is ready |

## License

Code is released under the [MIT License](LICENSE). The 3D model in `public/models/` is not covered by it and belongs to its owner.
