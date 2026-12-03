# Gesture Playground (`shapes`)

Control a 3D world with your bare hands using your webcam and real-time MediaPipe hand tracking—no mouse or keyboard required.

## Tech Stack

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **3D Engine:** Three.js, React Three Fiber, `@react-three/drei`
- **Hand Tracking:** `@mediapipe/hands`, `@mediapipe/tasks-vision`, `@mediapipe/camera_utils`
- **State & Motion:** Zustand, Framer Motion, Tailwind CSS

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and allow webcam access to start interacting with the 3D scene.

## Scripts

- `npm run dev` — Start development server
- `npm run build` — Build production bundle
- `npm run lint` — Run ESLint
- `npm run typecheck` — Run TypeScript type check
